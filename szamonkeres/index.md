---
layout: default
title: Számonkérés
nav_order: 3
---

# Számonkérés

A tárgy teljesítéséhez a félév során **kisZH-kat** kell írni, valamint egy **házi feladatot** kell elkészíteni. A kisZH-k az előadások anyagának megértését mérik fel, a házi feladat során pedig a megszerzett tudást egy saját rendszer megtervezésében és megvalósításában lehet kamatoztatni.

{: .note }

> A házi feladatnak **multiágens rendszernek** kell lennie, azaz legalább 2-3, egymással együttműködő vagy versengő ágenst kell tartalmaznia. Az ágensek lehetnek klasszikusak, LLM-alapúak vagy a kettő kombinációi is.

{: .warning }

> A számonkérésekkel kapcsolatos pontos információkért (pl.: _időpontok, határidők, követelmények_) mindig a tárgy **Moodle** oldaláról tájékozódjunk!

## Házi feladat ötletek

Az alábbi ötletek kiindulási pontként szolgálnak, szabadon bővíthetőek és alakíthatóak.

| Ötlet                                | Típus       | Fő témakör                               |
| :----------------------------------- | :---------- | :--------------------------------------- |
| **1) Okosparkoló**                   | klasszikus  | aukció, versengő ágensek                 |
| **2) Raktári robotok**               | klasszikus  | feladatkiosztás, útvonaltervezés         |
| **3) Energiaközösség**               | klasszikus  | tárgyalás, igazságos elosztás            |
| **4) Kutatási asszisztensek**        | LLM-alapú   | RAG, források ellenőrzése                |
| **5) Szoftverfejlesztő csapat**      | LLM-alapú   | eszközhasználat, visszacsatolás          |
| **6) Vitázó ágensek**                | LLM-alapú   | szavazás, LLM as a Judge                 |
| **7) Ügyfélszolgálat**               | LLM-alapú   | védőkorlátok, Human in the loop          |
| **8) Okosotthon**                    | kombinált   | szabályozás, természetes nyelvű vezérlés |
| **9) Időpont-egyeztetés**            | kombinált   | preferenciák, tárgyalás                  |
| **10) Katasztrófa-elhárítás**        | kombinált   | szenzorfúzió, koordináció                |

### Klasszikus ágensek

#### 1) Okosparkoló

Egy városrészben az autók aukción versengenek a szabad parkolóhelyekért. Minden autó mást tart fontosnak: az egyik az olcsó helyet keresi, a másik a célhoz legközelebbit.

- **Ágensek**: több autó eltérő preferenciákkal, valamint az aukciókat lebonyolító parkolóházak
- **Vizsgálható kérdés**: hogyan változik az árak alakulása és a parkolóhelyek kihasználtsága első- és másodáras aukció esetén?
- **Továbbfejlesztés**: a parkolóházak a kereslet alapján tanulják meg a kikiáltási árat

#### 2) Raktári robotok

Egy rácsszerű raktárban több robot szállít csomagokat. Az új feladatokra a robotok ajánlatot tesznek a távolságuk és a töltöttségük alapján, majd ütközés nélkül kell eljutniuk a célba.

- **Ágensek**: legalább két szállítórobot és egy feladatokat kiíró koordinátor
- **Vizsgálható kérdés**: mennyivel gyorsabb az aukciós feladatkiosztás a véletlenszerűnél?
- **Továbbfejlesztés**: egy robot működés közben meghibásodik, és a többieknek át kell venniük a feladatait

#### 3) Energiaközösség

Napelemmel és akkumulátorral rendelkező háztartások kereskednek egymással. Aki éppen többet termel, eladhatja a felesleget, aki pedig keveset, az vásárolhat a szomszédjától vagy a hálózatról.

- **Ágensek**: legalább három háztartás eltérő fogyasztással és termeléssel
- **Vizsgálható kérdés**: hogyan alakul az összköltség és annak eloszlása, ha a legnagyobb összhasznot vagy ha a legrosszabbul járó felet tartjuk szem előtt?
- **Továbbfejlesztés**: a háztartások időjárás-előrejelzés alapján előre terveznek

### LLM-alapú ágensek

#### 4) Kutatási asszisztensek

A rendszer egy megadott témában forrásokat keres, majd hivatkozásokkal ellátott összefoglalót készít. Egy külön ágens ellenőrzi, hogy az állításokat valóban alátámasztják-e a megjelölt források.

- **Ágensek**: kereső, összefoglaló és tényellenőrző
- **Vizsgálható kérdés**: hány alátámasztatlan állítás marad a szövegben a tényellenőrzővel és anélkül?
- **Továbbfejlesztés**: a keresés saját fejlesztésű MCP szerveren keresztül érhető el

#### 5) Szoftverfejlesztő csapat

Az ágensek egy szövegesen megadott feladat alapján közösen készítenek el egy kisebb Python programot. A tesztelő lefuttatja a kódot, a hibákat pedig visszaküldi a fejlesztőnek javításra.

- **Ágensek**: tervező, fejlesztő és tesztelő
- **Vizsgálható kérdés**: hány feladatot old meg helyesen a csapat egyetlen ágenshez képest, és mennyivel több tokent használ fel?
- **Továbbfejlesztés**: egy biztonsági ágens sérülékenységeket keres a kódban

{: .warning }

> Az LLM által generált kódot mindig elszigetelt környezetben (pl.: _konténerben_) futtassuk!

#### 6) Vitázó ágensek

Egy eldöntendő kérdésben két ágens ellentétes álláspontot képvisel, és több körön át érvelnek egymással. A vita végén a bírálók szavazással döntenek arról, melyik oldal volt meggyőzőbb.

- **Ágensek**: két vitázó fél és legalább egy bíráló
- **Vizsgálható kérdés**: pontosabb-e a vita utáni döntés egyetlen modell közvetlen válaszánál olyan kérdéseknél, ahol ismert a helyes válasz?
- **Továbbfejlesztés**: több, különböző modellre épülő bíráló, eltérő szavazási módszerekkel

#### 7) Ügyfélszolgálat

Egy kitalált webáruház ügyfélszolgálatán az irányító ágens a megfelelő szakértőhöz továbbítja a beérkező kéréseket. A pénzvisszatérítéshez emberi jóváhagyás szükséges.

- **Ágensek**: irányító, rendelésekkel foglalkozó és számlázási ágens
- **Vizsgálható kérdés**: mennyire áll ellen a rendszer a prompt injekciós támadásoknak védőkorlátokkal és azok nélkül?
- **Továbbfejlesztés**: a teljes folyamat nyomon követése lenyomatok segítségével

### Klasszikus és LLM-alapú ágensek kombinációja

#### 8) Okosotthon

A fűtést, a világítást és az árnyékolást klasszikus ágensek szabályozzák szimulált szenzoradatok alapján. A lakó természetes nyelven adhat utasítást (pl.: _"Filmet szeretnék nézni, de ne legyen hideg!"_), amelyet egy LLM ágens fordít le célokká a többiek számára.

- **Ágensek**: LLM-alapú asszisztens, valamint fűtés-, világítás- és árnyékolásvezérlő
- **Vizsgálható kérdés**: mi történik, ha az ágensek céljai ütköznek, például az energiatakarékosság és a kényelem között?
- **Továbbfejlesztés**: a rendszer LLM nélkül is működőképes marad, ha a modell nem érhető el

#### 9) Időpont-egyeztetés

Minden résztvevőt egy saját ágens képvisel, amely a szövegesen megadott kérésekből (pl.: _"Pénteken délután inkább ne"_) egy LLM segítségével preferenciákat állít elő. Az időpontról ezután már egy klasszikus tárgyalási vagy szavazási protokoll dönt.

- **Ágensek**: legalább három résztvevő személyes ágense
- **Vizsgálható kérdés**: igazságosabb eredményt ad-e a klasszikus protokoll, mint ha az LLM ágensek szabadon beszélgetve egyeznének meg?
- **Továbbfejlesztés**: az ágensek nem árulják el egymásnak, hogy miért nem jó nekik egy időpont

#### 10) Katasztrófa-elhárítás

Egy szimulált területen drónok keresnek túlélőket zajos szenzorokkal. A méréseiket összevonva közös térképet készítenek, amely alapján egy LLM-alapú koordinátor javaslatot tesz a mentőcsapatok beosztására.

- **Ágensek**: legalább két felderítő drón, egy mentőegység és egy LLM-alapú koordinátor
- **Vizsgálható kérdés**: mennyivel gyorsabban találják meg a túlélőket az együttműködő drónok, mint az egymástól függetlenül keresők?
- **Továbbfejlesztés**: a drónok között időnként megszakad a kommunikáció

## Hasznos tippek

- **Kezdjük kicsiben**: először két ágenssel működjön a rendszer, és csak utána bővítsük.
- **Indokoljuk meg az ágenseket**: minden ágensnek legyen saját feladata vagy célja. Ha egy ágens elhagyható anélkül, hogy bármi változna, akkor valószínűleg nincs rá szükség.
- **Mérjünk**: hasonlítsuk össze a megoldásunkat egy egyszerűbb változattal, például egyetlen ágenssel.
- **Figyeljünk a költségekre**: LLM-alapú rendszernél korlátozzuk a lépések számát, és fejlesztés közben használjunk kisebb vagy helyben futó modellt.
- **Ne tegyük közzé az API-kulcsainkat**: a kulcsokat környezeti változókban tároljuk, és soha ne töltsük fel a kódtárba.
