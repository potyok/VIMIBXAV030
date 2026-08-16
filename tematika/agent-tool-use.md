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

![Eszközhívás folyamata]({{ site.baseurl }}/assets/tool-mechanism.gif)
