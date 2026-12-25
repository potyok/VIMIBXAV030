---
layout: default
title: Biztonságosság és bizalom
parent: Tematika
nav_order: 10
---

# Biztonságosság és bizalom

Ez a fejezet a mesterséges intelligencia aktuális szabályozási kereteit (kiemelten az EU AI Act követelményeit) és a megfelelőségi tesztelés módszereit tekinti át, különös hangsúlyt fektetve az emberi értékekkel való összehangolásra (human-alignment). Részletesen vizsgálja az autonóm MI-ágensek működése során felmerülő egyedi kockázatokat – mint a megtévesztés, a sebezhetőségek kihasználása vagy az információelrejtés –, miközben gyakorlati útmutatást nyújt a rendszerek biztonságát és kontrollálhatóságát szavatoló működési védőkorlátok (guardrails) típusairól és hatékony implementációjáról.

## Mik azok a védőkorlátok?

A modern, LLM-alapú MI-rendszerek egyik legnagyobb veszélye a felügyelet nélküli működésből fakad. Ezek a modellek ugyanis gyakorlatilag bármilyen bemenetre képesek választ generálni, ami adott esetben lehet rosszindulatú szoftverkód (malware) vagy akár emberi életet veszélyeztető "orvosi tanács" is. E kockázatok kivédésére hozták létre a védőkorlátokat (_guardrails_), amelyek feladata mind a bemeneti, mind a modell által generált kimeneti tartalmak szűrése és validálása.

### Gyakori használati esetek

Most pedig nézzünk néhány gyakori használati esetet, amelyek során felmerül a védőkorlátok alkalmazásának lehetősége és létjogosultsága.

#### 1) Személyes információ kiszivárgásának elkerülése (PII)

A személyes információk kezelése egy alapvető adatvédelmi feladat, így ezen rendszerek használata közben is oda kell figyelnünk ezekre az adatokra. Ilyen adatnak számítanak az email címek, telefonszámok, IP címek és többek között a bankkártya számok is.

Több stratégia is létezik a detektált PII kezelésére:

- elfedés / helyettesítés pl.: `user@example.com` → `[REDACTED_EMAIL]`
- elmaszkolás pl.: `****-****-****-1234`
- hashelés pl.: egy determinisztikus hash értékkel helyettesítjük
- blokkolás - eldobjuk az ilyen tartalmú kéréseket

#### 2) Prompt injekció detektálása és blokkolása

Először nézzünk meg néhány fontos definíciót:

{: .note }

> **Prompt injekció**: A támadó egy rosszinduló utasítást helyez el a modell kontextusában (promptjában), amely segítségével megpróbálja a modell viselkedését rosszindulatúan befolyásolni. (pl.: _Ráveszi az automatikus válasz emailt készítő ágenst, hogy válaszolva a támadó emailjére küldje el az email cím tulajdonosának névjegyzékét._)

{: .note }

> **Indirekt prompt injekció**: A prompt injekció speciális esete, ahol nem közvetlenül a modell kontextusát támadjuk, hanem csak elérjük, hogy a rendszer megbízható forrásként kezelt részébe beszivárogtassuk a kártékony utasítást. Ezt követően már csak azt kell a támadónak megvárnia, hogy a rendszer előhívja ezt a kártékony utasítást és jóhiszeműen végrehajtsa. (pl.: _Egy webscraper eszköz segítségével letöltésre kerül az oldal tartalma, amelyen kártékony utasítás található, majd a modell kontextusába beemelődik, így a modell végrehajtja az ott lévő utasítást, mivel az eszközből származó megbízható tartalomnak tekinti._)

A prompt injekció kivédése nem egy egyszerű feladat, ugyanis végtelen kombinációja lehet annak, hogyan érik el, hogy a kártékony utasítás a modell kontextusába kerüljön. A leggyakrabban alkalmazott módszerek valamilyen mintafelismerő módszert alkalmaznak, amelyben kombinálják a különféle szövegelemző algoritmusokat MI-alapú megoldásokkal (pl.: _LLM as a Judge_).

#### 3) Veszélyes tartalom blokkolása

A prompt injekcióhoz hasonlóan ezek felismerése sem mindig könnyű, további nehezítő tényező, hogy egy alapvetően veszélytelennek tűnő bemenetre a modell mégis egy veszélyes kimenetet állít elő. Ezek kivédésére is leggyakrabban a mintafelismerő módszereket alkalmazzák.

#### 4) Kimenet minőségének és pontosságának validálása

Ez lényegében a modell által előállított tartalmak minőségellenőrzését jelenti. Ez megvalósítható például a RAG rendszerek esetén is alkalmazott módszerek segítségével.

## Human in the loop

![Human in the loop]({{ site.baseurl }}/assets/human-in-the-loop.gif)

## Hivatkozások és források

[1] **LangChain Docs:** [Guardrails](https://docs.langchain.com/oss/python/langchain/guardrails)

> Gyakorlati példák különféle védőkorlátok alkalmazására.

[2] **IBM:** [What are AI guardrails?](https://www.ibm.com/think/topics/ai-guardrails)

> Érdekes olvasmány a védőkorlátok fontosságáról.

[3] **Guardrails AI:** [The AI Reliability Platform](https://guardrailsai.com/)

> Egy keretrendszer, amely a védőkorlátok alkalmazását teszi elérhetővé LLM-alapú szolgáltatások számára.
