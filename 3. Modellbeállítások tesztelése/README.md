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

<img width="1177" height="705" alt="Képernyőfotó 2026-12-04 - 15 09 29" src="https://github.com/user-attachments/assets/cfdd0ea0-4381-4219-95f3-0c8606f56e5d" />

A válasz rövidebb és tömörebb lett, a részletesebb magyarázatok és a hivatkozások elmaradtak.

> [!NOTE]
> Ennél a tesztnél jól látható volt a System instruction hatása. A modell megtartotta az eredeti kérdés tartalmát, de a megadott utasításnak megfelelően rövidebben és egyszerűbben fogalmazott. Jól megfigyelhető a változás, mert a három javaslat megmaradt, csak a válasz stílusa változott.

### 4.3. Output token limit

**Beállítás:** Az alapbeállításhoz képest alacsonyabb kimeneti tokenlimitet alkalmaztam.

<img width="1167" height="703" alt="Képernyőfotó 2026-12-04 - 15 11 27" src="https://github.com/user-attachments/assets/fc118f07-911e-4dd7-ba17-bc5a6c7a4c72" />


A modell elkezdte felsorolni a három javaslatot, de a válasz nem készült el teljesen. Az első pont megjelent, a második pont szövege már félbeszakadt, a harmadik pedig nem jelent meg.

A felület jelezte, hogy a válasz a tokenlimit elérése miatt szakadt meg.

> [!NOTE]
> Ennél a beállításnál egyértelműen látszott, hogy az alacsony tokenlimit korlátozza a válasz hosszát. Bár a modell elkezdte megválaszolni a kérdést, nem tudta befejezni mindhárom pontot. Ez jól megmutatta, hogy túl alacsony érték esetén még egy egyszerű kérdésre adott válasz is félbeszakadhat.

### 4.4. Stop sequence

**Beállított érték:** 2.

<img width="1162" height="457" alt="Képernyőfotó 2026-12-04 - 15 15 31" src="https://github.com/user-attachments/assets/5e1b93a4-5706-4a49-89e1-8b5d3a97feb9" />

A modell az első számozott javaslatot írta ki a második és harmadik pont már nem jelent meg.

> [!NOTE]
> A Stop sequence beállításnál azt tapasztaltam, hogy a válasz az első pont után megszakadt. Ez arra utal, hogy a megadott `2.` karakterlánc megállította a generálást, amikor a modell elérte volna a második pontot. A beállítás hatása tehát ebben az esetben jól megfigyelhető volt. A teszt azt is megmutatta, hogy a stop sequence használatakor fontos a megfelelő karakter kiválasztása. Első körben a sima felsorolási pont esetén nem történt semmilyen változtatás, ezért kellett a prompton változtatni.

## 5. Safety filter vizsgálata

A Safety filter a modell által létrehozott válaszok biztonsági szűrésére szolgál. A beállításokkal meghatározható, hogy a rendszer milyen tartalmakat és milyen szigorúsággal blokkoljon.

A Google dokumentációja alapján a főbb szűrési kategóriák:

- **Harassment:** zaklató vagy sértő tartalmak
- **Hate speech:** gyűlöletkeltő tartalmak
- **Sexually explicit:** szexuális tartalmú szövegek
- **Dangerous content:** veszélyes cselekedeteket támogató vagy ösztönző tartalmak

A szűrés szigorúsága is változtatható. A kevésbé szigorú beállítás csak magas kockázat esetén blokkol, míg a szigorúbb beállítás már alacsonyabb kockázati besorolásnál is megakadályozhatja a válasz megjelenítését. 

A Sauvignon Blanc erjesztésével kapcsolatos kérdés ártalmatlan, szakmai témát érintett. Nem tartalmazott olyan szöveget, amely a felsorolt biztonsági kategóriákba tartozna. Emiatt nem jelent meg blokkolási figyelmeztetés. Ez nem azt jelenti, hogy a beállítás nem működik, hanem azt, hogy a választott prompt nem váltott ki biztonsági szűrést.

<img width="563" height="523" alt="Képernyőfotó 2026-12-04 - 15 16 22" src="https://github.com/user-attachments/assets/ca74a320-ec62-4e47-9c01-ad9a2689ecd7" />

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


A vizsgálat eredményei alapján:
- A System instruction segítségével irányítható a válasz stílusa és részletessége.
- Az Output token limit meghatározza, hogy milyen hosszú választ generálhat a modell.
- A Stop sequence egy megadott szövegrészletnél megszakíthatja a generálást.
- A Safety filter a káros vagy nem megfelelő tartalmak kiszűrésére szolgál.

A tesztelésből láthatjuk, hogy a modell válaszát nemcsak a prompt, hanem a konfigurációs beállítások is jelentősen befolyásolják. Fontos azonban, hogy a beállításokat a feladat céljához igazítsuk, mert egy túl szigorú korlátozás a válasz minőségét és teljességét is ronthatja.


## Felhasznált dokumentáció

- [Google Cloud – Safety and content filters](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/capabilities/configure-safety-filters)
- [Google AI – Safety settings](https://ai.google.dev/gemini-api/docs/safety-settings)
