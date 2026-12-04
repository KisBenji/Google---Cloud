# 1. feladat – Promptok gyakorlása Agent Studio-ban

## 1. A feladat célja

A feladat célja egy Gemini-modell kipróbálása a Google Cloud Platform Agent Studio környezetében.

A tesztelés során három különböző promptot készítettem ugyanarra a témára. Azt szeretném megvizsgálni, hogy a kérdés megfogalmazása és a hozzáadott információk hogyan befolyásolják a modell válaszát.

A választott téma a szőlő minősége és a bor ízét befolyásoló tényezők.

## 2. Használt modell és beállítások

- Platform: Google Cloud Platform – Agent Studio
- Modell neve: [Ide kerül a kiválasztott Gemini-modell]
- Modell verziója: [Ide kerül a verzió, ha látható]
- Temperature: [Beállított érték]
- Egyéb beállítások: [Ha volt ilyen]

Mindhárom promptot ugyanazzal a modellel és lehetőség szerint azonos beállításokkal futtattam le, külön beszélgetésekben.

## 3. Első teszt – Alap prompt

### 3.1. Használt prompt

Magyarázd el, hogy milyen tényezők befolyásolják a szőlő minőségét és a belőle készített bor ízét!

### 3.2. A modell válasza

[Ide kerül a Gemini teljes válasza.]

### 3.3. Saját megfigyelések

[Ide írom le, hogy mennyire volt érthető és pontos a válasz.]

## 4. Második teszt – Több háttérinformáció

### 4.1. Használt prompt

Egy kezdő borásznak szeretném megérteni, hogy mitől lesz jó minőségű a szőlő, és ez hogyan hat a bor ízére.

Magyarázd el három fontos szempont alapján:
- Milyen hatása van az időjárásnak?
- Miért fontos a talaj minősége?
- Hogyan befolyásolja a szőlőfajta a bor ízét?

A magyarázat legyen egyszerű és könnyen érthető. Minden ponthoz írj egy rövid példát is.

### 4.2. A modell válasza

[Ide kerül a Gemini teljes válasza.]

### 4.3. Saját megfigyelések

[Ide írom le, hogy a plusz háttérinformáció mennyiben változtatta meg a választ.]

## 5. Harmadik teszt – Meghatározott válaszformátum

### 5.1. Használt prompt

Mutasd be három tényező alapján, hogy mitől függ a szőlő minősége és a bor íze.

Az eredményt egy táblázatban szeretném látni, az alábbi oszlopokkal:

| Tényező | Hogyan befolyásolja a szőlőt? | Milyen hatással van a borra? |

A három tényező legyen:
1. Időjárás
2. Talaj
3. Szőlőfajta

A táblázat alatt röviden foglald össze, hogy ezek közül melyiknek lehet a legnagyobb hatása a bor végső ízére.

### 5.2. A modell válasza

[Ide kerül a Gemini teljes válasza.]

### 5.3. Saját megfigyelések

[Ide írom le, hogy mennyire tartotta be a modell a kért táblázatos formátumot.]

## 6. A három eredmény összehasonlítása

| Szempont | 1. prompt | 2. prompt | 3. prompt |
|---|---|---|---|
| Pontosság | [Értékelés] | [Értékelés] | [Értékelés] |
| Részletesség | [Értékelés] | [Értékelés] | [Értékelés] |
| Áttekinthetőség | [Értékelés] | [Értékelés] | [Értékelés] |

### Saját értékelés

[Ide kerül, hogy melyik prompt eredménye volt a leghasznosabb, és miért.]

## 7. Költségellenőrzés

A modell tesztelése után ellenőriztem a Google Cloud Console Billing menüpontjában a költségeket.

Ellenőrzés helye: Billing → Reports → Live costs by SKU.

Megfigyelések: [Ide kerülnek a ténylegesen látott költségek.]

## 8. Képernyőképek

### 8.1. Első prompt

![Első prompt](./images/1-alap-prompt.png)

### 8.2. Második prompt

![Második prompt](./images/2-kiegeszitett-prompt.png)

### 8.3. Harmadik prompt

![Harmadik prompt](./images/3-tablazatos-prompt.png)

## 9. Összegzés

A feladat során három különböző prompttal teszteltem ugyanazt a Gemini-modellt.

A tesztelés alapján megfigyeltem, hogy a prompt megfogalmazása és a megadott háttérinformációk hatással vannak a válasz részletességére és formájára.

A számomra leghasznosabb prompt a [választott prompt száma] volt, mert [saját indoklás].
