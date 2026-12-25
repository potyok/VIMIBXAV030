---
layout: default
title: Multiágens rendszerek
parent: Tematika
nav_order: 12
---

# Multiágens rendszerek

Ez a fejezet a többágenses rendszerek (Multi-Agent Systems – MAS) elméletébe és gyakorlati megvalósításába nyújt betekintést, részletesen bemutatva a kooperatív és kompetitív ágensi interakciók mechanizmusait, a hálózati topológiákat és a feladatmegosztási szervezeti modelleket. Elemzi az ágensek közötti strukturált kommunikációs protokollokat, a komplex rendszerekben kialakuló emergens viselkedésmintázatokat, valamint az elosztott környezetben zajló kollektív tanulás és adaptivitás korszerű módszereit.

## Mi az a multiágens rendszer?

{: .note }

> **Multiágens rendszer** (_Multi-Agent System, MAS_): Olyan rendszer, amelyben több önálló ágens működik közös környezetben, és hatással vannak egymásra.

Több ágens használata akkor lehet előnyös, ha a feladat természeténél fogva elosztott (pl.: _forgalomirányítás_), ha különböző szakértelmet igényel, vagy ha nem szeretnénk, hogy egyetlen ágens kiesése az egész rendszert megállítsa. Cserébe viszont gondoskodnunk kell az összehangolásukról.

Az ágensek viszonya alapján az alábbi eseteket különböztethetjük meg:

| Viszony            | Jellemző                                          | Példa                                                |
| :----------------- | :------------------------------------------------ | :--------------------------------------------------- |
| **Együttműködő**   | közös cél, amelyet összehangoltan érnek el        | robotok egy raktárban                                |
| **Versengő**       | eltérő célok vagy szűkös erőforrások              | autók, amelyek ugyanazt a parkolóhelyet keresik      |
| **Közömbös**       | nincs közös erőforrás, és az együttműködés sem jár előnnyel | két, egymástól független épület fűtésvezérlője |

Azt, hogy ki kivel állhat kapcsolatban, a rendszer **topológiája** határozza meg. A leggyakoribb topológiákat az _LLM ágensek multiágens környezetben_ fejezet mutatja be.

## Hogyan kommunikálnak az ágensek?

Az együttműködéshez az ágenseknek nem csak az üzenet tartalmát, hanem a **szándékát** is érteniük kell. Ezért a klasszikus ágenskommunikációs nyelvek, például a **FIPA ACL**, minden üzenethez megadják annak típusát is:

```json
{
  "performative": "request",
  "sender": "coordinator",
  "receiver": "robot_b",
  "content": "Move the box from A1 to C3",
  "conversation_id": "task-42"
}
```

A `performative` mező jelzi, hogy ez egy kérés (`request`), nem pedig egy tájékoztatás (`inform`) vagy egy ajánlat (`propose`). A `conversation_id` segítségével az ágens tudja, melyik beszélgetéshez tartozik az üzenet. _(A példa a FIPA ACL mezőit szemlélteti JSON formátumban.)_

## Hogyan hoznak közös döntést?

Nézzünk meg három klasszikus módszert, amelyekkel az ágensek dűlőre juthatnak egymással.

### 1) Szavazás

Szavazást akkor használhatunk, ha több ágens véleményéből szeretnénk egyetlen döntést hozni. Kilenc ágensnek kell útvonalat választania, és mindegyikük sorba rendezte a lehetőségeket:

```python
from collections import Counter

rankings = (
    4 * [["highway", "city", "scenic"]]
    + 3 * [["scenic", "city", "highway"]]
    + 2 * [["city", "scenic", "highway"]]
)

# Plurality: only the first choice counts
plurality = Counter(ranking[0] for ranking in rankings)
print(plurality.most_common(1))  # [('highway', 4)]

# Borda count: 2 points for the first, 1 for the second, 0 for the last place
borda = Counter()
for ranking in rankings:
    for place, option in enumerate(ranking):
        borda[option] += len(ranking) - 1 - place
print(borda.most_common(1))  # [('city', 11)]
```

Láthatjuk, hogy ugyanazokból a véleményekből más-más győztes jött ki! A **többségi szavazás** csak az első helyeket nézi, így az autópálya nyert, pedig az ágensek többsége azt tette az utolsó helyre. A **Borda-számlálás** a teljes sorrendet figyelembe veszi, ezért a legtöbbek számára elfogadható városi útvonalat választotta.

{: .warning }

> Nem létezik tökéletes szavazási módszer! **Arrow tétele** szerint legalább három lehetőség esetén nincs olyan, az ágensek sorrendjeit összesítő szabály, amely egyszerre teljesít néhány teljesen természetesnek tűnő elvárást. Ezért mindig az adott feladathoz kell módszert választanunk.

### 2) Aukció

Az aukciók nem csak termékek eladására alkalmasak, hanem **feladatok kiosztására** is. A koordinátor kiírja a feladatot, az ágensek megadják, mennyiért tudnák elvégezni, majd a legjobb ajánlattevő kapja a megbízást. Erre az elvre épül a **Contract Net** protokoll is.

![Feladatkiosztás aukcióval]({{ site.baseurl }}/assets/contract-net.png)

De mi veszi rá az ágenseket, hogy a valódi költségüket adják meg? Erre ad választ a **másodáras aukció**: a legolcsóbb ajánlat nyer, de a győztes a **második** legolcsóbb ajánlat összegét kapja meg.

```python
def second_price_auction(bids: dict[str, int]) -> tuple[str, int]:
    ranked = sorted(bids, key=bids.get)
    winner, runner_up = ranked[0], ranked[1]
    return winner, bids[runner_up]

print(second_price_auction({"robot_a": 8, "robot_b": 5, "robot_c": 7}))  # ('robot_b', 7)
print(second_price_auction({"robot_a": 8, "robot_b": 9, "robot_c": 7}))  # ('robot_c', 8)
```

A `robot_b` valódi költsége 5 egység. Ha ezt őszintén megadja, akkor 7 egységet kap, tehát jól jár. Ha viszont a nagyobb haszon reményében 9-et mond, akkor elveszíti a feladatot. A kifizetett összeg nem a saját ajánlatától függ, így nem éri meg trükköznie.

### 3) Tárgyalás

Tárgyalásra akkor van szükség, ha az ágensek érdekei eltérnek, de a megegyezés mindenkinek jobb, mint ha nem egyeznének meg. A felek felváltva tesznek ajánlatokat, és fokozatosan engednek, amíg megállapodásra nem jutnak.

De mitől lesz **igazságos** egy megállapodás? Tegyük fel, hogy két ágens három lehetséges megállapodást értékelt aszerint, hogy mennyire hasznos számukra:

```python
from math import prod

deals = {"X": (12, 1), "Y": (7, 4), "Z": (5, 5)}

print(max(deals, key=lambda d: sum(deals[d])))   # X - highest total utility (utilitarian)
print(max(deals, key=lambda d: min(deals[d])))   # Z - best for the worst-off agent (egalitarian)
print(max(deals, key=lambda d: prod(deals[d])))  # Y - highest product (Nash)
```

Mindhárom szempont mást tart a legjobbnak: az összhaszon szerint az `X` nyer, bár a második ágens alig jár jól vele. A legrosszabbul járó felet a `Z` védi leginkább, a **Nash-féle** megoldás (`Y`) pedig a kettő között teremt egyensúlyt.

### Melyiket válasszuk?

| Módszer        | Mikor hasznos?                                               | Példa                                            |
| :------------- | :----------------------------------------------------------- | :----------------------------------------------- |
| **Szavazás**   | több véleményből kell egy közös döntés                       | több LLM válaszának összesítése                  |
| **Aukció**     | feladatokat vagy erőforrásokat kell kiosztani                | taxik és utasok összerendelése                   |
| **Tárgyalás**  | ellentétes érdekek között kell kompromisszumot találni       | elektromos autók töltésének ütemezése            |

## Emergens viselkedés és közös tanulás

{: .note }

> **Emergens viselkedés**: Olyan, a rendszer egészére jellemző viselkedés, amelyet egyik ágensbe sem programoztunk bele, hanem az ágensek kölcsönhatásából alakul ki.

Jó példa erre a madárraj: minden madár csak a közvetlen szomszédaihoz igazodik, a raj mégis egységesen mozog, irányító nélkül. Ugyanez a jelenség problémát is okozhat: ha minden navigáció ugyanarra a kerülőútra tereli az autókat, akkor ott alakul ki az új dugó.

Különösen érdekes a helyzet, ha az ágensek közben **tanulnak** is. Az OpenAI kutatói bújócskázó ágenseket tanítottak, amelyek csak azért kaptak jutalmat, ha sikeresen elbújtak vagy megtalálták a másikat. Az ágensek mégis maguktól kezdtek eszközöket használni: a bújók dobozokból építettek menedéket, a keresők pedig rámpákkal próbáltak bejutni, és a két csapat egymásra reagálva egyre újabb stratégiákat tanult meg.

{: .warning }

> A közös tanulást megnehezíti, hogy minden ágens számára a többiek is a környezet részei. Mivel közben ők is változnak, egy korábban jól bevált stratégia később hatástalanná válhat.

---

## Hivatkozások és források

[1] **Yoav Shoham, Kevin Leyton-Brown:** [Multiagent Systems](https://www.masfoundations.org/)

> Szabadon elérhető tankönyv a multiágens rendszerek elméleti alapjairól.

[2] **Nicky Case:** [To Build a Better Ballot](https://ncase.me/ballot/)

> Interaktív bemutató a különféle szavazási módszerekről.

[3] **Nicky Case:** [The Evolution of Trust](https://ncase.me/trust/)

> Interaktív játék arról, hogyan alakul ki az együttműködés és a bizalom.

[4] **Nobel Prize:** [The quest for the perfect auction](https://www.nobelprize.org/prizes/economic-sciences/2020/popular-information/)

> Közérthető összefoglaló az aukcióelméletről és gyakorlati alkalmazásairól.

[5] **Bowen Baker et al.:** [Emergent Tool Use From Multi-Agent Autocurricula](https://arxiv.org/abs/1909.07528)

> A bújócskázó ágenseket bemutató kutatás.
