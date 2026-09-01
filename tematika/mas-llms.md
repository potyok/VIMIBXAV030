---
layout: default
title: LLM ágensek multiágens környezetben
parent: Tematika
nav_order: 13
---

# LLM ágensek multiágens környezetben

Ez a fejezet a nagy nyelvi modellekre épülő autonóm ágensek közötti szabványosított kommunikációs és együttműködési protokollokat (például az Agent2Agent / A2A keretrendszereket) mutatja be. Részletesen vizsgálja az ágensek közötti képességfelderítés (capability discovery) és a dinamikus feladatmenedzsment mechanizmusait, miközben kiemelt figyelmet fordít az elosztott ágenshálózatok biztonsági, hitelesítési és interoperabilitási kihívásaira, valamint azok robusztus gyakorlati megoldásaira.

## MCP vs. kommunikációs protokollok

A korábbi fejezetek során már megismerkedtünk az LLM-alapú ágensek fejlesztésével, amelyre számtalan keretrendszer (LangChain, PydanticAI, CrewAI, stb.) és modell (GPT, Gemini, Claude, stb.) közül választhatunk. Felmerül a kérdés, hogy hogyan lehet ezeket a különböző módon definiált ágensek mégis egy multiágens rendszerben használni. Ehhez ugyanis azt kell garantálni, hogy az ágensek egymás közötti interakciói minél egységesebbek legyenek, hogy a fejlesztőnek, aki összeszeretne kötni két ilyen LLM-ágenst, annak lehetőleg ne kelljen figyelembe venni, hogy hogyan definiálták azokat. Hasonló megfontolást már az MCP esetén is megfigyeltünk, ott ugyanis egységesíteni akarták az eszközök elérését és használatát. Most pedig nézzük meg, hogy miért van szükségünk külön kommunikációs protokollra és nem elegendő csak az MCP kibővítése:

| Szempont                  | Model Context Protocol (MCP)                | Kommunikációs protokkolok                                      |
| :------------------------ | :------------------------------------------ | :------------------------------------------------------------- |
| **Miket kötnek össze?**   | eszközöket, erőforrásokat ágensekkel        | ágenseket ágensekkel                                           |
| **Mi a céljuk?**          | egységes eszközhívási interfész kialakítása | ágensek közötti kommunikáció és feladatmegosztás egységesítése |
| **Mit tesznek lehetővé?** | ágensek képességeinek kiterjesztését        | ágensek közötti kollaborációt                                  |

Most pedig nézzük meg, hogy milyen kommunikációs protokollokat használhatunk az LLM-ágensek együttműködésének kialakításához.

## Agent Communication Protocol (ACP)

Az első ilyen protokoll az **ACP**, amely a kliens-szerver architektúrát követi. Az **ACP** egy egységesen hívható API mögé rejti el az ágenseket, ezáltal a hívó felek számára láthatatlan marad az ágens pontos felépítése. Az **ACP** egységesíti azokat az üzenet struktúrákat, amelyeken keresztül az ágensek üzenhetnek egymásnak. A protokoll lehetővé teszi az ágensek felderítését, amely azt jelenti, hogy a webszolgáltatásokhoz hasonló módon kereshetővé vállnak az ágensek.

{: .warning }

> Az **ACP** protokoll önálló fejlesztését 2025-ben befejezték és a protokoll beépült az **Agent to Agent** (_A2A_) protokollba.

### Agent Manifest

Az **Agent Manifest** állomány az **ACP** protokoll ágens felderítést segítő leíró állománya, amelyet a protokoll szerint a `[domain]/.well-known/agent.yml` URL-en keresztül bárki elérhet. Ez a leíró tartalmazza azokat az információkat, amelyek alapján meghatározható az ágens képességei, illetve az, hogy milyen bemeneteket képes fogadni és kimeneteket adni az ágens.

#### Példa

```json
{
  "name": "Flight Booking Agent",
  "description": "Helps book flights",
  "input_content_types": ["text", "text/plain"],
  "output_content_types": ["text", "text/plain"],
  "metadata": {
    "annotations": {},
    "documentation": "The agent helps with booking flight given criteria",
    "license": "Apache-2.0",
    "programming_language": "Python",
    "natural_languages": ["en"],
    "framework": "BeeAI",
    "capabilities": [
      {
        "name": "Book a flight",
        "descripton": "Helps with booking flight given a criteria"
      }
    ]
  }
}
```

## Agent to Agent (A2A)

Az **A2A** a **Google** saját fejlesztésű nyíltforrású ágens kommunikációs protokollja. Az **ACP**-hez hasonlóan szerver-kliens architektúrát követi, ugyanakkor bevezeti feladat (_task_) fogalmát. A feladatokat olyan végrehajtatndó egységek, amelyek valamilyen eredménnyel (_artifact_) zárulnak, a feladatok végrehajtása teljesen aszinkron, így a feladatok állapota követhető egy azonosítón keresztül. Így tehát ez a protokoll nem csak egységesíti a kommunikáció menetét, hanem azt is definiálja, hogy az ágensek miképp adjanak egymásnak feladatokat és azokat miképp valósítsák meg.

### Kanonikus adatmodellek

- **Message** (üzenet): egy üzenetváltás a kliens és a szerver között, több részből (**Part**) is állhat
- **Part** (rész): a legkisebb egység az üzenetben vagy az artifaktumban (**Artifact**), lehet szöveg, fájl vagy strukturált adat
- **Artifact** (artifaktum): az ágens által előállított kimenet, több részből (**Part**) is állhat, a feladat (**Task**) eredményeként áll elő
- **Task** (feladat): az ágens által végrehajtandó feladatot definiálja

### Agent Card

Az **Agent Card** állomány az **A2A** protokoll ágens felderítést segítő leíró állománya, amelyet a protokoll szerint a `[domain]/.well-known/agent-card.json` URL-en keresztül bárki elérhet. Ez a leíró tartalmazza azokat az információkat, amelyek alapján meghatározható az ágens képességei, illetve az, hogy milyen bemeneteket képes fogadni és kimeneteket adni az ágens.

```json
{
  "name": "Flight Booking Agent",
  "description": "Helps book flights",
  "url": "http://localhost:10001/",
  "verion": "1.0.0",
  "capabilities": {
    "streaming": true,
    "pushNotifications": true,
    "stateTransitionHistory": false
  },
  "defaultInputModes": ["text", "text/plain"],
  "defaultOutputModes": ["text", "text/plain"],
  "skils": [
    {
      "id": "book_flight",
      "name": "Book a flight",
      "descripton": "Helps with booking flight given a criteria",
      "tags": ["Book flights"],
      "examples": ["Book a flight from London to Berlin on June 20, 2026"]
    }
  ]
}
```

## Agent Net Protocol (ANP)

Az **ANP** protokoll célja, hogy megteremtse a decentralizált, internet felett működő ágens interakciókat. A biztonságos együttműködését teszi a központba, amelynek egyik fő része, hogy az ágensek egyértelműen azonosítani képeseket magukat, ehhez digitális aláírásokat használnak, amellyel ellenőrizhető, hogy egy ágens valóban az, aminek kiadja magát. Hasonlóan az előző két protokollhoz ez is lehetővé teszi, hogy az ágensek egy egységes kommunikációs interfészt alkalmazzanak, ezáltal a különböző ágensek könnyedén tudnak egymással interakcióba lépni.

### Agent Description

Az **Agent Description** állomány az **ANP** protokoll ágens felderítést segítő leíró állománya, amelyet a protokoll szerint a `[domain]]/.well-known/agent-descriptions` URL-en keresztül bárki elérhet. Ez a leíró tartalmazza azokat az információkat, amelyek alapján meghatározható az ágens képességei, illetve az, hogy milyen bemeneteket képes fogadni és kimeneteket adni az ágens. A leíró sajátossága, hogy **JSON-LD** formátumot követ, amely lehetővé teszi, hogy szemantikus információk is rögzíthetőek az egyes ágensekhez.

```json
{
  "@context": {
    "@vocab": "https://schema.org/",
    "did": "https://w3id.org/did#",
    "ad": "https://agent-network-protocol.com/ad#"
  },
  "@type": "ad:AgentDescription",
  "@id": "https://example.com/agents/flight/ad.json",
  "name": "Flight Booking",
  "did": "did:wba:example.com:flight",
  "owner": {
    "@type": "Organization",
    "name": "Online Flight Booking",
    "@id": "https://xxx.example.com"
  },
  "description": "The Online Flight Booking is a website to book a flight everywhere",
  "version": "1.0.0",
  "created": "2026-08-31T12:00:00Z",
  "securityDefinitions": {
    "didwba_sc": {
      "scheme": "didwba",
      "in": "header",
      "name": "Authorization"
    }
  },
  "security": "didwba_sc",
  "products": [
    {
      "@type": "Product",
      "name": "Flight tickets",
      "description": "Flight tickets.",
      "@id": "https://example.com/products/flight-ticket"
    }
  ],
  "interfaces": [
    {
      "@type": "ad:NaturalLanguageInterface",
      "protocol": "YAML",
      "url": "https://example.com/api/flight-ticket.yaml",
      "description": "Interact with the flight booking agent through natural language to book a flight."
    }
  ]
}
```

## Ágens topológiák

A következőkben megnézünk 3 gyakran alkalmazott ágens topológiát.

### Lánc topológia

A legegyszerűbb topológia, az ágensek egy determinisztikus adatfolyam mentén helyezkednek el, ahol előre definiált, melyik ágens, melyik ágens kimenetét kapja meg bemenetül. Amennyiben egy determinisztikus működést szeretnénk megvalósítani, akkor ezen topológia a legalkalasabb erre a célra.

![Chain topology]({{ site.baseurl }}/assets/chain-topology.png)

### Csillag topológia

A második leggyakrabban alkalmazott architektúra, amelyben kiemelt szerepet kapnak a `Controller` ágensek, amelyek feladata elsősorban az ágensek kommunikációjának összehangolása. Ez lényegében egy hierarchikus struktúra, ahol az ágensek a `Controller` ágens alá tartoznak, amely koordinálja az együttműködésüket.

![Star topology]({{ site.baseurl }}/assets/star-topology.png)

### Háló topológia

Ez a topológia lehetővé teszi, hogy az ágensek közvetítők nélkül, közvetlenül tudjanak egymással kommunikálni. Bár ránézésre kialakítása egyszerűnek tűnhet, azonban a kommunikáció kötetlensége miatt a legkiszámíthatatlanabb, hiszen bármely két ágens interakcióba léphez akárhányszor egymással. Továbbá az is megnehezíti a feladatot, hogy az ágensek között megosztott kontextus kezelése sem egy egyszerű feladat.

![Mesh topology]({{ site.baseurl }}/assets/mesh-topology.png)

## Hivatkozások és források

[1] **ACP:** [Get to know the Agent Communication Protocol](https://agentcommunicationprotocol.dev/introduction/welcome)

> Áttekintés az ACP protokoll felépítéséről és gyakorlati példák.

[2] **A2A:** [What is A2A protocol?](https://agentcommunicationprotocol.dev/introduction/welcome)

> Áttekintés az A2A protokoll felépítéséről és gyakorlati példák.

[3] **ANP:** [What is ANP?](https://www.agent-network-protocol.com/guide/#overview)

> Áttekintés az ANP protokoll felépítéséről és gyakorlati példák.
