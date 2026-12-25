---
layout: default
title: LLM ágensek
parent: Tematika
nav_order: 5
---

# LLM ágensek

Ez a fejezet a nagy nyelvi modellekre (LLM) épülő modern MI-ágensek felépítését és működését járja körül, részletesen bemutatva a környezetészlelés, az instrukciókövetés, valamint az autonóm kommunikáció és akcióvégrehajtás mechanizmusait. A leírás gyakorlati útmutatást nyújt az ágensalapú rendszerek gyors prototípusozásához és megvalósításához, kiemelve a vezető keretrendszerek és felhős szolgáltatások – mint az OpenAI Agents SDK vagy a Google Gemini Enterprise Agent Platform – nyújtotta eszközöket és munkafolyamatokat.

## Mi az az LLM ágens?

A Bevezetésben megismert ágens érzékeli a környezetét, döntést hoz, majd cselekszik. Az LLM ágensnél a döntés szerepét egy nagy nyelvi modell tölti be.

{: .note }

> **LLM ágens**: Olyan ágens, amely egy nyelvi modell segítségével, a kapott instrukciók alapján önállóan választja meg a következő lépését, és a feladata megoldásához eszközöket és memóriát használ.

![Az LLM ágens felépítése]({{ site.baseurl }}/assets/llm-agent.png)

Egy LLM ágens az alábbi részekből épül fel:

- **Nyelvi modell**: értelmezi a feladatot, és eldönti, hogy mi legyen a következő lépés.
- **Instrukciók**: meghatározzák az ágens szerepét, feladatát és a betartandó szabályokat.
- **Eszközök** (_tools_): segítségükkel az ágens információt szerez a környezetéről, vagy beavatkozik abba.
- **Memória**: megőrzi a beszélgetés eddigi részét, illetve a hosszabb távon is fontos információkat.

### Mikor van szükségünk ágensre?

Nem minden LLM-et használó alkalmazás ágens. Ha előre pontosan ismerjük a lépéseket, akkor legtöbbször egy egyszerű **munkafolyamat** (_workflow_) is elegendő:

| Szempont               | Munkafolyamat                                  | Ágens                                                  |
| :--------------------- | :--------------------------------------------- | :----------------------------------------------------- |
| **Ki dönt a lépésekről?** | a fejlesztő, előre                          | a modell, futás közben                                 |
| **Kiszámíthatóság**    | magas                                          | alacsonyabb                                            |
| **Költség**            | jól becsülhető                                 | a lépések számától függ                                |
| **Példa**              | beérkező levelek lefordítása és összefoglalása | egy hiba okának felderítése és kijavítása a kódban     |

## Hogyan működik?

Az ágens működésének lényege egy egyszerű ciklus: a modell vagy meghív egy eszközt, vagy megadja a végső választ. Az eszköz eredménye bekerül az előzmények közé, így a modell a következő lépésnél már figyelembe tudja venni.

```python
def run_agent(model, tools: dict, task: str, max_steps: int = 5) -> str:
    history = [{"role": "user", "content": task}]

    for _ in range(max_steps):
        # Think: the model decides what to do next
        decision = model(history)

        if decision["type"] == "answer":
            return decision["content"]

        # Act: run the selected tool
        result = tools[decision["tool"]](**decision["arguments"])

        # Sense: the result becomes part of the context
        history.append({"role": "assistant", "content": str(decision)})
        history.append({"role": "tool", "content": str(result)})

    return "The task could not be completed within the step limit."
```

{: .warning }

> Mindig korlátozzuk a lépések számát! Enélkül egy elakadt ágens a végtelenségig ismételgetheti ugyanazt a sikertelen lépést, miközben a költségek folyamatosan nőnek.

## Gyakorlati példa - Ügyfélszolgálati ágens

A fenti ciklust szerencsére nem kell minden alkalommal magunknak megírni, ezt a keretrendszerek elvégzik helyettünk. Készítsünk a **PydanticAI** segítségével egy ágenst, amely egy webáruház vásárlóinak segít a rendeléseikkel kapcsolatban!

### 1) Ágens definiálása

```python
from pydantic_ai import Agent

ORDERS = {"A100": "shipped", "A200": "processing"}

support_agent = Agent(
    "openai:gpt-4o-mini",
    instructions=(
        "You are a customer support assistant of a webshop. "
        "Always use the tools to look up order information, never guess. "
        "If you cannot solve the problem, offer to contact a human colleague."
    ),
)

@support_agent.tool_plain
def get_order_status(order_id: str) -> str:
    """Get the current status of an order by its ID (e.g., 'A100')."""
    return ORDERS.get(order_id, "Order not found. Ask the customer to check the order ID.")

result = support_agent.run_sync("Where is my order A100?")
print(result.output)
```

Figyeljük meg, hogy sehol nem írtuk le, mikor kell meghívni a `get_order_status` eszközt. Ezt a modell dönti el az instrukciók és az eszköz leírása alapján.

### 2) Beszélgetés folytatása

Ahogy azt korábban láttuk, a modell nem emlékszik a korábbi kérésekre, ezért az előzményeket nekünk kell átadnunk. Ez az ágens rövid távú memóriája:

```python
follow_up = support_agent.run_sync(
    "And what about A200?",
    message_history=result.all_messages(),
)
print(follow_up.output)
```

Az _"And what about A200?"_ kérdés önmagában értelmezhetetlen lenne, az előzmények alapján viszont az ágens tudja, hogy egy másik rendelés állapotára vagyunk kíváncsiak.

### Hogyan írjunk jó instrukciókat?

❌ **Rossz**: _"Segíts az ügyfeleknek!"_ - Nem derül ki, hogy miben segíthet, és mit tegyen, ha elakad.

✅ **Jó**: _"Egy webáruház ügyfélszolgálatosa vagy. A rendelések állapotát mindig eszközzel kérdezd le! Ha nem tudod megoldani a problémát, ajánld fel, hogy egy munkatárs felveszi a kapcsolatot az ügyféllel!"_

{: .warning }

> Az instrukciók betartására nincs garancia! A fontos szabályokat (pl.: _ki férhet hozzá egy rendeléshez_) mindig a kódban is ellenőrizzük.

## Kommunikáció mint cselekvés

Egy ágens nem csak eszközökkel hathat a környezetére. A **beszédaktus-elmélet** szerint a kommunikáció is cselekvés: amikor az ágens visszakérdez, segítséget kér vagy átad egy feladatot egy másik ágensnek, azzal szintén a célja elérését segíti. Az ágensek egymás közötti kommunikációjáról az _LLM ágensek multiágens környezetben_ fejezetben olvashatunk bővebben.

## Keretrendszerek és szolgáltatások

Az ágensek elkészítéséhez és üzemeltetéséhez számos eszköz közül választhatunk:

| Eszköz                                         | Típus                 | Mire használható?                                                    |
| :--------------------------------------------- | :-------------------- | :------------------------------------------------------------------- |
| **PydanticAI**                                 | keretrendszer         | szolgáltatófüggetlen ágensek fejlesztése Python nyelven              |
| **OpenAI Agents SDK**                          | keretrendszer         | ágensek, eszközök és feladatátadás megvalósítása                     |
| **Google Agent Development Kit** (ADK)         | keretrendszer         | ágensek és multiágens rendszerek fejlesztése                         |
| **Google Gemini Enterprise Agent Platform**    | felhőszolgáltatás     | ágensek fejlesztése, futtatása és felügyelete a Google felhőjében    |

{: .warning }

> Ez a terület nagyon gyorsan változik. Az OpenAI vizuális ágenskészítője, az **Agent Builder** például 2026 novemberében megszűnt, a **Vertex AI Agent Builder** pedig a Gemini Enterprise Agent Platform részévé vált. Eszközválasztás előtt ezért mindig tájékozódjunk a hivatalos dokumentációból!

---

## Hivatkozások és források

[1] **Anthropic:** [Building effective agents](https://www.anthropic.com/research/building-effective-agents)

> Hasznos áttekintés a munkafolyamatok és az ágensek közötti különbségekről, gyakori tervezési mintákkal.

[2] **PydanticAI:** [Agents](https://pydantic.dev/docs/ai/core-concepts/agent/)

> Dokumentáció és használati példák az ágensek definiálásához.

[3] **PydanticAI:** [Messages and chat history](https://pydantic.dev/docs/ai/core-concepts/message-history/)

> Gyakorlati példák az előzmények kezelésére.

[4] **OpenAI:** [Agents SDK](https://openai.github.io/openai-agents-python/)

> Az OpenAI keretrendszerének dokumentációja.

[5] **Google:** [Agent Development Kit](https://adk.dev/)

> A Google keretrendszerének dokumentációja.
