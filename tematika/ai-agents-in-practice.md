---
layout: default
title: MI ágensek a gyakorlatban
parent: Tematika
nav_order: 2
---

# MI ágensek a gyakorlatban

Ez a fejezet valós esettanulmányokon keresztül mutatja be a klasszikus és modern MI-ágensek gyakorlati működését, az ipari automatizációtól az autonóm szoftveres rendszerekig. A leírás részletesen kitér a rendszerek gyakorlati megvalósítása során felmerülő legfőbb mérnöki és architekturális kihívásokra, beleértve a skálázhatóságot, a környezeti bizonytalanságok kezelését és a megbízhatóság biztosítását.

## Hol találkozhatunk ágensekkel?

A Bevezetésben megismert érzékelés - döntés - beavatkozás ciklus a legkülönbözőbb rendszerekben megjelenik. A következőkben négy példán keresztül nézzük meg, hogyan működnek az ágensek a gyakorlatban.

### 1) Önvezető gépjármű

Egy önvezető autó kívülről egyetlen ágensnek tűnik, valójában azonban több, különböző típusú és egymással együttműködő ágensből épül fel. A szenzorok adataiból a rendszer először felismeri a környezetét (pl.: _hol van az úttest, hol vannak a gyalogosok_), majd az önvezető algoritmus dönt a következő lépésről, amelyet a motorvezérlés, a kormányzás és a fékszabályozás hajt végre.

![Önvezető gépjármű felépítése]({{ site.baseurl }}/assets/self-driving-car.png)

### 2) Okosváros

Egy okosvárosban járművek, mérőeszközök, változtatható jelzésképű táblák és forgalomirányító berendezések működnek egymás mellett. Ezek az ágensek részben **versengenek** (pl.: _két autó ugyanarra a parkolóhelyre pályázik_), részben pedig **együttműködnek** (pl.: _az autók figyelmeztetik egymást egy balesetre_). A működés alapját közös szabályok, például a KRESZ adják.

### 3) Intelligens gyáregység

Itt többnyire különböző feladatú, de közös célért dolgozó ágensekkel találkozunk: a fúró- és hegesztőgépek megmunkálják az alkatrészeket, a szállítójárművek mozgatják azokat az állomások között, a minőségellenőrző állomás pedig kiszűri a hibás darabokat. A munkájukat egy központi komponens, az **orchestrator** hangolhatja össze.

### 4) Mikroszolgáltatások

Az ágensszemlélet tisztán szoftveres környezetben is hasznos. Egy mikroszolgáltatásokra (_microservices_) épülő alkalmazásban a frontend, a backend és az MI-komponensek önálló egységként működnek, akár több példányban is. Az orchestrator szerepét itt például a **Kubernetes** töltheti be, amely folyamatosan figyeli a rendszer állapotát, és ha egy példány leáll, akkor újat indít helyette.

### Összehasonlítás

| Példa                      | Mit érzékel?                      | Hogyan avatkozik be?                 | Ágensek viszonya                      |
| :------------------------- | :-------------------------------- | :----------------------------------- | :------------------------------------ |
| **Önvezető gépjármű**      | kamera-, radar- és lidaradatok    | gyorsít, fékez, kormányoz            | együttműködő                          |
| **Okosváros**              | forgalom, szabad parkolóhelyek    | jelzőlámpák és táblák vezérlése      | részben versengő, részben együttműködő |
| **Intelligens gyáregység** | alkatrészek és gépek állapota     | megmunkálás, szállítás               | együttműködő, központi koordinációval |
| **Mikroszolgáltatások**    | terhelés, futó példányok állapota | példányok indítása és leállítása     | együttműködő, központi koordinációval |

## Kihívások a megvalósítás során

### 1) Környezeti bizonytalanság

A valóságban a mérések zajosak, a szenzorok pedig időnként meghibásodnak, így az ágens sosem lehet teljesen biztos abban, hogy mi történik körülötte. Ezért érdemes több forrásból származó mérést összevetni egymással.

{: .note }

> **Szenzorfúzió**: Több szenzor mérésének összevonása annak érdekében, hogy pontosabb és megbízhatóbb képet kapjunk a környezetről, mint amit bármelyik szenzor önmagában adna.

#### Példa

**A) Azonos szenzorok**

Tegyük fel, hogy három egyforma hőmérőnk van, amelyek közül az egyik elromlott:

```python
from statistics import mean, median

readings = [21.2, 21.0, 35.0]  # The third sensor is faulty

print(round(mean(readings), 1))    # 25.7
print(round(median(readings), 1))  # 21.2
```

❌ **Rossz**: `mean` - Egyetlen hibás szenzor is jelentősen eltorzítja az eredményt.

✅ **Jó**: `median` - A kiugró érték nem befolyásolja érdemben az eredményt.

**B) Eltérő pontosságú szenzorok**

Ha a szenzoraink nem egyformán pontosak, akkor érdemes a pontosabbakra jobban támaszkodni. Ehhez súlyozzuk a méréseket a szenzorok hibájának (szórásának) négyzetével fordított arányban:

```python
def fuse(measurements: list[tuple[float, float]]) -> float:
    """Combine (value, standard deviation) pairs into a single estimate."""
    weights = [1 / std**2 for _, std in measurements]
    weighted_sum = sum(w * value for w, (value, _) in zip(weights, measurements))
    return weighted_sum / sum(weights)

print(round(fuse([(21.9, 1.0), (21.2, 0.2), (20.5, 0.5)]), 1))  # 21.1
```

Láthatjuk, hogy az eredmény a legpontosabb (0.2 szórású) szenzor méréséhez került a legközelebb. Hasonló elven működik a gyakorlatban széles körben alkalmazott **Kálmán-szűrő** is, amely emellett a mért mennyiség időbeli változását is figyelembe veszi.

### 2) Skálázhatóság

Az ágensek számának növekedésével a köztük lévő lehetséges kapcsolatok száma ennél jóval gyorsabban nő: 10 ágens között 45, 100 ágens között viszont már 4950 páronkénti kapcsolat lehetséges. Egy orchestrator egyszerűsíti a koordinációt, cserébe viszont szűk keresztmetszetté válhat.

### 3) Megbízhatóság

Fel kell készülnünk arra is, hogy egy-egy ágens kiesik. Segíthet, ha a fontos komponensekből több példány is fut, és ha előre meghatározzuk, hogy mi legyen a biztonságos működés hiba esetén (pl.: _az önvezető autó lehúzódik és megáll_).

{: .warning }

> Ha a teljes rendszert egyetlen orchestrator irányítja, akkor annak a leállása az összes ágens működését megbéníthatja (_single point of failure_). Ezért a központi komponens megbízhatóságára kiemelten oda kell figyelni.

---

## Hivatkozások és források

[1] **Kubernetes:** [Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)

> A Kubernetes működésének alapja, szintén egy termosztát példáján keresztül bemutatva.

[2] **Waymo:** [Waymo Driver](https://waymo.com/waymo-driver/)

> Egy valós önvezető rendszer szenzorainak és működésének bemutatása.

[3] **Alex Becker:** [Kalman Filter Tutorial](https://www.kalmanfilter.net/)

> Szemléletes, számpéldákkal kísért bevezetés a Kálmán-szűrő működésébe.
