---
layout: default
title: Ágensek fizikai környezetben
parent: Tematika
nav_order: 11
---

# Ágensek fizikai környezetben

Ez a fejezet a fizikai valóságban operáló MI-ágensek előtt álló kihívásokat vizsgálja, ahol a környezeti zaj, a bizonytalanság és a szigorú valós idejű működési kényszerek alapjaiban határozzák meg a rendszerek tervezését. Áttekinti a lokális futtatókörnyezetek kialakításának sajátosságait, az Edge AI és IoT eszközök erőforrás-korlátai közötti hatékony üzemeltetést (számítási kapacitás, energiafogyasztás, hálózati késleltetés), valamint konkrét esettanulmányokon keresztül szemlélteti a peremhálózati ágensek gyakorlati megvalósítását és megbízható működését.

## Miben más a fizikai környezet?

Egy szoftveres ágens környezete megvárja, amíg az ágens gondolkodik. A fizikai világ viszont nem áll meg: egy 130 km/h sebességgel haladó autó egyetlen másodperc alatt körülbelül 36 métert tesz meg, akár döntött már az ágens, akár nem.

| Szempont          | Szoftveres környezet                          | Fizikai környezet                                     |
| :---------------- | :-------------------------------------------- | :---------------------------------------------------- |
| **Érzékelés**     | jellemzően pontos, strukturált adatok         | zajos, mintavételezett mérések                        |
| **Időzítés**      | a késés többnyire csak kellemetlen            | a késés balesethez is vezethet                        |
| **Beavatkozás**   | gyakran azonnali és visszavonható             | időigényes, és sokszor visszafordíthatatlan           |
| **Visszajelzés**  | sokszor nehéz mérni (pl.: _jó-e egy szöveg_)  | gyakran jól mérhető (pl.: _hőmérséklet, fogyasztás_)  |

## Kihívások

### 1) Bizonytalan érzékelés

Az _MI ágensek a gyakorlatban_ fejezetben már láttuk, hogyan vonhatjuk össze több hőmérő mérését. De mit tegyünk, ha azt kell eldöntenünk, hogy van-e akadály az úton, és a szenzoraink néha tévednek?

Ilyenkor a **Bayes-tétel** segít: minden újabb mérés alapján frissítjük, mennyire tartjuk valószínűnek az akadály jelenlétét. A példában feltételezzük, hogy a két szenzor egymástól függetlenül téved.

```python
def update(prior: float, hit_rate: float, false_alarm_rate: float) -> float:
    """Update the probability of an obstacle after a sensor detected one."""
    detected = prior * hit_rate + (1 - prior) * false_alarm_rate
    return prior * hit_rate / detected

belief = 0.1  # Initial probability of an obstacle

belief = update(belief, hit_rate=0.9, false_alarm_rate=0.1)   # Camera
print(round(belief, 2))  # 0.5

belief = update(belief, hit_rate=0.8, false_alarm_rate=0.05)  # Radar
print(round(belief, 2))  # 0.94
```

Láthatjuk, hogy a kamera jelzése után még csak 50% az akadály valószínűsége, a radar megerősítésével azonban már 94%.

### 2) Valós idejű működés

{: .note }

> **Valós idejű rendszer** (_real-time system_): Olyan rendszer, amelynél nem elég a helyes eredmény, annak egy megadott **határidőn belül** kell elkészülnie.

Emiatt az átlagos futásidő önmagában félrevezető. Hasonlítsunk össze két megoldást 100 ms-os határidő mellett:

```python
from statistics import mean

steady = [50, 52, 48, 51, 49, 50, 52, 48, 50, 50]  # Response times in ms
bursty = [20, 20, 20, 20, 20, 20, 20, 20, 20, 200]

for name, times in [("steady", steady), ("bursty", bursty)]:
    print(name, mean(times), max(times), max(times) <= 100)

# steady 50 52 True
# bursty 38 200 False
```

❌ **Rossz**: `bursty` - Átlagosan gyorsabb, de időnként lekési a határidőt.

✅ **Jó**: `steady` - Átlagosan lassabb, de a mérések során mindig időben válaszolt.

Az LLM-ek futásideje nehezen jósolható meg, hiszen függ a válasz hosszától, felhőszolgáltatásnál pedig a hálózattól és a terheléstől is. Ezért ne közvetlenül rájuk bízzuk az időkritikus döntéseket, és mindig legyen egy **biztonságos alapértelmezett** lépésünk:

```python
import asyncio

async def decide(planner, observation: str, timeout: float) -> str:
    try:
        return await asyncio.wait_for(planner(observation), timeout)
    except asyncio.TimeoutError:
        return "slow_down"  # Safe default action

async def slow_planner(observation: str) -> str:
    await asyncio.sleep(1)  # Simulate a slow model
    return "overtake"

print(asyncio.run(decide(slow_planner, "car ahead", timeout=0.1)))  # slow_down
```

### 3) Gyors és lassú döntések szétválasztása

Gyakori megoldás, hogy az ágenst több szintre bontjuk. A lassabb szint megtervezi, hogy **mit** szeretnénk elérni, a gyors szint pedig folyamatosan gondoskodik arról, **hogyan** valósuljon ez meg.

![Gyors és lassú szint együttműködése]({{ site.baseurl }}/assets/layered-control.png)

Így a gyors szint akkor is képes stabilan tartani a robotot vagy lefékezni a járművet, amikor a tervező még gondolkodik.

{: .warning }

> Egy szimulátorban jól működő ágens a valóságban még hibázhat! A szimulációt legtöbbször mi magunk léptetjük, ezért az időzítési problémák sokszor csak a valódi eszközön derülnek ki.

## Edge AI

{: .note }

> **Edge AI**: Olyan megközelítés, amelynél az MI-modell az adat keletkezésének helyén vagy annak közelében fut (pl.: _járműben, kamerában, szenzoron_), nem pedig egy távoli adatközpontban.

| Szempont                  | Felhő                                   | Edge eszköz                                      |
| :------------------------ | :-------------------------------------- | :----------------------------------------------- |
| **Késleltetés**           | a hálózattól is függ                    | nincs hálózati késleltetés                       |
| **Működés hálózat nélkül**| nem lehetséges                          | lehetséges                                       |
| **Számítási kapacitás**   | nagy, könnyen bővíthető                 | korlátozott                                      |
| **Energiafogyasztás**     | az eszköz szempontjából alacsony        | az akkumulátort terheli                          |
| **Adatvédelem**           | az adatok elhagyják az eszközt          | az adatok helyben maradhatnak                    |

A kettőt gyakran érdemes kombinálni: az eszköz helyben dolgozza fel a méréseket, és csak a **lényeget** küldi tovább. Egy vadkamerának például nem kell folyamatosan továbbítania a képeket, elég annyit üzennie: _"2 őz a keleti kapunál"_.

### Mennyi ideig bírja az akkumulátor?

Egy akkumulátoros eszköznél sokat számít, hogy milyen gyakran futtatjuk a modellt. Számoljunk egy 50 Wh kapacitású akkumulátorral _(a fogyasztási adatok kitaláltak)_:

```python
def battery_life(capacity_wh: float, active_w: float, idle_w: float, active_ratio: float) -> float:
    average_w = active_w * active_ratio + idle_w * (1 - active_ratio)
    return capacity_wh / average_w

print(round(battery_life(50, active_w=6, idle_w=0.5, active_ratio=1)))       # 8 hours
print(round(battery_life(50, active_w=6, idle_w=0.5, active_ratio=10 / 600)))  # 85 hours
```

Ha a modell folyamatos futtatása helyett 10 percenként csak 10 másodpercre ébresztjük fel az eszközt, akkor az üzemidő 8 óráról 85 órára nő.

### Lokális futtatókörnyezetek

A modelleket az edge eszközökre jellemzően kisebb méretben, a _Teljesítmény és fenntarthatóság_ fejezetben megismert módszerekkel (pl.: _kvantálás, metszés_) tömörítve telepítjük. A futtatásukhoz többek között az alábbi eszközöket használhatjuk:

- **LiteRT** (korábbi nevén TensorFlow Lite): modellek futtatása mobil és beágyazott eszközökön
- **ONNX Runtime**: különböző keretrendszerekben tanított modellek futtatása egységes formátumban
- **Ollama**: nyelvi modellek egyszerű futtatása erősebb helyi eszközökön

## Esettanulmány - Robotok vezérlése

Nézzük meg, hogyan jelennek meg a fenti elvek két valós robotvezérlő rendszerben! Mindkettő kameraképek és szöveges utasítások alapján irányít robotokat:

|                          | RT-2 (Google DeepMind, 2023)                            | Helix (Figure, 2025)                                                 |
| :----------------------- | :------------------------------------------------------ | :------------------------------------------------------------------- |
| **Felépítés**            | egyetlen nagy modell                                    | két együttműködő modell                                              |
| **Modellméret**          | 55 milliárd paraméter (a legnagyobb változat)           | tervezés: 7 milliárd, mozgás: 80 millió paraméter                    |
| **Hol fut?**             | felhőben                                                | a robot fedélzetén                                                   |
| **Döntések gyakorisága** | másodpercenként 1-3 _(az 5 milliárdos változatnál kb. 5)_ | tervezés: másodpercenként 7-9, mozgás: másodpercenként 200         |

Az RT-2 megmutatta, hogy egy nagy modell az interneten tanult tudását a fizikai világban is hasznosítani tudja, a mérete azonban korlátozza a sebességét. A Helix ezt a gyors és a lassú szint szétválasztásával oldja fel. _(A Helix adatai a gyártó saját közléséből származnak.)_

---

## Hivatkozások és források

[1] **Anthony Brohan et al.:** [RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control](https://arxiv.org/abs/2307.15818)

> Az RT-2 modellt bemutató cikk.

[2] **Figure:** [Helix](https://www.figure.ai/news/helix)

> A Helix rendszer felépítésének bemutatása a fejlesztőktől.

[3] **IBM:** [What is edge AI?](https://www.ibm.com/think/topics/edge-ai)

> Érdekes olvasmány az Edge AI előnyeiről és alkalmazásairól.

[4] **Google:** [LiteRT](https://developers.google.com/edge/litert/overview)

> Dokumentáció a modellek mobil és beágyazott eszközökön történő futtatásához.

[5] **ONNX Runtime:** [Documentation](https://onnxruntime.ai/)

> Az ONNX Runtime hivatalos oldala.
