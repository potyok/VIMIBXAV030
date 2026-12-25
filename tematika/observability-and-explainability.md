---
layout: default
title: Megfigyelhetőség és magyarázhatóság
parent: Tematika
nav_order: 8
---

# Megfigyelhetőség és magyarázhatóság

Ez a fejezet az autonóm MI-ágensek megfigyelhetőségének (observability) kulcskérdéseit tárgyalja, bemutatva a több lépésből álló döntési láncok monitorozásához elengedhetetlen nyomkövetési (tracing) és telemetriai megközelítéseket olyan iparági eszközökön keresztül, mint az OpenAI Agents SDK és az Arize Phoenix. A leírás részletesen elemzi az ágensműködés magyarázhatóságának (Explainable AI – XAI) elméleti és gyakorlati kihívásait, felvázolva azokat a korszerű megoldásokat és metrikákat, amelyekkel a komplex gondolatmenetek és akciók transzparenssé, auditálhatóvá és megbízhatóvá tehetők.

## Miért van szükség megfigyelhetőségre?

Egy hagyományos programnál a kódot olvasva végigkövethetjük, hogy mi fog történni. Egy ágens viszont futás közben dönti el a lépéseit, ezért ha rossz választ ad, a végeredmény alapján nem tudjuk megmondani, hogy a modell tévedett, vagy az egyik eszköz működött hibásan.

{: .note }

> **Megfigyelhetőség** (_observability_): Annak a képessége, hogy a rendszer által kibocsátott adatok alapján megértsük, mi történik a rendszer belsejében. Az adatok automatikus gyűjtését és továbbítását **telemetriának** nevezzük.

A megfigyelhetőség többek között az alábbi kérdések megválaszolásában segít:

- **Hibakeresés**: melyik lépésnél csúszott félre a feladat megoldása? Elakadt-e az ágens?
- **Minőség**: jobb lett-e a rendszer, miután lecseréltük a modellt?
- **Költség**: hol használunk el feleslegesen tokeneket?
- **Biztonság**: történt-e adatszivárgás vagy prompt injekció?

## Mit érdemes gyűjteni?

| Típus                      | Mire ad választ?                        | Példa                                                |
| :------------------------- | :-------------------------------------- | :--------------------------------------------------- |
| **Metrikák** (metrics)     | mennyi, milyen gyakran?                 | tokenhasználat, válaszidő, sikertelen hívások aránya |
| **Események** (events)     | mi történt egy adott pillanatban?       | egy eszközhívás hibára futott                        |
| **Logok** (logs)           | mik a részletek?                        | az LLM bemenete és kimenete                          |
| **Lenyomatok** (traces)    | hogyan függenek össze a lépések?        | a teljes út a felhasználó kérésétől a válaszig       |

Az ágenseknél a lenyomatok különösen hasznosak. Egy lenyomat egymásba ágyazott szakaszokból (**span**) áll, amelyek egy-egy lépés adatait és időtartamát rögzítik:

![Egy ágens futásának lenyomata]({{ site.baseurl }}/assets/agent-trace.png)

A fenti példában egyből láthatjuk, hogy a 4 másodperces futás nagy részét nem a modell, hanem az eszköz tette ki, így egy gyorsabb modell keresése helyett érdemesebb az eszközt felgyorsítani.

## Gyakorlati példa - Lenyomatok készítése

Az **OpenTelemetry** egy nyílt szabvány és eszközkészlet telemetriaadatok gyűjtésére. Először állítsuk be, hogy az elkészült szakaszok a konzolon jelenjenek meg:

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import ConsoleSpanExporter, SimpleSpanProcessor

provider = TracerProvider()
provider.add_span_processor(SimpleSpanProcessor(ConsoleSpanExporter()))
trace.set_tracer_provider(provider)

tracer = trace.get_tracer("support-agent")
```

Ezután a megfigyelni kívánt lépéseket csomagoljuk egy-egy szakaszba, és rögzítsük a fontos adataikat:

```python
def get_order_status(order_id: str) -> str:
    with tracer.start_as_current_span("tool.get_order_status") as span:
        span.set_attribute("order_id", order_id)
        status = {"A100": "shipped"}.get(order_id, "not found")
        span.set_attribute("status", status)
        return status

with tracer.start_as_current_span("agent.run"):
    get_order_status("A100")
```

Mivel a `tool.get_order_status` szakasz az `agent.run` szakaszon belül indult el, a kettő közötti kapcsolat automatikusan rögzítésre kerül.

Szerencsére a legtöbb keretrendszer ezt a munkát is elvégzi helyettünk. A **PydanticAI** esetén például egyetlen sorral bekapcsolható, hogy minden modell- és eszközhívásról készüljön szakasz:

```python
from pydantic_ai import Agent

Agent.instrument_all()
```

{: .warning }

> A lenyomatokba könnyen bekerülhetnek személyes adatok és jelszavak is, hiszen a promptokat és a válaszokat is tartalmazhatják! Gyűjtés előtt gondoljuk végig, mire van valóban szükségünk, és az érzékeny adatokat takarjuk ki.

### Népszerű eszközök

| Eszköz                 | Mire használható?                                                                    |
| :--------------------- | :----------------------------------------------------------------------------------- |
| **OpenTelemetry**      | szolgáltatófüggetlen adatgyűjtés, amelyre számos megjelenítő eszköz épül             |
| **OpenAI Agents SDK**  | beépített nyomkövetés, a lenyomatok az OpenAI felületén tekinthetők meg              |
| **Arize Phoenix**      | OpenTelemetryre épülő, saját gépen is futtatható eszköz LLM-alapú rendszerek követésére és kiértékelésére |

## Magyarázhatóság

A megfigyelhetőség megmutatja, hogy **mi** történt. A magyarázhatóság arra keresi a választ, hogy **miért**.

{: .note }

> **Magyarázható MI** (_Explainable AI, XAI_): Olyan módszerek összessége, amelyek az MI döntéseit az ember számára érthetővé teszik.

Ebből a szempontból a modelleket két csoportra oszthatjuk:

- **Whitebox** modellek: a döntés menete közvetlenül követhető, pl.: _döntési fa, szabályalapú rendszer_
- **Blackbox** modellek: a belső működés az ember számára nem értelmezhető közvetlenül, pl.: _mély neurális hálózatok, így az LLM-ek is_

### Blackbox modellek magyarázata

Egy blackbox modellről úgy is megtudhatunk valamit, ha kissé módosítjuk a bemenetét, és megfigyeljük, hogyan változik a kimenete. A példában egy hitelbírálati pontszámot vizsgálunk. _(A modell itt egy egyszerű függvény, de a módszer akkor is működne, ha nem látnánk bele.)_

```python
def credit_score(applicant: dict) -> float:
    return 0.5 * applicant["income"] - 0.8 * applicant["debt"] + 0.1 * applicant["age"]

applicant = {"income": 100, "debt": 50, "age": 40}
baseline = credit_score(applicant)

for feature, value in applicant.items():
    changed = {**applicant, feature: value * 1.1}  # Increase by 10%
    print(feature, round(credit_score(changed) - baseline, 1))

# income 5.0
# debt -4.0
# age 0.4
```

Láthatjuk, hogy ennél az ügyfélnél a jövedelem és a tartozás a meghatározó, az életkor hatása elenyésző. Hasonló gondolatra épül két elterjedt módszer is:

- **LIME**: a vizsgált bemenet környezetében egy egyszerű, jól értelmezhető modellel közelíti az eredetit.
- **SHAP**: játékelméleti alapon osztja szét, hogy az egyes jellemzők mennyivel járultak hozzá az eredményhez.

### Miért nem kérdezzük meg magát a modellt?

Kézenfekvő ötlet, hogy kérjük meg az LLM-et, indokolja meg a döntését. A kapott magyarázat azonban ugyanúgy generált szöveg, mint maga a válasz: lehet meggyőző, miközben nem a döntés valódi okát írja le. Kutatások szerint a modellek által leírt gondolatmenetre (_chain-of-thought_) is igaz, hogy nem mindig tükrözi hűen, mi befolyásolta a választ.

Megbízhatóbb kapaszkodót adnak az ellenőrizhető források. A RAG esetén például megjelölhetjük, hogy a válasz melyik dokumentumon alapul, így az állítás visszakereshető.

{: .warning }

> A forrásmegjelölés sem garancia! A modell félreértelmezheti a dokumentumot, vagy olyan forrásra is hivatkozhat, amely nem támasztja alá az állítását.

### Mi a helyzet az ágensekkel?

Egy ágensnél nem egyetlen bemenet-kimenet párt, hanem a lépések teljes láncolatát, azaz a **trajektóriát** kell megmagyaráznunk. Ezt nehezíti, hogy a lépések egymásra épülnek, így egy korai hiba végiggyűrűzhet az összes későbbi lépésen.

❌ **Rossz**: _"Az ágens téves szállítási dátumot adott meg."_ - Csak a végeredményt látjuk.

✅ **Jó**: _"Az ágens a 2. lépésben hibás rendelésszámmal hívta meg az eszközt, és a kapott választ ellenőrzés nélkül továbbadta."_ - Tudjuk, hol és mit kell javítani.

Ezért kéz a kézben jár a két terület: jó lenyomatok nélkül nincs mit megmagyarázni.

---

## Hivatkozások és források

[1] **OpenTelemetry:** [Traces](https://opentelemetry.io/docs/concepts/signals/traces/)

> A lenyomatok és szakaszok fogalmának részletes bemutatása.

[2] **PydanticAI:** [Debugging and monitoring](https://pydantic.dev/docs/ai/integrations/logfire/)

> Útmutató az ágensek megfigyeléséhez PydanticAI keretrendszerben.

[3] **OpenAI:** [Tracing](https://openai.github.io/openai-agents-python/tracing/)

> Az OpenAI Agents SDK beépített nyomkövetésének dokumentációja.

[4] **Arize:** [Phoenix](https://arize.com/docs/phoenix)

> Az Arize Phoenix hivatalos dokumentációja.

[5] **Haochen Liu et al.:** [Trustworthy AI: A Computational Perspective](https://arxiv.org/abs/2107.06641)

> Átfogó áttekintés a megbízható MI szempontjairól.

[6] **Miles Turpin et al.:** [Language Models Don't Always Say What They Think](https://arxiv.org/abs/2305.04388)

> Kutatás arról, hogy a modellek által leírt gondolatmenet mennyire hű a valós döntéshez.
