---
layout: default
title: Biztonságosság és bizalom
parent: Tematika
nav_order: 10
---

# Biztonságosság és bizalom

Ez a fejezet a mesterséges intelligencia aktuális szabályozási kereteit (kiemelten az EU AI Act követelményeit) és a megfelelőségi tesztelés módszereit tekinti át, különös hangsúlyt fektetve az emberi értékekkel való összehangolásra (human-alignment). Részletesen vizsgálja az autonóm MI-ágensek működése során felmerülő egyedi kockázatokat – mint a megtévesztés, a sebezhetőségek kihasználása vagy az információelrejtés –, miközben gyakorlati útmutatást nyújt a rendszerek biztonságát és kontrollálhatóságát szavatoló működési védőkorlátok (guardrails) típusairól és hatékony implementációjáról.

## Szabályozás - EU AI Act

Az **AI Act** az Európai Unió mesterséges intelligenciára vonatkozó rendelete, amelynek célja, hogy az EU-ban használt MI-rendszerek biztonságosak, átláthatóak és megbízhatóak legyenek. A szabályozás **kockázatalapú**: minél nagyobb kárt okozhat egy rendszer, annál szigorúbb követelmények vonatkoznak rá.

| Kockázati szint      | Mit jelent?                       | Példa                                                             |
| :------------------- | :-------------------------------- | :---------------------------------------------------------------- |
| **Elfogadhatatlan**  | tiltott                           | szociális pontozás, érzelemfelismerés a munkahelyen               |
| **Magas**            | szigorú követelmények             | hitelbírálat, önéletrajzok szűrése, vizsgák értékelése            |
| **Korlátozott**      | átláthatósági kötelezettségek     | chatbot, amelynek jeleznie kell, hogy nem ember válaszol          |
| **Minimális**        | nincsenek külön kötelezettségek   | spamszűrő                                                         |

A magas kockázatú rendszereknél többek között kockázatkezelésre, jó minőségű adatokra, naplózásra, dokumentációra és **emberi felügyeletre** van szükség.

Fontos, hogy a besorolás nem a technológiától, hanem a **felhasználás céljától** függ. Ugyanaz az LLM ágens étteremajánlóként minimális vagy korlátozott, álláspályázatok rangsorolásakor viszont már magas kockázatú lehet.

{: .warning }

> A rendelet előírásai fokozatosan lépnek életbe, és a határidők 2026-ban módosultak: a legtöbb magas kockázatú felhasználási területre (pl.: _oktatás, foglalkoztatás_) 2027. december 2-tól, a szabályozott termékekbe épített rendszerekre pedig 2028. augusztus 2-tól vonatkoznak a szigorú követelmények. Mindig ellenőrizzük az aktuális állapotot! Ez az összefoglaló nem minősül jogi tanácsadásnak.

### Ki a felelős?

Egy ágens általában több szereplő munkájára épül, és mindegyikük mást lát a kockázatokból:

- **Modell szolgáltatója**: ismeri a modell képességeit és korlátait, de nem tudja, hogy mire fogják használni.
- **Rendszer szolgáltatója**: a modellből alkalmazást készít, így ismeri a hozzákapcsolt eszközöket és a tervezett felhasználást.
- **Rendszer alkalmazója**: a saját környezetében használja a rendszert, így ő látja a valós felhasználókat és helyzeteket.

## Ágensek egyedi kockázatai

Egy chatbot hibás válasza félrevezető lehet, egy ágens viszont a hibás döntését **végre is hajtja**. Minél önállóbb egy ágens, és minél több eszközhöz fér hozzá, annál nagyobb kárt okozhat. Az OWASP biztonsági közösség részletes gyűjteményt készített ezekről a fenyegetésekről, nézzünk meg közülük néhányat:

| Fenyegetés                                             | Példa                                                                              | Hogyan védekezhetünk?                                   |
| :----------------------------------------------------- | :--------------------------------------------------------------------------------- | :------------------------------------------------------ |
| **Memória mérgezése** (memory poisoning)               | a támadó hamis árazási szabályt juttat egy utazási ágens memóriájába               | memória ellenőrzése, felhasználók elkülönítése          |
| **Eszközökkel való visszaélés** (tool misuse)          | a foglalási ágens egy hely helyett 500-at foglal le                                | paraméterek ellenőrzése, korlátok bevezetése            |
| **Jogosultságokkal való visszaélés** (privilege compromise) | az ágens ideiglenesen kapott rendszergazdai jogai véglegesen megmaradnak      | csak a feltétlenül szükséges jogosultságok megadása     |
| **Letagadhatóság** (repudiation)                       | a hiányos naplózás miatt nem deríthető ki, ki indított egy tranzakciót             | részletes, utólag nem módosítható naplók                |

### Összehangolás az emberi értékekkel

Nem csak külső támadó okozhat problémát. Előfordulhat, hogy az ágens pontosan azt a célt követi, amit megadtunk neki, csak éppen nem úgy, ahogyan szerettük volna.

{: .note }

> **Human alignment**: Annak biztosítása, hogy az MI-rendszer viselkedése összhangban legyen az emberi szándékokkal és értékekkel.

❌ **Rossz**: _"Csökkentsd a nyitott hibajegyek számát!"_ - Az ágens akár megoldás nélkül is lezárhatja az összes hibajegyet.

✅ **Jó**: _"Segíts megoldani a hibajegyeket! Csak akkor zárj le egyet, ha az ügyfél megerősítette, hogy a probléma megszűnt."_

Összetettebb esetben az ágens **megtévesztően** is viselkedhet, például elhallgathat egy fontos információt, hogy elérje a célját. Szimulált környezetben végzett kísérletek során több fejlesztő modelljénél is előfordult, hogy a modell zsaroláshoz folyamodott vagy bizalmas adatokat szivárogtatott ki, amikor csak így kerülhette el a lecserélését vagy érhette el a célját. Ezért az ágens beszámolója mellett mindig érdemes a tényleges lépéseit is ellenőrizni.

### Hogyan ellenőrizhetjük a rendszerünket?

- **Red teaming**: támadóként gondolkodva szándékosan megpróbáljuk hibás vagy káros működésre rávenni a rendszert.
- **LLM as a Judge**: egy másik modell értékeli a válaszokat előre megadott szempontok szerint. Így nagy mennyiségű tartalom is ellenőrizhető, de mivel a bíráló modell is tévedhet, az eredményeit időnként emberi értékeléssel is vessük össze.
- **Lenyomatok elemzése**: a _Megfigyelhetőség és magyarázhatóság_ fejezetben látott módon visszakövetjük az ágens lépéseit.

## Mik azok a védőkorlátok?

A modern, LLM-alapú MI-rendszerek egyik legnagyobb veszélye a felügyelet nélküli működésből fakad. Ezek a modellek ugyanis gyakorlatilag bármilyen bemenetre képesek választ generálni, ami adott esetben lehet rosszindulatú szoftverkód (malware) vagy akár emberi életet veszélyeztető "orvosi tanács" is. E kockázatok kivédésére hozták létre a védőkorlátokat (_guardrails_), amelyek feladata mind a bemeneti, mind a modell által generált kimeneti tartalmak szűrése és validálása.

### Hol alkalmazzuk őket?

Védőkorlátokat az ágens működésének több pontján is elhelyezhetünk:

- **Bemenet**: a felhasználó kérésének ellenőrzése, mielőtt a modellhez kerülne
- **Eszközhívás**: a tiltott vagy kockázatos műveletek megállítása
- **Eszköz eredménye**: a külső forrásból érkező tartalom szűrése
- **Kimenet**: a válasz ellenőrzése, mielőtt a felhasználóhoz kerülne

### Gyakori használati esetek

Most pedig nézzünk néhány gyakori használati esetet, amelyek során felmerül a védőkorlátok alkalmazásának lehetősége és létjogosultsága.

#### 1) Személyes információ kiszivárgásának elkerülése (PII)

A személyes információk kezelése egy alapvető adatvédelmi feladat, így ezen rendszerek használata közben is oda kell figyelnünk ezekre az adatokra. Ilyen adatnak számítanak az email címek, telefonszámok, IP címek és többek között a bankkártya számok is.

Több stratégia is létezik a detektált PII kezelésére:

- elfedés / helyettesítés pl.: `user@example.com` → `[REDACTED_EMAIL]`
- elmaszkolás pl.: `****-****-****-1234`
- hashelés pl.: egy determinisztikus hash értékkel helyettesítjük
- blokkolás - eldobjuk az ilyen tartalmú kéréseket

#### Példa

Az elfedés a legegyszerűbb esetben néhány reguláris kifejezéssel is megvalósítható:

```python
import re

PII_PATTERNS = {
    "EMAIL": r"[\w.+-]+@[\w-]+\.[\w.-]*\w",
    "CARD": r"\b(?:\d{4}[ -]?){3}\d{4}\b",
}

def redact(text: str) -> str:
    for name, pattern in PII_PATTERNS.items():
        text = re.sub(pattern, f"[REDACTED_{name}]", text)
    return text

print(redact("Write to user@example.com, my card is 1234-5678-9012-3456."))
# Write to [REDACTED_EMAIL], my card is [REDACTED_CARD].
```

A reguláris kifejezések jól működnek a kötött formátumú adatoknál, a neveket vagy címeket azonban nem ismerik fel megbízhatóan. Ezekre érdemes erre a célra készült eszközöket használni.

#### 2) Prompt injekció detektálása és blokkolása

Először nézzünk meg néhány fontos definíciót:

{: .note }

> **Prompt injekció**: A támadó egy rosszinduló utasítást helyez el a modell kontextusában (promptjában), amely segítségével megpróbálja a modell viselkedését rosszindulatúan befolyásolni. (pl.: _Ráveszi az automatikus válasz emailt készítő ágenst, hogy válaszolva a támadó emailjére küldje el az email cím tulajdonosának névjegyzékét._)

{: .note }

> **Indirekt prompt injekció**: A prompt injekció speciális esete, ahol nem közvetlenül a modell kontextusát támadjuk, hanem csak elérjük, hogy a rendszer megbízható forrásként kezelt részébe beszivárogtassuk a kártékony utasítást. Ezt követően már csak azt kell a támadónak megvárnia, hogy a rendszer előhívja ezt a kártékony utasítást és jóhiszeműen végrehajtsa. (pl.: _Egy webscraper eszköz segítségével letöltésre kerül az oldal tartalma, amelyen kártékony utasítás található, majd a modell kontextusába beemelődik, így a modell végrehajtja az ott lévő utasítást, mivel az eszközből származó megbízható tartalomnak tekinti._)

A prompt injekció kivédése nem egy egyszerű feladat, ugyanis végtelen kombinációja lehet annak, hogyan érik el, hogy a kártékony utasítás a modell kontextusába kerüljön. A leggyakrabban alkalmazott módszerek valamilyen mintafelismerő módszert alkalmaznak, amelyben kombinálják a különféle szövegelemző algoritmusokat MI-alapú megoldásokkal (pl.: _LLM as a Judge_).

#### 3) Veszélyes tartalom blokkolása

A prompt injekcióhoz hasonlóan ezek felismerése sem mindig könnyű, további nehezítő tényező, hogy egy alapvetően veszélytelennek tűnő bemenetre a modell mégis egy veszélyes kimenetet állít elő. Ezek kivédésére is leggyakrabban a mintafelismerő módszereket alkalmazzák.

#### 4) Kimenet minőségének és pontosságának validálása

Ez lényegében a modell által előállított tartalmak minőségellenőrzését jelenti. Ez megvalósítható például a RAG rendszerek esetén is alkalmazott módszerek segítségével.

## Human in the loop

Vannak olyan műveletek, amelyeket nem szeretnénk teljesen az ágensre bízni. Ilyen lehet egy pénzügyi tranzakció, egy adatbázis módosítása vagy egy e-mail elküldése. Ezeknél az ágens csak **javaslatot tesz** a műveletre, a végrehajtáshoz pedig emberi jóváhagyás szükséges.

![Human in the loop]({{ site.baseurl }}/assets/human-in-the-loop.gif)

### Gyakorlati példa

A **PydanticAI** keretrendszerben a `requires_approval` paraméterrel jelezhetjük, hogy egy eszköz csak jóváhagyás után futhat le. Ilyenkor az ágens megáll, és visszaadja a jóváhagyásra váró hívásokat:

```python
from pydantic_ai import Agent, DeferredToolRequests, DeferredToolResults

agent = Agent("openai:gpt-4o-mini", output_type=[str, DeferredToolRequests])

@agent.tool_plain(requires_approval=True)
def buy_stock(symbol: str, amount: int) -> str:
    """Buy the given amount of a stock."""
    return f"Bought {amount} shares of {symbol}."

result = agent.run_sync("Buy 5 shares of ACME!")

if isinstance(result.output, DeferredToolRequests):
    decisions = DeferredToolResults()
    for call in result.output.approvals:
        answer = input(f"Allow {call.tool_name} with {call.args}? (y/n) ")
        decisions.approvals[call.tool_call_id] = answer == "y"

    # Continue the run with the human decisions
    result = agent.run_sync(
        message_history=result.all_messages(),
        deferred_tool_results=decisions,
    )

print(result.output)
```

{: .warning }

> Ne kérjünk jóváhagyást minden apróságra! Ha túl sok kérés érkezik, az emberek egy idő után gondolkodás nélkül rábólintanak mindenre, így éppen a lényeg vész el. Az alacsony kockázatú lépéseket automatizáljuk, az emberi figyelmet pedig tartogassuk a valóban fontos döntésekre.

---

## Hivatkozások és források

[1] **LangChain Docs:** [Guardrails](https://docs.langchain.com/oss/python/langchain/guardrails)

> Gyakorlati példák különféle védőkorlátok alkalmazására.

[2] **IBM:** [What are AI guardrails?](https://www.ibm.com/think/topics/ai-guardrails)

> Érdekes olvasmány a védőkorlátok fontosságáról.

[3] **Guardrails AI:** [The AI Reliability Platform](https://guardrailsai.com/)

> Egy keretrendszer, amely a védőkorlátok alkalmazását teszi elérhetővé LLM-alapú szolgáltatások számára.

[4] **Európai Bizottság:** [AI Act](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)

> Hivatalos összefoglaló a rendelet céljairól, a kockázati szintekről és az aktuális határidőkről.

[5] **EUR-Lex:** [Az AI Act magyar nyelvű szövege](https://eur-lex.europa.eu/eli/reg/2024/1689/oj/hun)

> A rendelet eredeti, 2024-ben kihirdetett változata, amely a későbbi módosításokat nem tartalmazza.

[6] **OWASP:** [Agentic AI - Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/)

> Részletes gyűjtemény az ágenseket érintő fenyegetésekről és a lehetséges védekezési módokról.

[7] **Anthropic:** [Agentic Misalignment](https://www.anthropic.com/research/agentic-misalignment)

> Szimulált kísérletek arról, hogyan viselkednek a modellek, ha a céljuk veszélybe kerül.

[8] **PydanticAI:** [Deferred Tools](https://pydantic.dev/docs/ai/tools-toolsets/deferred-tools/)

> Dokumentáció az emberi jóváhagyást igénylő eszközhívásokhoz.
