---
layout: default
title: MCP eszközök fejlesztése
parent: Tematika
nav_order: 7
---

# MCP eszközök fejlesztése

Ez a fejezet az MI-ágensek által használható eszközök fejlesztésének teljes folyamatát mutatja be, a specifikációtól és a tipikus futtatókörnyezetek kialakításától a robusztus implementációig. Részletesen elemzi a Model Context Protocol (MCP) alapú eszközök felépítését valós esettanulmányokon és népszerű MCP-gyűjteményeken keresztül, valamint körüljárja az ágensek autonóm, kódgenerálásra épülő önálló eszközfejlesztésének módszereit és biztonsági szempontjait.

## MCP szerver tervezése

Mielőtt nekiállnánk az MCP szerver implementálásának, először gondoljuk végig, hogy hogyan szeretnénk felépíteni a saját szerverünket. Legelőször is határozzuk meg, hogy milyen módon szeretnénk majd elérni (stdio/HTTP) a szerverünket, ehhez tekintsük át az alábbi szempontokat:

| Szempont / Jellemző           | Lokális (Local)                                 | Távoli (Remote)                                  |
| :---------------------------- | :---------------------------------------------- | :----------------------------------------------- |
| **Elérhetőség**               | Offline működés, internet nélkül is használható | Távolról is elérhető, hálózaton keresztül        |
| **Hálózati tényezők**         | Nincsenek hálózati hibák / késleltetés          | Hálózati kapcsolatot igényel (függ a hálózattól) |
| **Hozzáférés módja**          | Közvetlen elérés a helyi gépről                 | Hálózati protokollokon keresztüli elérés         |
| **Megosztás / Együttműködés** | Csak a helyi felhasználó éri el                 | Más kliensek / felhasználók is hozzáférhetnek    |

{: .warning }

> Első ránézésre egy MCP szerverről könnyedén hihetjük azt, hogy egy speciális Rest API. Ez részben igaz, azonban az eszközök kialakítása során nem a Rest API fejlesztés elveit kell követni, hanem úgy kell kialakítani azokat, hogy az LLM számára minél egyszerűbben használhatóak legyenek. És ez merőben eltérő gondolkodást igényel.

## Hasznos tippek eszközfejlesztéshez

A következőkben megnézünk néhány hasznos "tervezési mintát", amely hozzájárulhat ahhoz, hogy az általunk készített MCP szervereket az LLM-ek is hatékonyan tudják használni.

### 1) Eszközök elnevezése

Már a programozási alapismeretekből is megtanultuk, hogy az általunk készített függvényeket célszerű úgy elnevezni, hogy az kellően jól megragadja az adott függvény működését vagy célját. Nincs ez másképp az eszközöknél sem, sőt az eszközök leírása mellett ez a másik olyan fontos információ, ami alapján egyáltalán képes egy LLM az adott probléma megoldására legalkalmasabb eszközt kiválasztani. Ezért érdemes **egyértelmű** és az eszköz **céljának megfelelő** nevét választani. És amennyiben több MCP szervert is szeretnénk használni egyideűleg, akkor arra is érdemes lehet figyelni, hogy a szerverek között se legyenek névütközések, érdemes **névtereket** használni.

#### Példák

**A) Nem egyértelmű név**

❌ **Rossz**: `search` - Nem határozza meg, miben és/vagy mit tud keresni.

✅ **Jó**: `search_issue_ticket`

**B) Több MCP szerver**

Használni szeretnénk egyszerre a **Jira** és **Linear MCP** szervereket, ahol mindkettőben legyen elérhető eszköz a `search_issue_ticket`.

❌ **Rossz**: `search_issue_ticket` - Nem határozza meg egyértelműen, hogy melyik MCP szerverben lévőt szeretnénk használni.

✅ **Jó**: `jira_search_issue_ticket` és `linear_search_issue_ticket`

### 2) Eszközök megvalósítása

Amennyiben abból a feltevésből indulunk ki, hogy az MCP szerverek nagyon hasonlítanak a Rest API-kra, könnyedén arra a következtetésre juthatunk, hogy bontsunk minden logikát szét újrafelhasználható API hívásokra (eszközökre) és majd az LLM feladata lesz, hogy szépen összeválogassa azokat.

Azonban az MCP szerverek esetén legtöbbször előnyösebb, hogy a komplexebb folyamatokat nem kisebb eszközhívásokból építjük fel, amelyet az LLM-nek kell helyes sorrendben végig hivogatnia, hanem ezeket egyetlen eszköz formájában tesszük az LLM számára elérhetővé. Természetesen előfordulhat, hogy szükségünk lehet egy-egy részfolyamatra külön is, ilyenkor létrehozhatunk ezek számára is egy-egy dedikált eszközt.

Az is megfontolandó, hogy egy adott eszköz mekkora kontextus mennyiséggel tér vissza, hiszen minden eszközhívás visszatérési értékét a modell megkapja a kontextusablakába. Azaz könnyedén abba a problémába ütközhetünk, hogy egy-egy eszközhívás felemészti a rendelkezésre álló kontextusablakot és kiszorít belőle további hasznos részeket.

#### Példák

**A) Komplex eszközök**

Tegyük fel, hogy az MCP szerverünkön mozijegyeket lehet vásárolni és ezt most három eszköz egymás utáni használatával lehet megvalósítani: `select_seats`, `start_payment` és `print_tickets`.

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Cinema", json_response=True)

@mcp.tool()
def select_seats(seat_numbers: list[int]) -> int:
    ...

@mcp.tool()
def start_payment(order_id: int) -> int:
    ...

@mcp.tool()
def print_tickets(transaction_id: int) -> list[Ticket]:
    ...
```

Ezeket minden egyes vásárlás esetén ebben a sorrendben kell az LLM-nek meghívnia, a megfelelő paraméterek továbbadásával. Láthatjuk, hogy ez nem az igazi, ehelyett érdemes létrehozni egy `book_tickets` eszközt, amely paraméterében megkapja a kiválasztott ülőhelyeket és a fent leírt folyamatot megvalósítja.

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Cinema", json_response=True)

def select_seats(seat_numbers: list[int]) -> int:
    ...

def start_payment(order_id: int) -> int:
    ...

def print_tickets(transaction_id: int) -> list[Ticket]:
    ...

@mcp.tool()
def book_tickets(seat_numbers: list[int]) -> list[Ticket]:
    order_id = select_seats(seat_numbers)
    transaction_id = start_payment(order_id)
    tickets = print_tickets(transaction_id)

    return tickets

```

**B) Get all**

Bár manapság az LLM-ek kontextusablaka már nem annyira kicsi (elérik a több százezres vagy milliós token méreteket), mint a kezdeti modelleké, de a számítási kapacitás szempontjából még így is megfontolandó, hogy mennyi felesleges tokennel töltjük meg a modellek kontextusablakát. Esetünkben egy `get_all_records` eszköz minden hívás esetén az összes rekordot visszaadja az adatbázisból, ami bármennyi lehet (lehet csak 1, de akár 1 millió is). Azonban, ha csak néhány rekordra lenne szükségünk, akkor minden további rekord csak feleslegesen terheli a modellt.

Egy sokkal kifinomultabb megoldás, ha egy `search_by_filter` eszközt készítünk, amely lehetővé teszi a megfelelő szűrők beállításával, hogy akár az összes rekordot visszakapjuk, de elsődlegesen csak azokat fogja visszaadni, amelyek a szűrési feltételeknek eleget tesznek, ami várhatóan jóval kisebb kontextus mennyiséget jelent, mint ha mindig a teljes rendelkezésre álló rekordlistát odaadnánk az LLM-nek.

### 3) Eszközök hibakezelése

Előfordulhat, hogy az LLM rossz paraméterekkel hív meg egy eszközt, vagy valami félremegy egy eszköz végrehajtása során. Ilyenkor fel kell készítenünk a modellt, hogy mit csináljon, ha egy adott eszközhívás félremegy. Jó gondolatnak tűnhet, hogy dobjunk egy kivételt és majd ebből, illetve a programozói hibaüzenetből az LLM érteni fogja mi volt a probléma, de a valóság az, hogy ez legtöbbször csak összezavarja a modellt, vagy akár teljesen leállhat az ágens működése a hiba miatt.

Érdemes lehet szöveges visszatérési értékeket használni, ahol részletesen elmagyarázhatjuk mi volt az a probléma, ami a sikertelen eszközfutáshoz vezetett. Továbbá lehetőségünk van nem csak a hibát elmagyarázni, hanem azt is megmondani, hogy mi legyen ekkor az LLM következő lépése, így nem csak jobban megérti mi történt, hanem már azt is tudja mit kell tennie.

#### Példa

A példában a `send_message` eszköz képes egy adott `user_id`-val rendelkező felhasználónak egy üzenetet elküldeni. A hibakezelésnél odafigyeltünk arra, hogy lekezeljük, ha nem megfelelő a megadott `user_id`. Ami fontos, hogy nem egyszerűen tovább dobjuk a hibát a hívónak, hanem ehelyett egy részletes szöveges leírást adunk, amely alapján az LLM is jobban megérti a helyzetet.

```python
@mcp.tool()
def get_user_by_mail(mail: str) -> str:
    ...

@mcp.tool()
def send_message(user_id: str, msg: str) -> str:
    try:
        ...
        return "The message was sent successfully."
    except NotValidUserId:
        return (
            f"The message could not be sent because the specified user_id={user_id} is invalid. "
            "Call the `get_user_by_mail` tool to retrieve the `user_id` associated with the email address."
        )
```

---

## Hivatkozások és források

[1] **Anthropic:** [Writing effective tools for agents — with agents](https://www.anthropic.com/engineering/writing-tools-for-agents)

> Hasznos gyakorlati tippek hatékony eszközfejlesztéshez.

[2] **PydanticAI:** [Function Tools](https://pydantic.dev/docs/ai/tools-toolsets/tools/)

> Gyakorlati példák a Pydantic AI eszközdefiniálási módjaira.

[3] **Anthropic:** [Python SDK](https://github.com/modelcontextprotocol/python-sdk)

> Az MCP hivatalos Python implementációja.
