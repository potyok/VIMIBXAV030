---
layout: default
title: Bevezetés
parent: Tematika
nav_order: 1
---

# Bevezetés

Ez a fejezet az intelligens ágens alapvető fogalmát és legfontosabb tulajdonságait mutatja be, részletesen körüljárva, hogyan képes egy autonóm rendszer érzékelni a környezetét és célvezérelt döntéseket hozni. A bevezető áttekintést nyújt a klasszikus mesterséges intelligencia (MI) ágensmodelljeiről – az egyszerű reflexágensektől a tanuló modellekig –, megteremtve az elméleti alapot az összetettebb MI-architektúrák megértéséhez.

## Mi az az ágens?

{: .note }

> **Ágens**: Olyan rendszer, amely érzékeli a környezetét, a megfigyelései alapján önállóan döntést hoz, majd a céljai elérése érdekében beavatkozik a környezetébe.

Ágens lehet egy önvezető autó, egy robotporszívó, de akár egy tisztán szoftveres rendszer is. Közös bennük, hogy jól meghatározott céljuk van. Fontos azonban, hogy ugyanahhoz a feladathoz eltérő célok is tartozhatnak: egy autó versenypályán a lehető leggyorsabban, közúton viszont a lehető legbiztonságosabban szeretne eljutni a célba.

## Hogyan működik?

Az ágens működése egy folyamatosan ismétlődő ciklusként írható le, amelyet **érzékelés - döntés - beavatkozás** (_sense - think - act_) ciklusnak nevezünk. A beavatkozás megváltoztatja a környezetet, amelyet az ágens a következő körben ismét megfigyel.

![Az ágens működési ciklusa]({{ site.baseurl }}/assets/agent-loop.png)

## Klasszikus ágensmodellek

Az ágenseket aszerint csoportosíthatjuk, hogy mi alapján hozzák meg a döntéseiket. Nézzük meg az egyes típusokat egy okosotthon fűtésvezérlésének példáján keresztül:

| Ágenstípus                                    | Mi alapján dönt?                               | Példa                                                     |
| :-------------------------------------------- | :--------------------------------------------- | :-------------------------------------------------------- |
| **Egyszerű reflexágens** (simple reflex)      | csak az aktuális megfigyelés                   | 20 °C alatt bekapcsolja a fűtést                          |
| **Modellalapú reflexágens** (model-based)     | megfigyelés és belső állapot                   | arra is emlékszik, hogy éppen fűt-e                       |
| **Célorientált ágens** (goal-based)           | egy elérendő cél                               | úgy időzít, hogy reggel 7-re 21 °C legyen                 |
| **Hasznosságorientált ágens** (utility-based) | a lehetséges kimenetelek hasznossága           | mérlegeli a kényelmet és a fűtés költségét                |
| **Tanuló ágens** (learning)                   | a korábbi tapasztalatok alapján javuló működés | megtanulja, hogy mikor szoktak otthon lenni a lakók       |

## Gyakorlati példa - Termosztát

Most pedig készítsük el a fenti táblázat első két ágensét! Az egyszerű reflexágens egyetlen szabályt követ:

```python
def reflex_agent(temperature: float) -> str:
    return "heat_on" if temperature < 20 else "heat_off"
```

Ez működik, de ha a hőmérséklet 20 °C körül ingadozik, akkor az ágens folyamatosan ki-be kapcsolgatja a fűtést. Ezen úgy segíthetünk, ha az ágens megjegyzi, hogy éppen fűt-e, és csak akkor vált, ha a hőmérséklet kilép a 19-21 °C közötti tartományból:

```python
class ModelBasedAgent:
    def __init__(self):
        self.heating = False  # Internal state

    def act(self, temperature: float) -> str:
        if temperature < 19:
            self.heating = True
        elif temperature > 21:
            self.heating = False
        return "heat_on" if self.heating else "heat_off"
```

Próbáljuk ki mindkét ágenst ugyanazokkal a mérésekkel:

```python
agent = ModelBasedAgent()

for temperature in [18.5, 19.9, 20.1, 19.8, 21.5, 19.9]:
    print(temperature, reflex_agent(temperature), agent.act(temperature))
```

| Mérés   | Egyszerű reflexágens | Modellalapú reflexágens |
| :------ | :------------------- | :---------------------- |
| 18.5 °C | `heat_on`            | `heat_on`               |
| 19.9 °C | `heat_on`            | `heat_on`               |
| 20.1 °C | `heat_off`           | `heat_on`               |
| 19.8 °C | `heat_on`            | `heat_on`               |
| 21.5 °C | `heat_off`           | `heat_off`              |
| 19.9 °C | `heat_on`            | `heat_off`              |

Láthatjuk, hogy az egyszerű reflexágens négyszer váltott, míg a belső állapottal rendelkező ágens csupán egyszer.

## Belief - Desire - Intention (BDI)

Összetettebb feladatok esetén érdemes különválasztani, hogy mit tud az ágens, mit szeretne elérni, és mit tesz ennek érdekében. Erre ad egy jól ismert modellt a **BDI**:

- **Belief** (hiedelem): amit az ágens a világról gondol, pl.: _"Hideg van a nappaliban."_
- **Desire** (vágy): amit az ágens el szeretne érni, pl.: _"Legyen 21 °C, mire a lakók hazaérnek."_
- **Intention** (szándék): a terv, amely mellett az ágens elköteleződött, pl.: _"16:30-kor bekapcsolom a fűtést."_

{: .warning }

> A hiedelem nem feltétlenül igaz! Egy hibás szenzor vagy egy másik ágenstől kapott téves információ is hamis hiedelemhez vezethet, ezért az ágensnek az új megfigyelései alapján folyamatosan frissítenie kell a hiedelmeit.

---

## Hivatkozások és források

[1] **Stuart Russell, Peter Norvig:** [Artificial Intelligence: A Modern Approach](https://aima.cs.berkeley.edu/)

> A mesterséges intelligencia alapműve, amelynek 2. fejezete részletesen bemutatja a klasszikus ágensmodelleket.

[2] **Anand S. Rao, Michael P. Georgeff:** [BDI Agents: From Theory to Practice](https://cdn.aaai.org/ICMAS/1995/ICMAS95-042.pdf)

> A BDI modell elméleti háttere és gyakorlati alkalmazása.
