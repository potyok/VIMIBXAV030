---
layout: default
title: Teljesítmény és fenntarthatóság
parent: Tematika
nav_order: 9
---

# Teljesítmény és fenntarthatóság

Ez a fejezet az MI-ágensek teljesítménymérésének és objektív kiértékelésének módszertanát mutatja be, részletezve a feladatvégrehajtás pontosságát, hatékonyságát és megbízhatóságát mérő legfontosabb metrikákat és iparági benchmarkokat. Átfogó képet nyújt az ágensalapú architektúrák üzemeltetési költségelemzéséről és fenntarthatósági tényezőiről – különös tekintettel a tokenhasználatra, a késleltetésre és az energiaigényre –, mindezt konkrét, kis és nagy nyelvi modelleket (SLM, LLM) összehasonlító esettanulmányokon keresztül szemléltetve.

## Miért nehéz ágenseket tesztelni?

Egy hagyományos függvénynél könnyű dolgunk van: adott bemenetre mindig ugyanazt a kimenetet várjuk. Az ágenseknél azonban ugyanaz a feladat több úton is megoldható, és kétszer futtatva eltérő eredményt is kaphatunk. Ezért itt nem elég egyszer kipróbálni a rendszert, hanem folyamatosan **mérnünk** kell a teljesítményét.

Azt is érdemes szem előtt tartani, hogy több lépés során a hibák lehetősége halmozódik. Ha egy ágens minden lépést 95%-os eséllyel hajt végre helyesen, akkor egy 10 lépéses feladatot már csak nagyjából 60%-os eséllyel old meg hibátlanul:

```python
print(round(0.95 ** 10, 2))  # 0.6
```

## Mit mérjünk?

| Szempont            | Metrika                                              | Kérdés                                        |
| :------------------ | :--------------------------------------------------- | :-------------------------------------------- |
| **Sikeresség**      | sikeresen megoldott feladatok aránya                 | Megoldotta a feladatot?                       |
| **Megbízhatóság**   | többszöri futtatásból mindegyik sikeres-e            | Mindig megoldja?                              |
| **Hatékonyság**     | lépések és eszközhívások száma                       | Felesleges kitérők nélkül jutott el a célig?  |
| **Késleltetés**     | a teljes válaszidő                                   | Elég gyors a felhasználónak?                  |
| **Költség**         | tokenhasználat, egy sikeres megoldásra jutó költség  | Megéri?                                       |

### Gyakorlati példa - Sikeresség és megbízhatóság

Tegyük fel, hogy három feladatot futtattunk le négyszer-négyszer, és feljegyeztük, hogy sikeres volt-e a megoldás:

```python
results = {
    "find_order": [True, True, True, True],
    "refund_order": [True, True, False, True],
    "change_address": [True, False, True, True],
}

runs = [run for task_runs in results.values() for run in task_runs]
success_rate = sum(runs) / len(runs)
reliability = sum(all(task_runs) for task_runs in results.values()) / len(results)

print(round(success_rate, 2))  # 0.83
print(round(reliability, 2))   # 0.33
```

Láthatjuk, hogy a futtatások 83%-a sikeres volt, mégis csupán a feladatok harmadát oldotta meg az ágens **minden** alkalommal. Egy éles rendszernél sokszor ez utóbbi a fontosabb.

## Benchmarkok

{: .note }

> **Benchmark**: Rögzített feladatokból és kiértékelési módszerből álló mérőeszköz, amely lehetővé teszi a különböző rendszerek összehasonlítását.

Néhány ismert benchmark, amelyek más-más képességet mérnek:

| Benchmark                                    | Mit mér?                                                                  |
| :------------------------------------------- | :------------------------------------------------------------------------ |
| **MMLU-Pro**                                 | tárgyi tudás és következtetés feleletválasztós kérdésekkel                |
| **Berkeley Function-Calling Leaderboard**    | eszközhívások helyessége                                                  |
| **SWE-bench**                                | valós GitHub hibajegyek megoldása                                         |
| **τ-bench**                                  | ügyfélszolgálati feladatok szimulált felhasználóval és betartandó szabályokkal |

{: .warning }

> A magas pontszám nem garancia arra, hogy a rendszer a mi feladatunkon is jól teljesít! A benchmarkok idővel elavulnak, a feladataik bekerülhetnek a tanítóadatok közé, és sokszor kifejezetten rájuk optimalizálják a modelleket.

## Mennyibe kerül egy ágens?

Egy ágens egyetlen kérés során többször is meghívja a modellt, és minden híváskor elküldi az addigi előzményeket is. Emiatt a felhasznált tokenek száma a lépések számánál gyorsabban nőhet.

A modellválasztásnál sem elég a hívások árát összehasonlítani, a hibák költségével is számolnunk kell. Nézzünk egy példát _(kitalált árakkal)_, ahol minden sikertelen megoldást egy munkatársnak kell kijavítania:

```python
def expected_cost(model_cost: float, success_rate: float, fix_cost: float) -> float:
    return model_cost + (1 - success_rate) * fix_cost

print(round(expected_cost(model_cost=0.020, success_rate=0.9, fix_cost=0.5), 3))   # 0.07  (large model)
print(round(expected_cost(model_cost=0.002, success_rate=0.6, fix_cost=0.5), 3))   # 0.202 (small model)
print(round(expected_cost(model_cost=0.002, success_rate=0.95, fix_cost=0.5), 3))  # 0.027 (small model, easy task)
```

Bár a kis modell hívása tizedannyiba kerül, a nehezebb feladaton végül mégis közel háromszor drágább. Az egyszerű feladaton viszont, ahol a kis modell is jól teljesít, egyértelműen megéri használni.

## Fenntarthatóság

A nagy modelleknek nem csak a tanítása, hanem a mindennapi használata is jelentős energiát igényel. Egyetlen kérés fogyasztása elenyészőnek tűnik, de naponta több millió kérésnél már egészen más a helyzet.

### Esettanulmány - Kis és nagy modellek energiaigénye

Egy 2025-ös kutatás 30 modell energiafelhasználását becsülte meg. A GPT-4.1 modellcsalád esetén az alábbi értékeket kapták kérésenként:

| Modell            | Közepes kérés (1000 bemeneti, 1000 kimeneti token) | Hosszú kérés (10 000 bemeneti, 1500 kimeneti token) |
| :---------------- | :------------------------------------------------- | :-------------------------------------------------- |
| **GPT-4.1**       | 3,161 Wh                                           | 4,833 Wh                                            |
| **GPT-4.1 mini**  | 1,545 Wh                                           | 2,122 Wh                                            |
| **GPT-4.1 nano**  | 0,575 Wh                                           | 0,827 Wh                                            |

Napi egymillió hosszú kérés esetén ez a legnagyobb modellnél körülbelül 4,8 MWh, a legkisebbnél pedig 0,8 MWh energiát jelent.

A kisebb modell azonban nem minden esetben fogyaszt kevesebbet: ugyanebben a kutatásban a GPT-4o mini hosszú kéréseknél valamivel több energiát igényelt, mint a GPT-4o, mert régebbi hardveren futott. Vagyis a modell mérete mellett a **hardver** és az **adatközpont** hatékonysága is sokat számít.

### Hogyan csökkenthetjük a költségeket?

- **Megfelelő méretű modell**: egyszerű feladatokhoz használjunk kisebb vagy specializált modellt.
- **Rövidebb kontextus**: csak a feladathoz szükséges információkat adjuk át a modellnek.
- **Gyorsítótárazás** (_caching_): az ismétlődő kéréseket ne számoljuk ki újra.
- **Kvantálás**: a modell súlyait kisebb pontossággal tároljuk, pl.: _egy 8 milliárd paraméteres modell súlyai 16 biten 16 GB, 4 biten már csak nagyjából 4 GB helyet foglalnak_
- **Metszés** (_pruning_): elhagyjuk a modell kevésbé fontos részeit.
- **Distilláció**: egy kisebb modellt tanítunk meg a nagyobb viselkedésének utánzására.

Az első pontot dinamikusan is megvalósíthatjuk: minden feladattal először a kis modell próbálkozik, és csak akkor fordulunk a nagyobbhoz, ha a válasz nem megfelelő.

![Kis és nagy modell kombinálása]({{ site.baseurl }}/assets/model-cascade.png)

{: .warning }

> Minden optimalizálás után mérjük újra a minőséget is! A kvantálás, a metszés és a kisebb modell használata egyaránt ronthatja a válaszok pontosságát.

---

## Hivatkozások és források

[1] **Nidhal Jegham et al.:** [How Hungry is AI?](https://arxiv.org/abs/2505.09598)

> Az esettanulmány alapjául szolgáló kutatás a modellek energia-, víz- és karbonlábnyomáról (v6 változat).

[2] **SWE-bench:** [Leaderboard](https://www.swebench.com/)

> Szoftverfejlesztési feladatokat megoldó rendszerek ranglistája.

[3] **UC Berkeley:** [Berkeley Function-Calling Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html)

> Modellek összehasonlítása az eszközhívási képességük alapján.

[4] **Shunyu Yao et al.:** [τ-bench](https://arxiv.org/abs/2406.12045)

> Az ágensek megbízhatóságát többszöri futtatással is mérő benchmark.

[5] **Hugging Face:** [Quantization](https://huggingface.co/docs/transformers/main/en/quantization/overview)

> Áttekintés a különféle kvantálási módszerekről.
