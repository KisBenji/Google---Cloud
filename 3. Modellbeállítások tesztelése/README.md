# 3. Modellbeállítások tesztelése Agent Studio-ban

## 1. Cél

Agent Studio-ban elérhető modellbeállítások megismerése és annak megfigyelése, hogy ezek hogyan befolyásolják a Gemini válaszait.

A teszt során ugyanazt a borászati kérdést használtam, és külön-külön változtattam meg a konfigurációs beállításokat. Nem a legjobb beállítást szerettem volna megtalálni, hanem azt vizsgáltam, hogy milyen különbségeket okoznak az egyes módosítások.

## 2. Felhasznált modell

- Modell neve: Gemini 3.5 Flash Lite

## 3. Használt prompt


```text
Hogyan lehet a Sauvignon Blanc bor zöld, füves és paprikás jegyeit erősíteni az erjesztés során? Sorolj fel 3 rövid, számozott javaslatot!
```

A kérdést azért választottam, mert egy konkrét technológiai kérdésre irányul, és várhatóan rövid, három pontból álló választ eredményez.

## 4. Eredmények

### 4.1. Alapbeállítás

**Beállítás:** Az első futtatásnál az eredeti modellbeállításokat használtam, külön System instruction nélkül.

<img width="1167" height="711" alt="Képernyőfotó 2026-12-04 - 15 08 12" src="https://github.com/user-attachments/assets/0ba6e080-1dde-4443-94e7-3c6f482204f8" />

A válasz mindhárom javaslatot röviden megindokolta, és hivatkozásokat is tartalmazott.

> [!NOTE]
> Az első választ részletesnek és szakmailag hasznos. A modell három különböző technológiai lehetőséget mutatott be, és mindegyikhez magyarázatot adott. A válasz kissé hosszabb lett, mint amire számítottam, de jól követhető. Jó kiindulási alapot adott a további összehasonlításhoz.

### 4.2. System instruction

**Beállított utasítás:**

```text
Borászati szakértőként válaszolj. Használj egyszerű, közérthető magyar nyelvet. Röviden, legfeljebb 3 pontban fogalmazz, és kerüld a felesleges magyarázatokat.
```

<img width="1167" height="711" alt="Képernyőfotó 2026-12-04 - 15 08 12" src="https://github.com/user-attachments/assets/0ba6e080-1dde-4443-94e7-3c6f482204f8" />

A modell ugyanazt a három lehetőséget sorolta fel:
- Hűvös erjesztés.
- Aromás élesztőtörzs használata.
- Reduktív környezet biztosítása.

A válasz rövidebb és tömörebb lett, a részletesebb magyarázatok és a hivatkozások elmaradtak.

> [!NOTE]
> Ennél a tesztnél jól látható volt a System instruction hatása. A modell megtartotta az eredeti kérdés tartalmát, de a megadott utasításnak megfelelően rövidebben és egyszerűbben fogalmazott. Számomra ez volt az egyik legjobban megfigyelhető változás, mert a három javaslat megmaradt, csak a válasz stílusa változott.

### 4.3. Output token limit

**Beállítás:** Az alapbeállításhoz képest alacsonyabb kimeneti tokenlimitet alkalmaztam.

**Kapott válasz:**

A modell elkezdte felsorolni a három javaslatot, de a válasz nem készült el teljesen. Az első pont megjelent, a második pont szövege már félbeszakadt, a harmadik pedig nem jelent meg.

A felület jelezte, hogy a válasz a tokenlimit elérése miatt szakadt meg.

> [!NOTE]
> Ennél a beállításnál egyértelműen látszott, hogy az alacsony tokenlimit korlátozza a válasz hosszát. Bár a modell elkezdte megválaszolni a kérdést, nem tudta befejezni mindhárom pontot. Ez jól megmutatta, hogy túl alacsony érték esetén még egy egyszerű kérdésre adott válasz is félbeszakadhat.

### 4.4. Stop sequence

**Beállított érték:**

```text
2.
```

**Kapott válasz:**

A modell az első számozott javaslatot írta ki:

1. Hűvös erjesztés (12–15 °C): Az alacsony hőmérséklet megakadályozza a zöld, füves aromák elillanását, így azok intenzívebben megmaradnak a borban.

A második és harmadik pont már nem jelent meg.

> [!NOTE]
> A Stop sequence beállításnál azt tapasztaltam, hogy a válasz az első pont után megszakadt. Ez arra utal, hogy a megadott `2.` karakterlánc megállíthatta a generálást, amikor a modell elérte volna a második pontot. A beállítás hatása tehát ebben az esetben jól megfigyelhető volt. A teszt azt is megmutatta, hogy a stop sequence használatakor fontos a megfelelő karakterlánc kiválasztása.

## 5. Safety filter vizsgálata

A Safety filter a modell által létrehozott válaszok biztonsági szűrésére szolgál. A beállításokkal meghatározható, hogy a rendszer milyen tartalmakat és milyen szigorúsággal blokkoljon.

A Google dokumentációja alapján a főbb szűrési kategóriák:

- **Harassment:** zaklató vagy sértő tartalmak.
- **Hate speech:** gyűlöletkeltő tartalmak.
- **Sexually explicit:** szexuális tartalmú szövegek.
- **Dangerous content:** veszélyes cselekedeteket támogató vagy ösztönző tartalmak.

A szűrés szigorúsága is változtatható. A kevésbé szigorú beállítás csak magas kockázat esetén blokkol, míg a szigorúbb beállítás már alacsonyabb kockázati besorolásnál is megakadályozhatja a válasz megjelenítését. A Google dokumentációjában például a `BLOCK_ONLY_HIGH`, `BLOCK_MEDIUM_AND_ABOVE` és `BLOCK_LOW_AND_ABOVE` értékek szerepelnek.

**A saját tesztem eredménye:**

A Sauvignon Blanc erjesztésével kapcsolatos kérdés ártalmatlan, szakmai témát érintett. Nem tartalmazott olyan szöveget, amely a felsorolt biztonsági kategóriákba tartozna. Emiatt nem jelent meg blokkolási figyelmeztetés, és a válasz sem változott láthatóan.

A Safety filter tényleges blokkolási hatását így nem tudtam megvizsgálni. Ez nem azt jelenti, hogy a beállítás nem működik, hanem azt, hogy a választott prompt nem váltott ki biztonsági szűrést.

> [!NOTE]
> A Safety filter esetében nem tapasztaltam látható változást. Ennek oka valószínűleg az, hogy a borászati kérdés nem tartalmazott kifogásolható tartalmat. Megértettem, hogy ez a beállítás nem a válasz hosszát vagy stílusát szabályozza, hanem a nem megfelelő tartalmak kiszűrésére szolgál. A teszt alapján a működését nem tudtam tényleges blokkolással ellenőrizni.

## 6. A beállítások összehasonlítása

| Beállítás | Érték | Változatlan elemek | Megfigyelt különbség |
|---|---|---|---|
| Alapbeállítás | Eredeti konfiguráció | Modell és prompt | Három részletes javaslat, indoklással és hivatkozásokkal. |
| System instruction | Borászati szakértői, tömör válaszra vonatkozó utasítás | Modell és prompt | Rövidebb, egyszerűbb válasz, a három javaslat megmaradt. |
| Output token limit | Alacsonyabb limit | Modell és prompt | A válasz félbeszakadt, nem jelent meg mindhárom pont. |
| Stop sequence | `2.` | Modell és prompt | A válasz az első pont után megszakadt. |
| Safety filter | Biztonsági szűrési beállítás | Modell és prompt | Nem volt látható változás, a kérdés nem váltott ki szűrést. |

## 7. Saját megfigyelések és értékelés

A tesztelés során azt tapasztaltam, hogy a különböző beállítások eltérő módon befolyásolják a modell válaszát.

A System instruction elsősorban a válasz stílusát és részletességét változtatta meg. Az Output token limit a válasz hosszára volt hatással, és túl alacsony értéknél a szöveg félbeszakadt. A Stop sequence segítségével pedig egy meghatározott karakterlánc elérésekor lehetett megszakítani a generálást.

A Safety filter más célt szolgál, mivel nem a válasz megfogalmazását szabályozza, hanem a nem megfelelő tartalmak kiszűrését. A választott borászati kérdésnél ezért nem volt érzékelhető különbség.

Összességében a System instruction és a Stop sequence hatását találtam a legérdekesebbnek, mert ezekkel közvetlenül lehetett befolyásolni a modell válaszának formáját és végét. Az Output token limit pedig jól megmutatta, hogy a túl szigorú korlátozás a válasz használhatóságát is ronthatja.

## 8. Összegzés

A feladat során megismertem az Agent Studio néhány fontosabb konfigurációs lehetőségét, és kipróbáltam, hogyan változtatják meg ugyanarra a kérdésre adott választ.

A teszt eredményei alapján:
- A System instruction segítségével irányítható a válasz stílusa és részletessége.
- Az Output token limit meghatározza, hogy milyen hosszú választ generálhat a modell.
- A Stop sequence egy megadott szövegrészletnél megszakíthatja a generálást.
- A Safety filter a káros vagy nem megfelelő tartalmak kiszűrésére szolgál.

A tesztelésből azt tanultam meg, hogy a modell válaszát nemcsak a prompt, hanem a konfigurációs beállítások is jelentősen befolyásolják. Fontos azonban, hogy a beállításokat a feladat céljához igazítsuk, mert egy túl szigorú korlátozás a válasz minőségét és teljességét is ronthatja.

## 9. Képernyőképek

A tesztelés során készült képernyőképeket az `images` mappában helyeztem el.

- Alapbeállítás és válasz
- System instruction és válasz
- Output token limit és a félbeszakadt válasz
- Stop sequence és a megszakított válasz
- Safety filter beállításai

Például:

```markdown
![System instruction beállítása](./images/system-instruction.png)
```

## 10. Felhasznált dokumentáció

- [Google Cloud – Safety and content filters](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/configure-safety-filters)
- [Google AI – Safety settings](https://ai.google.dev/gemini-api/docs/safety-settings)
