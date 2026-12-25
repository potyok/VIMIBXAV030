---
layout: default
title: Ágensek eszközhasználata
parent: Tematika
nav_order: 6
---

# Ágensek eszközhasználata

Ez a fejezet az MI-ágensek környezetében végzett, külső eszközöket igénylő megfigyelések és beavatkozások működésébe nyújt betekintést, amelyek lehetővé teszik a modellek számára a zárt szöveges téren túli cselekvést. Részletesen bemutatja a strukturált eszközleírások (tool definitions) készítésének módszertanát, valamint az autonóm eszközválasztás és -futtatás folyamatát. A leírás kiemelt figyelmet fordít a modern Model Context Protocol (MCP) bemutatására, amely szabványosított és biztonságos hidat képez a nyelvi modellek, az adatforrások és a külső végrehajtó környezetek között.

## Mik azok az eszközök?

{: .note }

> Olyan kiterjesztései a nagy nyelvi modelleknek, amelyek lehetővé teszik a modellek számára:
>
> - hozzáférjenek aktuális (up-to-date) információkhoz,
> - ismétlődő feladatokat automatizáljanak,
> - hozzáférjenek külső szolgáltatásokhoz,
> - komplex munkafolyamatokat támogassanak

## Hogyan működik?

![Eszközhívás folyamata]({{ site.baseurl }}/assets/tool-mechanism.gif)

## Gyakorlati példák - Eszközfejlesztés

A következőkben néhány gyakorlati példát láthatunk arról, hogyan lehet eszközöket definiálni az LLM-ek számára, amelyeket működésük során fel tudnak használni egy-egy felhasználói kérés kiszolgálására.

### 1) Eszközök definiálása

Először készítsük el az OpenAI által definiált séma alapján az eszközünk leírását. A példában a `get_weather` eszközt készítjük el, amely a fenti animációban is látható eszközt valósítja meg, amelynek egyetlen paramétere van, amit mi most nevezzünk `location`-nek.

```python
tools = [
    {
        "type": "function",
        "name": "get_weather",
        "description": "Get the current weather conditions for a specific location.",
        "parameters": {
            "type": "object",
            "properties": {
                "location": {
                    "type": "string",
                    "description": "The city and state or country (e.g., 'Budapest' or 'New York').",
                },
            },
            "required": ["location"],
        },
    },
]
```

Ezután valósítsuk meg azt a függvényt, amely fent definiált eszköznek megfelel. _(A jelen példában egy beégetett értékkel fog visszatérni minden esetben a függvény)_

```python
def get_weather(location):
    return { 'loc': location, 'temp': 10 }
```

Legvégül ahhoz, hogy kipróbáljuk az elkészített eszközünket, használjuk az OpenAI API-ját és hívjunk egy GPT-4o-mini modellt, amely az eszközünket használja:

```python
from openai import OpenAI
import json

client = OpenAI()

# Step 1) Set up the initial user prompt
input_list = [{"role": "user", "content": "What's the weather like in Budapest today?"}]

response = client.responses.create(
    model="gpt-4o-mini",
    tools=tools,
    input=input_list,
)

input_list += response.output

for item in response.output:
    # Step 2) Check if the model requested a tool execution
    if item.type == "function_call":
        if item.name == "get_weather":
            location = json.loads(item.arguments)["location"]
            # Step 3) Execute the function using the arguments provided by the model
            weather = get_weather(location)
            # Step 4) Append the tool output to the conversation history
            input_list.append(
                {
                    "type": "function_call_output",
                    "call_id": item.call_id,
                    "output": json.dumps(weather),
                }
            )

print("Final input:")
print(input_list)
# Step 5) Send the tool execution results back to the model
response = client.responses.create(
    model="gpt-4o-mini",
    instructions="Respond only with the weather information returned by the tool.",
    tools=tools,
    input=input_list,
)

# Step 6) Display the model's final response
print("Final output:")
print(response.model_dump_json(indent=2))
print("\n" + response.output_text)
```

### 2) Eszközök definiálása 2.0

Most pedig nézzük meg, hogyan lehet az eszközdefiniálást sokkal letisztultabban megvalósítani, ehhez használjuk a Python-ban jól ismert `decorator`-okat, amelyekkel becsomagolhatjuk és kiegészíthetjük a függvényeink működését felesleges kódsorok írása nélkül.

A példában a korábban megvalósított `get_weather` eszközt készítjük el, immár egy néhány soros implementáció formájában. A fő változás, hogy most nem kell kézzel összeraknunk azt a sémát, amely megadja az eszköz definícióját, hiszen azt a `@function_tool` _(keretrendszerenként eltérhet a megnevezése)_ decorator automatikusan elvégzi majd helyettünk. Láthatjuk, hogy az eszköz leírása lényegében egy, a függvényhez megadott komment, és a `location` paraméter típusának a definiálásához is csak típust kellett rendelnünk a paraméterhez. Ezzel lényegében el is készült az eszközünk, amelyet például az előbb látott módon már használni is tudunk.

```python
@function_tool()
def get_weather(location: str):
    """Get the current weather conditions for a specific location."""
    return { 'loc': location, 'temp': 10 }
```

## Model Context Protocol

Miután megismerkedtünk azzal, hogyan készíthetünk különféle eszközöket az LLM-ágenseink számára, itt az idő, hogy szót ejtsünk a **Model Context Protocol**-ról (MCP) is. Az MCP egységesíti az eszközök fejlesztését továbbá lehetővé teszi, hogy egy egységes interfészen keresztül legyenek elérhetőek a különféle modellek számára. Az MCP-t az **Anthropic** dolgozta ki és megjelenését követően nagyon gyorsan elterjedt, hiszen jelentősen megkönnyíti az LLM-ágens alapú rendszerek fejlesztését.

## MCP architektúra

Az MCP a kliens-szerver architektúrára épít, ahol a szerver futhat akár lokálisan vagy távoli szerverként (remote) is. A kliens és a szerver közötti kommunikáció megvalósulhat HTTP-feletti kommunikációval vagy a standard bemenet/kimenet (stdio) használatával.

![Model Context Protocol]({{ site.baseurl }}/assets/mcp-architecture.png)

## MCP primitívek

{: .note }

> Az MCP 3 különböző primitívet definiál, amelyek az MCP szolgáltatásait hivatottak reprezentálni:
>
> 1. **eszközök** (tools): funkcionális műveletek, API hívások becsomagolva,
> 2. **erőforrások** (resources): adatforrások, amelyeket a modellek a kontextusukban felhasználhatnak,
> 3. **promptok**: újra felhasználható promptok gyűjteménye

## Gyakorlati példák - MCP

A következőkben egy egyszerű számolási feladatok megvalósítására alkalmas MCP szervert fogunk készíteni, amelynek a neve legyen `Calculator`. Ezen MCP szerver két eszközt definiál: az összeadást (`add`) és a szorzást (`multiply`). A szerver elkészítéséhez **FastMCP** Python-alapú implementációt fogjuk használni.

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Calculator", json_response=True)

@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b

@mcp.tool()
def multiply(a: int, b: int) -> int:
    """Multiply two numbers"""
    return a * b
```

Mint ahogy a fenti kód példából láthatjuk a `Calculator` MCP szerver elkészítését igen egyszerűen megtehetjük. Itt is kihasználjuk az eszközök definiálása során, hogy a sémájukat automatikusan generáljuk a `@mcp.tool()` decorator segítségével.

### Promptok és erőforrások

Most egészítsük ki a fenti `Calculator` MCP szerverünket egy prompttal (`@mcp.prompt`) és definiáljunk egy erőforrást (`@mcp.resource`) is, amely segítségével különféle matematikai állandókra adunk 10 tizedesjegyre pontos közelítő értékeket.

```python
@mcp.prompt(name="complex_calculation_example", description="Complex calculation example")
def get_complex_calculation_example():
    return [
        base.UserMessage("Calculate the result of 4 + 2 * 3!"),
        base.AssistantMessage(
            "First, I have to call the `multiply` tool with 2 and 3. "
            "When I get the result of 2 * 3, I have to call `add` with 4 and that result to get the final answer."
        )
    ]

@mcp.resource("math://constants")
def get_constants():
    """Get values of mathematical constants accurate to 10 decimal places"""
    return {
        'pi': 3.1415926535,
        'e': 2.7182818284
    }
```

### MCP szerver használata

Miután már elkészítettük az MCP szerverünket már csak az LLM-ágensünk számára kell megadnunk az elérhetőségét, hogy használatba vegye. Az LLM-ágens definiálásához használjuk a [**PydanticAI**](https://pydantic.dev/docs/ai/overview/) keretrendszert:

```python
from pydantic_ai import Agent
from pydantic_ai.toolsets.fastmcp import FastMCPToolset

toolset = FastMCPToolset("<MCP_HOST>:<MCP_PORT>/mcp")

math_agent = Agent("openai:gpt-4o-mini", toolsets=[toolset])
```

{: .warning }

> Az MCP szerver elérése attól függ, hogy milyen kommunikációs módon (HTTP/stdio) indítottuk el, ezért mindig annak megfelelően kell beállítani az ágens számára az elérhetőségét.

---

## Hivatkozások és források

[1] **OpenAI:** [Function calling](https://developers.openai.com/api/docs/guides/function-calling)

> Gyakorlati példák különféle eszközdefiniálási módokra.

[2] **PydanticAI:** [Function Tools](https://pydantic.dev/docs/ai/tools-toolsets/tools/)

> Gyakorlati példák a Pydantic AI eszközdefiniálási módjaira.

[3] **Anthropic:** [Python SDK](https://github.com/modelcontextprotocol/python-sdk)

> Az MCP hivatalos Python implementációja.

[4] **PydanticAI:** [MCPToolset](https://pydantic.dev/docs/ai/api/pydantic-ai/mcp/#pydantic_ai.mcp.MCPToolset)

> Dokumentáció és használati példák az MCP szerverek elérésére PydanticAI keretrendszerben.
