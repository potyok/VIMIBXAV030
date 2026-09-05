---
layout: default
title: Multiágens rendszerek a gyakorlatban
parent: Tematika
nav_order: 14
---

# Multiágens rendszerek a gyakorlatban

Ez a fejezet valós esettanulmányokon keresztül mutatja be a multiágens rendszerek (MAS) gyakorlati és ipari alkalmazásait, rávilágítva a több autonóm entitás együttműködéséből fakadó hatékonyságnövekedésre. Részletesen elemzi a komplex üzleti és vállalati munkafolyamatok ágensalapú automatizációját, az elosztott információkereső és -elemző rendszerek működését, valamint a megvalósítás során felmerülő gyakorlati tervezési döntéseket és mérhető eredményeket.

## Gyakorlati példák

A következőkben megnézzük, hogyan tudunk létrehozni az A2A SDK segítségével egy multiágens rendszert, amelyben 3 ágens fog szerepelni: a `WeatherAgent`, a `FlightBookingAgent` és a `TripPlannerAgent`. A `WeatherAgent` képes lekérdezni az időjárási előrejelzéseket, illetve válaszolni időjárással kapcsolatos kérdésekre. A `FlighBookingAgent` repülőjegyet tud foglalkozni, amely kielégíti a felhasználói igényeket. Legvégül pedig a `TripPlannerAgent` feladata, hogy egy utazás foglalást lebonyolítson a felhasználó igényeinek megfelelően, ehhez a `WeatherAgent` és `FlightBookingAgent` ágensekkel kell kommunikálnia.

{: .warning }

> Az **A2A SDK** egy aktívan fejlesztett projekt, így előfordulhat, hogy a lentebb olvasható kódpéldák idővel elavulttá válnak, ezért mindig érdemes a hivatalos SDK dokumentációjából tájékozódni.

### WeatherAgent

Elsőlépésként definiáljuk a **PydanticAI** keretrendszer segítségével a `WeatherAgent` ágensünket, amely egy távoli (remote) MCP szervert használ ahhoz, hogy időjárással kapcsolatos kérdésekre válaszoljon (tételezzük fel, hogy ez az MCP szerver a `http://localhost:8000/mcp` URL-n keresztül érhető el).

```python
from pydantic_ai import Agent
from pydantic_ai.mcp import MCPToolset

weather_mcp_toolset = MCPToolset('http://localhost:8000/mcp')

weather_agent = Agent(
    model=MODEL,
    name='weather_agent',
    instructions="""You are a specialized weather forecast assistant. Your primary function is to utilize the provided tools to retrieve and relay weather information in response to user queries. You must rely exclusively on these tools for data and refrain from inventing information. Ensure that all responses include the detailed output from the tools used and are formatted in Markdown""",
    toolsets=[weather_mcp_toolset],
)
```

Miután létrehoztuk az ágensünket készítsük el a hozzá tartozó `AgentCard`-ot, amelyhez definiáljunk két képességet: az aktuális időjárás lekérdezése és időjárási előrejelzés kérése.

```python
from a2a.types import (
    AgentCapabilities,
    AgentCard,
    AgentInterface,
    AgentSkill,
)

get_current_weather_skill = AgentSkill(
    id='get_current_weather',
    name='Get current weather',
    description='Returns the current weather conditions for a given location',
    tags=['weather', 'current', 'conditions'],
    examples=['What is the weather like right now in Budapest?', 'Is it raining in London at the moment?'],
)

get_weather_forecast_skill = AgentSkill(
    id='get_weather_forecast',
    name='Get weather forecast',
    description='Returns the weather forecast for a given location and time period',
    tags=['weather', 'forecast', 'prediction'],
    examples=['What will the weather be like tomorrow in Debrecen?', 'Give me a 5-day forecast for Vienna.'],
)

weather_agent_card = AgentCard(
    name='weather_agent',
    url="http://localhost:10010/",
    version="1.0.0",
    description='Provides current weather conditions and forecasts.',
    skills=[get_current_weather_skill, get_weather_forecast_skill],
    default_input_modes=['text'],
    default_output_modes=['text'],
    capabilities=AgentCapabilities(
        streaming=True
    ),
    supported_interfaces=[
        AgentInterface(
            transport='JSONRPC',
            url='http://localhost:10010',
        )
    ],
)
```

Legvégül definiáljuk a `WeatherExecutor`-t, amely majd kezelni fogjuk az **A2A** üzeneteket.

```python
from a2a.server.agent_execution import AgentExecutor, RequestContext
from a2a.server.events import EventQueue
from a2a.server.tasks import TaskUpdater
from a2a.types import Part, TextPart
from a2a.utils import new_task


class WeatherExecutor(AgentExecutor):
    """An AgentExecutor that runs a PydanticAI Agent for weather."""

    def __init__(self, runner: Runner, agent: Agent, card: AgentCard):
        self.runner = runner
        self._card = card
        self.agent = agent

    async def execute(
        self,
        context: RequestContext,
        event_queue: EventQueue,
    ):
        query = context.get_user_input()

        task = context.current_task
        if not task:
            task = new_task(context.message)
            await event_queue.enqueue_event(task)

        updater = TaskUpdater(event_queue, task.id, task.context_id)

        result = await self.agent.run(query)

        await updater.add_artifact(
            [Part(root=TextPart(text=result.output))],
            name='weather_result',
        )
        await updater.complete()
```

Már csak el kell indítanunk a szerverünket az ágensünkkel, amelyet a legegyszerűbben így tehetünk meg:

```python
import uvicorn
from a2a.server.apps import A2AStarletteApplication
from a2a.server.request_handlers import DefaultRequestHandler
from a2a.server.tasks import InMemoryTaskStore
from google.adk.artifacts import InMemoryArtifactService
from google.adk.memory import InMemoryMemoryService
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService

runner = Runner(
    app_name=weather_agent_card.name,
    agent=weather_agent,
    artifact_service=InMemoryArtifactService(),
    session_service=InMemorySessionService(),
    memory_service=InMemoryMemoryService(),
)
agent_executor = WeatherExecutor(runner, weather_agent, weather_agent_card)

request_handler = DefaultRequestHandler(
    agent_executor=agent_executor, task_store=InMemoryTaskStore()
)

a2a_app = A2AStarletteApplication(
    agent_card=agent_card, http_handler=request_handler
)

uvicorn.run(a2a_app.build(), host="localhost", port=10010)
```

### FlightBookingAgent

Járjunk el a `WeaherAgent`-hez hasonlóan, itt is legyen egy távoli MCP szerver, amelyet az ágens arra tud használni, hogy repülőgépjáratokat tudjon keresni és foglalni (tételezzük fel, hogy ez az MCP szerver a `http://localhost:8001/mcp` URL-n keresztül érhető el)

```python
from pydantic_ai import Agent
from pydantic_ai.mcp import MCPToolset

flight_booking_mcp_toolset = MCPToolset('http://localhost:8001/mcp')

flight_booking_agent = Agent(
    model=LITELLM_MODEL,
    name='flight_booking_agent',
    instructions="""You are a specialized flight booking assistant. Your primary function is to utilize the provided tools to search for flights and book tickets in response to user queries. You must rely exclusively on these tools for data and refrain from inventing information. Ensure that all responses include the detailed output from the tools used and are formatted in Markdown""",
    toolsets=[flight_booking_mcp_toolset],
)
```

Most pedig definiáljunk az ágenshez tartozó `AgentCard`-ot.

```python
from a2a.types import (
    AgentCapabilities,
    AgentCard,
    AgentInterface,
    AgentSkill,
)

search_flights_skill = AgentSkill(
    id='search_flights',
    name='Search flights',
    description='Searches for available flights between two locations on a given date',
    tags=['flight', 'search', 'availability'],
    examples=['Are there any flights from Budapest to London next Friday?', 'Find me flights from Vienna to Debrecen tomorrow morning.'],
)

book_flight_skill = AgentSkill(
    id='book_flight',
    name='Book a flight',
    description='Books a flight ticket for the user based on the selected flight',
    tags=['flight', 'booking', 'ticket'],
    examples=['Book the 8 a.m. flight from Budapest to London for me.', 'Reserve a ticket on the cheapest flight to Vienna next Monday.'],
)

flight_booking_agent_card = AgentCard(
    name='flight_booking_agent',
    url="http://localhost:10020/",
    version="1.0.0",
    description='Searches for flights and books tickets.',
    skills=[search_flights_skill, book_flight_skill],
    default_input_modes=['text'],
    default_output_modes=['text'],
    capabilities=AgentCapabilities(
        streaming=True
    ),
    supported_interfaces=[
        AgentInterface(
            transport='JSONRPC',
            url='http://localhost:10020',
        )
    ],
)
```

Legvégül a `WeatherExecutor`-hoz hasonlóan definiáljuk a `FlightBookingExecutor`-t is, amely a `flight_booking_agent`-et futtatja majd le az **A2A** üzenetekre válaszolva.

```python
from a2a.server.agent_execution import AgentExecutor, RequestContext
from a2a.server.events import EventQueue
from a2a.server.tasks import TaskUpdater
from a2a.types import Part, TextPart
from a2a.utils import new_task


class FlightBookingExecutor(AgentExecutor):
    """An AgentExecutor that runs a PydanticAI Agent for flight booking."""

    def __init__(self, runner: Runner, agent: Agent, card: AgentCard):
        self.runner = runner
        self._card = card
        self.agent = agent

    async def execute(
        self,
        context: RequestContext,
        event_queue: EventQueue,
    ):
        query = context.get_user_input()

        task = context.current_task
        if not task:
            task = new_task(context.message)
            await event_queue.enqueue_event(task)

        updater = TaskUpdater(event_queue, task.id, task.context_id)

        result = await self.agent.run(query)

        await updater.add_artifact(
            [Part(root=TextPart(text=result.output))],
            name='flight_booking_result',
        )
        await updater.complete()
```

A `WeatherAgent` ágenshez hasonlóan készítsük el ennek az ágensnek is a szerverét:

```python
import uvicorn
from a2a.server.apps import A2AStarletteApplication
from a2a.server.request_handlers import DefaultRequestHandler
from a2a.server.tasks import InMemoryTaskStore
from google.adk.artifacts import InMemoryArtifactService
from google.adk.memory import InMemoryMemoryService
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService

runner = Runner(
    app_name=flight_booking_agent_card.name,
    agent=flight_booking_agent,
    artifact_service=InMemoryArtifactService(),
    session_service=InMemorySessionService(),
    memory_service=InMemoryMemoryService(),
)
agent_executor = FlightBookingExecutor(runner, flight_booking_agent, flight_booking_agent_card)

request_handler = DefaultRequestHandler(
    agent_executor=agent_executor, task_store=InMemoryTaskStore()
)

a2a_app = A2AStarletteApplication(
    agent_card=flight_booking_agent_card, http_handler=request_handler
)

uvicorn.run(a2a_app.build(), host="localhost", port=10020)
```

### TripPlannerAgent

Legvégül hozzuk létre a `TripPlannerAgent`-et is, amelynek egyetlen eszköze van, a `send_message_to`, ezen keresztül tud üzenetet küldeni a korábban létrehozott `WeatherAgent` és `FlightBookingAgent` ágenseknek. Az ágens inicializálásakor csatlakozunk a korábban definiált ágensszerverekhez (`weather_agent_card` és `flight_booking_agent_card`), és a kapcsolatokat egy, az ágens neve szerint indexelt map-ben tároljuk el, amelyet majd a `send_message_to` eszköz fog felhasználni.

```python
from uuid import uuid4

import httpx
from a2a.client import A2AClient
from a2a.types import (
    AgentCard,
    Message,
    MessageSendParams,
    Part,
    Role,
    SendMessageRequest,
    TextPart,
)
from pydantic_ai import Agent

REMOTE_AGENT_CARDS = [weather_agent_card, flight_booking_agent_card]


class TripPlannerAgent:
    """A PydanticAI agent that plans trips by delegating to the remote WeatherAgent and FlightBookingAgent."""

    def __init__(self, remote_agent_cards: list[AgentCard]):
        self.connections: dict[str, A2AClient] = {}
        for card in remote_agent_cards:
            httpx_client = httpx.AsyncClient(timeout=30)
            self.connections[card.name] = A2AClient(httpx_client=httpx_client, agent_card=card)

        agent_names = ', '.join(self.connections.keys())

        self.agent = Agent(
            model=MODEL,
            name='trip_planner_agent',
            instructions=f"""You are a trip planning assistant. Your task is to carry out a trip booking that satisfies the user's needs. You have no tools of your own to check the weather or book flights; instead you must delegate these tasks to the specialized remote agents available to you ({agent_names}) via the `send_message_to` tool. Use the `weather_agent` to look up weather forecasts relevant to the trip, and the `flight_booking_agent` to search for and book flights. Combine their responses to put together a complete trip plan that satisfies the user's request. Always relay the detailed output received from the remote agents and format your final answer in Markdown.""",
            tools=[self.send_message_to],
        )

    async def send_message_to(self, name: str, msg: str) -> str:
        """Sends a message to one of the remote agents and returns its response.

        Args:
            name: The name of the remote agent to contact (e.g. 'weather_agent' or 'flight_booking_agent').
            msg: The message to send to the remote agent.
        """
        client = self.connections[name]

        request = SendMessageRequest(
            id=str(uuid4()),
            params=MessageSendParams(
                message=Message(
                    role=Role.user,
                    message_id=str(uuid4()),
                    parts=[Part(root=TextPart(text=msg))],
                )
            ),
        )

        response = await client.send_message(request)
        return response.model_dump_json()


trip_planner_agent = TripPlannerAgent(REMOTE_AGENT_CARDS).agent
```

Ezzel el is készültünk a multiágens rendszerünkkel.

---

## Hivatkozások és források

[1] **A2A:** [The Agent2Agent Protocol](https://github.com/a2aproject)

> Hivatalos Github projekt az A2A protokollhoz.

[2] **PydanticAI:** [Documentation](https://pydantic.dev/docs/ai/overview/)

> Dokumentáció és használati példák a PydanticAI keretrendszerhez.

[3] **A2A:** [Python SDK](https://github.com/a2aproject/a2a-python)

> Az A2A hivatalos Python implementációja.

[4] **A2A:** [Python examples](https://github.com/a2aproject/a2a-samples/tree/main/samples/python)

> Gyakorlati példák az A2A Python SDK-jának használatára.
