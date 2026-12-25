---
layout: default
title: Nagy nyelvi modellek a gyakorlatban
parent: Tematika
nav_order: 4
---

# Nagy nyelvi modellek a gyakorlatban

Ez a fejezet a prompttervezés (prompt engineering) és a kontextus-összeállítás bevált stratégiáit mutatja be, amelyek elengedhetetlenek a nyelvi modellek maximális hatékonyságú kihasználásához. Áttekintést ad az iparágban legelterjedtebb kis és nagy nyelvi modellekről (SLM, LLM), a hozzájuk kapcsolódó fejlesztői eszközrendszerről, valamint a kimenetek minőségét és megbízhatóságát mérő korszerű értékelési módszerekről. A témakört konkrét, valós esettanulmányok teszik teljessé, bemutatva a gyakorlati implementációk működését és eredményeit.

## Prompttervezés

{: .note }

> **Prompt**: A modellnek átadott bemenet, amely leírja, hogy mit várunk tőle. A **prompttervezés** (_prompt engineering_) ennek a bemenetnek a tudatos kialakítása és finomítása.

Egy jó prompt általában az alábbi részekből épül fel:

- **Utasítás**: mi a feladat, pl.: _"Sorold be az ügyfél üzenetét!"_
- **Kontextus**: a feladat megoldásához szükséges háttérinformációk
- **Példák**: néhány minta a helyes megoldásra
- **Kimenet leírása**: milyen formában várjuk a választ

### Gyakori technikák

Nézzük meg a leggyakoribb technikákat egy példán keresztül, ahol az ügyfelektől érkező üzeneteket szeretnénk kategorizálni.

**A) Zero-shot** - Csak a feladatot írjuk le, példák nélkül.

```text
Classify the customer message as billing, technical or other.
Answer with the category only.

Message: I was charged twice this month.
```

**B) Few-shot** - Néhány megoldott példát is adunk, amelyekből a modell megérti az elvárt mintát. Különösen hasznos, ha a határesetek kezelését nehéz szavakban leírni.

```text
Classify the customer message as billing, technical or other.
Answer with the category only.

Message: The app crashes when I open my invoice.
Category: technical

Message: Why is my invoice higher than last month?
Category: billing

Message: I cannot download my invoice.
Category:
```

**C) Gondolatmenet** (_chain-of-thought_) - Arra kérjük a modellt, hogy a válasz előtt írja le a köztes lépéseket is. Összetettebb, több lépésből álló feladatoknál javíthatja a pontosságot.

```text
A customer paid 3 invoices of 40 EUR, but was charged 160 EUR.
Work out step by step how much we should refund, then give the final amount.
```

### Hasznos tippek

❌ **Rossz**: _"Foglald össze ezt a szöveget!"_ - Nem derül ki, hogy kinek, milyen hosszan és milyen formában.

✅ **Jó**: _"Foglald össze ezt a hibajegyet 3 pontban egy fejlesztő számára! Emeld ki a hiba előidézésének lépéseit!"_

Az összetett feladatokat pedig érdemes kisebb részfeladatokra bontani, mert ezeket külön-külön könnyebb megoldani és ellenőrizni is.

## Kontextus összeállítása

A modell önmagában nem ismeri a saját dokumentumainkat, ezért a szükséges információkat nekünk kell a promptjába helyezni. Erre a legelterjedtebb megoldás a **RAG** (_Retrieval-Augmented Generation_), azaz a kereséssel kiterjesztett generálás: először megkeressük a kérdéshez tartozó dokumentumrészleteket, majd a modell ezek alapján fogalmazza meg a választ.

![RAG működése]({{ site.baseurl }}/assets/rag-overview.png)

Az alábbi leegyszerűsített példában a keresés a közös szavak számán alapul. _(A gyakorlatban ehelyett jellemzően az előző fejezetben megismert beágyazásokat használják, gyakran kulcsszavas kereséssel kombinálva.)_

```python
documents = [
    "Refunds are paid within 14 days.",
    "Support is available on weekdays from 8 to 16.",
    "Passwords can be reset on the login page.",
]

def words(text: str) -> set[str]:
    return set(text.lower().strip("?.").split())

def search(question: str, top_k: int = 1) -> list[str]:
    ranked = sorted(documents, key=lambda d: len(words(d) & words(question)), reverse=True)
    return ranked[:top_k]

def build_prompt(question: str) -> str:
    context = "\n".join(search(question))
    return (
        "Answer the question using only the context below. "
        "If the answer is not in the context, say that you do not know.\n\n"
        f"Context:\n{context}\n\nQuestion: {question}"
    )

print(build_prompt("When are refunds paid?"))
```

A kapott promptban már csak a kérdéshez tartozó dokumentum szerepel:

```text
Answer the question using only the context below. If the answer is not in the context, say that you do not know.

Context:
Refunds are paid within 14 days.

Question: When are refunds paid?
```

{: .warning }

> A több kontextus nem feltétlenül jobb! A felesleges részletek növelik a költséget, és elterelhetik a modell figyelmét a lényegről.

## Modellek és eszközök

A megfelelő modell kiválasztásánál az egyik első kérdés, hogy egy szolgáltatón keresztül szeretnénk elérni, vagy saját magunk futtatnánk:

| Szempont             | Szolgáltatón keresztül                      | Saját infrastruktúrán                              |
| :------------------- | :------------------------------------------ | :------------------------------------------------- |
| **Modellcsaládok**   | GPT, Gemini, Claude                         | Llama, Qwen, Mistral, DeepSeek, GPT-OSS            |
| **Kezdeti teendők**  | regisztráció és API-kulcs                   | megfelelő hardver és futtatókörnyezet              |
| **Költség**          | jellemzően tokenek alapján                  | hardver és üzemeltetés                             |
| **Adatok útja**      | a szolgáltatóhoz kerülnek                   | nálunk maradnak                                    |

A nyíltan letölthető modelleket is elérhetjük szolgáltatón keresztül, és kisebb méretű változataik akár egy laptopon is futtathatóak. Vannak kifejezetten magyar nyelvre készült modellek is, ilyen például a **PULI** modellcsalád.

A helyi futtatást olyan eszközök könnyítik meg, mint az **Ollama** vagy az **LM Studio**. Az Ollama az OpenAI API-jával kompatibilis felületet is ad, így a már ismert klienst használhatjuk, csupán a címet és a modell nevét kell átírnunk:

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:11434/v1/", api_key="ollama")  # The key is required but ignored

response = client.chat.completions.create(
    model="llama3.2",
    messages=[{"role": "user", "content": "Explain in one sentence what a prompt is."}],
)
print(response.choices[0].message.content)
```

{: .warning }

> A letölthető modellek felhasználását is licenc szabályozza, ezért üzleti felhasználás előtt mindig ellenőrizzük a feltételeket!

## Kimenetek értékelése

Egy-két jól sikerült válasz alapján még nem tudhatjuk, hogy a megoldásunk megbízhatóan működik-e. A nyilvános ranglisták (_benchmarkok_) segítenek szűkíteni a szóba jöhető modellek körét, de a végső döntést érdemes a **saját feladatunkon** mért eredményekre alapozni.

| Módszer                           | Mikor hasznos?                                                    |
| :-------------------------------- | :---------------------------------------------------------------- |
| **Automatikus összehasonlítás**   | ha egyértelmű a helyes válasz (pl.: _kategorizálás_)              |
| **LLM as a Judge**                | szabad szövegnél, ahol egy másik modell pontoz megadott szempontok szerint |
| **Emberi értékelés**              | a legfontosabb eseteknél, és az automatikus módszerek ellenőrzésére |

A legegyszerűbb esetben elég egy kis tesztkészlet és egy pár soros függvény:

```python
test_cases = [
    ("I was charged twice this month.", "billing"),
    ("The app crashes on startup.", "technical"),
    ("I cannot download my invoice.", "technical"),
    ("Do you have an office in Budapest?", "other"),
]

def evaluate(classify) -> float:
    correct = sum(classify(message) == expected for message, expected in test_cases)
    return correct / len(test_cases)
```

A `classify` helyére bármelyik promptunkat vagy modellünket behelyettesíthetjük, így egy változtatás után azonnal látjuk, hogy javult-e az eredmény. Kiindulási alapnak akár egy egyszerű, kulcsszavas megoldást is érdemes kipróbálni:

```python
def keyword_baseline(message: str) -> str:
    if "charged" in message or "invoice" in message:
        return "billing"
    if "crashes" in message:
        return "technical"
    return "other"

print(evaluate(keyword_baseline))  # 0.75
```

## Esettanulmány - Programozás LLM-ek segítségével

Az LLM-ek egyik legelterjedtebb alkalmazási területe a szoftverfejlesztés. De valóban gyorsabbak vagyunk velük? Nézzünk meg két kontrollált kísérletet:

|                  | GitHub Copilot (2023)                               | METR (2025)                                              |
| :--------------- | :-------------------------------------------------- | :------------------------------------------------------- |
| **Feladat**      | egy HTTP szerver megírása JavaScript nyelven        | 246 valós feladat érett, nyílt forráskódú projektekben    |
| **Résztvevők**   | toborzott fejlesztők                                | 16 tapasztalt fejlesztő, akik jól ismerték a projektet   |
| **Eredmény**     | **55,8%-kal gyorsabban** végeztek az MI-t használók | **19%-kal több időbe** telt a munka MI használatával     |

A két eredmény nem feltétlenül mond ellent egymásnak, hiszen egy önálló, jól körülhatárolt feladat egészen más, mint egy nagy és ismerős kódbázis módosítása. Különösen tanulságos, hogy a második kísérlet résztvevői utólag is úgy érezték, hogy az MI 20%-kal gyorsította a munkájukat. Vagyis a megérzéseink helyett itt is érdemes **mérni**! Fontos azt is szem előtt tartani, hogy az eredmények az akkor elérhető eszközökre vonatkoznak.

---

## Hivatkozások és források

[1] **OpenAI:** [Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering)

> Hasznos gyakorlati tippek hatékony promptok készítéséhez.

[2] **DAIR.AI:** [Prompt Engineering Guide](https://www.promptingguide.ai/)

> Részletes gyűjtemény a különféle promptolási technikákról.

[3] **Patrick Lewis et al.:** [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)

> A RAG módszert bemutató eredeti cikk.

[4] **Ollama:** [OpenAI compatibility](https://docs.ollama.com/api/openai-compatibility)

> Útmutató a helyben futó modellek eléréséhez az OpenAI kliensével.

[5] **Artificial Analysis:** [AI Model & API Providers Analysis](https://artificialanalysis.ai/)

> Modellek összehasonlítása minőség, sebesség és ár szerint.

[6] **Sida Peng et al.:** [The Impact of AI on Developer Productivity: Evidence from GitHub Copilot](https://arxiv.org/abs/2302.06590)

> Az esettanulmány első kísérlete.

[7] **Joel Becker et al.:** [Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://arxiv.org/abs/2507.09089)

> Az esettanulmány második kísérlete.
