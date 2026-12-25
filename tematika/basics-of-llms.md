---
layout: default
title: Nagy nyelvi modellek alapjai
parent: Tematika
nav_order: 3
---

# Nagy nyelvi modellek alapjai

Ez a fejezet a kis és nagy nyelvi modellek (SLM és LLM) alapvető működési mechanizmusait és felépítését mutatja be, különös hangsúlyt fektetve a modern szöveggeneráló architektúrák hátterére. A leírás gyakorlati útmutatást nyújt a modellek programozott integrációjához (API-k, keretrendszerek), valamint részletesen elemzi azok problémamegoldó és logikai képességeit, a hatékony alkalmazás mellett tisztázva a technológia jelenlegi határait és legfőbb korlátait is.

## Mi az a nyelvi modell?

{: .note }

> **Nagy nyelvi modell** (Large Language Model, LLM): Hatalmas mennyiségű szövegen tanított neurális hálózat, amely az eddigi szöveg alapján megjósolja, hogy mi lehet a következő szövegrész (**token**).

Bármilyen összetettnek is tűnik egy modell válasza, a háttérben mindig ugyanez a lépés ismétlődik: a modell előállít egy tokent, hozzáfűzi az eddigi szöveghez, majd az így kapott szöveg alapján előállítja a következőt.

![Szöveggenerálás folyamata]({{ site.baseurl }}/assets/llm-generation.png)

A **kis nyelvi modellek** (Small Language Model, SLM) ugyanezen az elven működnek, a különbség elsősorban a méretükben rejlik:

| Szempont          | Kis nyelvi modell (SLM)                   | Nagy nyelvi modell (LLM)                       |
| :---------------- | :---------------------------------------- | :--------------------------------------------- |
| **Futtatás**      | akár saját gépen vagy telefonon           | jellemzően szerveren vagy felhőszolgáltatónál  |
| **Költség**       | alacsonyabb                               | magasabb                                       |
| **Képességek**    | egyszerűbb, jól körülhatárolt feladatok   | összetett, általános feladatok                 |

## Hogyan működik?

### 1) Tokenizálás

A modell nem betűket vagy szavakat lát, hanem **tokeneket**, azaz gyakran előforduló szövegrészleteket. Nézzük meg, hogyan darabol fel két azonos jelentésű mondatot az OpenAI `tiktoken` könyvtára:

```python
import tiktoken

encoding = tiktoken.get_encoding("o200k_base")

print(len(encoding.encode("Agents use tools.")))                  # 4
print(len(encoding.encode("Az ágensek eszközöket használnak.")))  # 14
```

Láthatjuk, hogy a magyar mondat jóval több tokenből áll. Ennek gyakorlati jelentősége is van, hiszen a szolgáltatók jellemzően a tokenek száma alapján számláznak, és a modell kontextusablakának méretét is tokenben mérjük.

### 2) Szóbeágyazás

A tokeneket a modell számvektorokká alakítja, ezeket nevezzük **beágyazásnak** (_embedding_). A lényegük, hogy a hasonló jelentésű szavakhoz hasonló vektorok tartoznak, így a jelentésbeli hasonlóság kiszámíthatóvá válik. _(A példában szereplő vektorok kitaláltak, a valódiak több száz vagy több ezer számból állnak.)_

```python
from math import sqrt

def cosine_similarity(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    return dot / (sqrt(sum(x * x for x in a)) * sqrt(sum(y * y for y in b)))

dog = [0.9, 0.8, 0.1]
cat = [0.8, 0.9, 0.2]
car = [0.1, 0.2, 0.9]

print(round(cosine_similarity(dog, cat), 2))  # 0.99
print(round(cosine_similarity(dog, car), 2))  # 0.3
```

### 3) Figyelem

Egy szó jelentése sokszor a környezetétől függ. Gondoljunk csak a _"vár"_ szóra: _"A **vár** falai között"_ vagy _"A buszra **vár**"_. A modern nyelvi modellek alapját adó **transzformer** architektúra ezt a **figyelem** (_attention_) mechanizmusával oldja meg: minden tokennél megtanulja, hogy a szöveg mely más részeire érdemes figyelnie, és ennek megfelelően módosítja a token vektorát.

### 4) A következő token kiválasztása

A modell végül minden lehetséges tokenhez egy pontszámot rendel, amelyekből valószínűségeket számolunk, majd ezek alapján választjuk ki a következő tokent. A választás véletlenszerűségét a **hőmérséklet** (_temperature_) paraméterrel befolyásolhatjuk:

```python
from math import exp

def probabilities(scores: dict[str, float], temperature: float) -> dict[str, float]:
    weights = {token: exp(score / temperature) for token, score in scores.items()}
    total = sum(weights.values())
    return {token: round(w / total, 2) for token, w in weights.items()}

# "The weather today is ..."
scores = {"sunny": 3.0, "rainy": 2.0, "purple": 0.0}

print(probabilities(scores, temperature=0.5))  # {'sunny': 0.88, 'rainy': 0.12, 'purple': 0.0}
print(probabilities(scores, temperature=2.0))  # {'sunny': 0.55, 'rainy': 0.33, 'purple': 0.12}
```

Alacsony hőmérsékleten a modell szinte mindig a legvalószínűbb folytatást választja, magasabb értéknél változatosabb, de kevésbé kiszámítható válaszokat kapunk.

## Modellek használata programból

A modelleket legegyszerűbben egy szolgáltató API-ján keresztül érhetjük el:

```python
from openai import OpenAI

client = OpenAI()

response = client.responses.create(
    model="gpt-4o-mini",
    input="Explain in one sentence what a token is.",
)
print(response.output_text)
```

Keretrendszerek (pl.: LangChain, PydanticAI) használatával a kódunk kevésbé függ az adott szolgáltatótól, így a modell lecseréléséhez sokszor elég a nevét átírnunk:

```python
from pydantic_ai import Agent

agent = Agent("openai:gpt-4o-mini")

result = agent.run_sync("Explain in one sentence what a token is.")
print(result.output)
```

{: .warning }

> A modell nem emlékszik a korábbi kéréseinkre! Egy beszélgetés során minden alkalommal az eddigi üzeneteket is a kontextusába kell juttatni, ezért a hosszú beszélgetések egyre több tokent használnak fel.

## Problémamegoldó képesség

Az LLM-ek összetettebb feladatokat is képesek megoldani, különösen akkor, ha a végeredmény előtt a köztes lépéseket is leírják. Ennek oka, hogy minden legenerált lépés bekerül a kontextusba, így a modell a folytatáskor már építhet rá. Erre az elvre épülnek a **következtető modellek** (_reasoning models_), amelyek a végső válasz előtt egy hosszabb gondolatmenetet állítanak elő.

## Mik a modellek korlátai?

- **Hallucináció**: a modell valószínű, nem pedig ellenőrzötten igaz szöveget állít elő, ezért magabiztosan is tévedhet.
- **Elavult tudás**: önmagában csak azt ismeri, ami a tanítóadataiban szerepelt.
- **Torzítás** (_bias_): átveszi a tanítóadatokban lévő előítéleteket.
- **Átláthatóság hiánya**: nehéz megmagyarázni, hogy miért pont az adott választ kaptuk.
- **Erőforrásigény**: a nagy modellek tanítása és futtatása is költséges.
- **Adatvédelem**: a külső szolgáltatónak elküldött adatok kikerülnek a kezünkből.

A korlátok egy része enyhíthető azzal, ha a modellt külső eszközökkel és adatforrásokkal egészítjük ki, amelyekről az _Ágensek eszközhasználata_ fejezetben olvashatunk bővebben.

---

## Hivatkozások és források

[1] **Ashish Vaswani et al.:** [Attention Is All You Need](https://arxiv.org/abs/1706.03762)

> A transzformer architektúrát bemutató eredeti cikk.

[2] **Jay Alammar:** [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)

> A transzformer működésének szemléletes, ábrákkal kísért magyarázata.

[3] **OpenAI:** [Tokenizer](https://platform.openai.com/tokenizer)

> Interaktív felület, ahol kipróbálhatjuk, hogyan bontja tokenekre a modell a szövegünket.

[4] **OpenAI:** [Text generation](https://developers.openai.com/api/docs/guides/text)

> Gyakorlati példák a modellek API-n keresztüli használatára.
