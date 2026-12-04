# 1. feladat – Promptok gyakorlása Agent Studio-ban

## 1. Cél

A feladat során három különböző prompttal teszteltem ugyanazt a Gemini-modellt a Google Cloud Platform Agent Studio környezetében

A tesztelés alapján megfigyeltem, hogy a prompt megfogalmazása és a megadott háttérinformációk hatással vannak a válasz részletességére és formájára.

A tesztelés során három különböző promptot készítettem ugyanarra a témára. Azt szeretném megvizsgálni, hogy a kérdés megfogalmazása és a hozzáadott információk hogyan befolyásolják a modell válaszát.

Téma: a szőlő minősége és a bor ízét befolyásoló tényezők.

## 2. Használt modell és beállítások

- Platform: Google Cloud Platform – Agent Studio
- Modell neve: Gemini 4 Carbon

Mindhárom promptot ugyanazzal a modellel és lehetőség szerint azonos beállításokkal futtattam le, külön beszélgetésekben.

## 3. Első teszt – Alap prompt

### 3.1. Használt prompt
```text
Magyarázd el, hogy milyen tényezők befolyásolják a szőlő minőségét és a belőle készített bor ízét!
```
### 3.2. A modell válasza

A szőlő minőségét és a bor végső karakterét a természeti adottságok (az úgynevezett *terroir*), a szőlőfajta, a szőlőművelés, valamint a borászati eljárások összetett kölcsönhatása határozza meg.

### 1. A szőlőfajta (Genetika)
* **Alapvető karakter:** Minden fajtának (pl. Furmint, Kékfrankos, Chardonnay) megvan a maga genetikailag kódolt aromavilága, héjvastagsága, sav- és cukorgyűjtő képessége.
* **Tannin és szín:** A kékszőlők héjának vastagsága alapvetően befolyásolja, mennyi színanyag és csersav (tannin) kerülhet a borba, ami a fanyarságért és a testességért felelős.

### 2. Terroir (Termőhelyi adottságok)
* **Éghajlat és időjárás (évjárat):** A napfény és a meleg segíti az érést és a cukorképződést (ebből lesz az alkohol, valamint a gyümölcsösebb, lekvárosabb ízek), míg a hűvösebb klíma vagy az éjszakai lehűlés megőrzi az élénk, frissítő savakat.
* **Talaj:** A talaj vízmegtartó és hővisszaverő képessége, valamint szerkezete (pl. vulkanikus kőzet, mészkő, lösz, agyag) befolyásolja a tőke tápanyag- és vízellátását, ami a bor szerkezetében és ásványos érzetében köszön vissza.
* **Domborzat és fekvés:** A lejtők szöge, tájolása (pl. déli fekvésű dűlők) és a tengerszint feletti magasság meghatározza a besugárzott napfény mennyiségét és a légmozgást, amely véd a gombás betegségektől.

### 3. Szőlőművelés (Vitikultúra)
* **Tőketerhelés (hozamkorlátozás):** Ha egy tőkén kevesebb fürtöt hagynak meg (zöldszüret), a növény minden energiáját és tápanyagát ezekbe koncentrálja, így gazdagabb, sűrűbb szőlőlé születik.
* **Lombkorona-kezelés és tőkeéletkor:** A levelek ritkításával szabályozható a fürtöket érő napfény, az idősebb tőkék pedig mélyebbre hatoló gyökérzetük miatt kiegyensúlyozottabb, koncentráltabb termést adnak.
* **A szüret időpontja:** A korai szüret magasabb savtartalmat és zöldebb, citrusosabb jegyeket eredményez, míg a késői szüret (vagy az aszúsodás/töppedés) magas cukortartalmat, érett vagy mézes aromákat ad.

### 4. Borászati technológia (Vinifikáció)
* **Héjon áztatás és préselés:** Fehérboroknál általában gyorsan préselnek a frissesség érdekében, míg vörösboroknál (és narancsboroknál) a mustot a héjon erjesztik, hogy kioldják a színt, a tanninokat és az intenzív aromákat.
* **Erjesztés (élesztők és hőmérséklet):** A vadélesztős (spontán) erjesztés összetettebb, egyedibb ízeket adhat, míg a fajélesztők kiszámíthatóbb aromákat hoznak; az alacsonyabb erjesztési hőmérséklet pedig jobban megőrzi az illékony, gyümölcsös-virágos illatokat.
* **Almasavbontás:** Ez a másodlagos mikrobiológiai folyamat a karcosabb, zöldalmás almasavat lágyabb, krémesebb tejsavvá alakítja (gyakori a vörösboroknál és a testesebb fehérboroknál).

### 5. Érlelés és tárolás
* **Tartály vagy fahordó:** A rozsdamentes acéltartály megőrzi a szőlő elsődleges, friss gyümölcsösségét, míg a tölgyfahordós érlelés (különösen az új, pörkölt hordók) vaníliás, fűszeres, füstös, kókuszos jegyekkel gazdagítja a bort, és a mikrooxidáció révén lágyítja a tanninokat.
* **Finomseprőn tartás (*sur lie*):** Az elhalt élesztősejteken való érlelés és felkeverés (*battonage*) vajas, kenyérhéjas, krémesebb textúrát kölcsönöz a bornak.
* **Palackos érlelés:** A palackban töltött évek során a friss gyümölcsös ízek fokozatosan úgynevezett tercier (harmadlagos) aromákká alakulnak át, mint az aszalt gyümölcsök, dohány, bőr, avar vagy gomba.

> [!NOTE]
> ### 3.3. Saját megfigyelések
>Borászként úgy látom, hogy a válasz alapos és sok hasznos információt tartalmaz. Különösen tetszett, hogy nemcsak az időjárást, a talajt és a szőlőfajtát említette, hanem a szőlőművelést és a borászati eljárásokat is. Ezek valóban fontosak a bor végső minősége szempontjából. A válasz szakmai szempontból részletes, viszont egy kezdő számára néhány kifejezés, például a tannin, a vinifikáció vagy a mikrooxidáció magyarázatra szorulhat. Összességében jó kiindulópontot ad a téma megértéséhez, de a terjedelme miatt nem minden része könnyen befogadható első olvasásra.

## 4. Második teszt – Több háttérinformáció

### 4.1. Használt prompt
```text
Egy kezdő borásznak szeretném megértetni, hogy mitől lesz jó minőségű a szőlő, és ez hogyan hat a bor ízére.

Magyarázd el három fontos szempont alapján:
- Milyen hatása van az időjárásnak?
- Miért fontos a talaj minősége?
- Hogyan befolyásolja a szőlőfajta a bor ízét?

A magyarázat legyen egyszerű és könnyen érthető. Minden ponthoz írj egy rövid példát is.
```

### 4.2. A modell válasza

A borkészítés egyik legfontosabb alapszabálya, hogy **jó bort csak jó minőségű szőlőből lehet készíteni**. A szőlő minőségét a termőhely adottságai és maga a növény határozzák meg. Íme a három legfontosabb tényező közérthetően elmagyarázva:

---

### 1. Milyen hatása van az időjárásnak?
A szőlőnek napfényre, melegre és megfelelő mennyiségű vízre van szüksége az éréshez. A napfény és a meleg segít abban, hogy a szőlőszemekben cukor termelődjön (ebből lesz később az alkohol), miközben a savak (amik a bor frissességét adják) fokozatosan csökkennek. A jó minőséghez az egyensúly a legfontosabb: ha túl sok az eső, a szőlő „felvizeződik” és ízetlen lesz; ha túl nagy a forróság, a szőlő „megfő”, túl édes lesz, a bor pedig nehézkes és lomha válik.

* **Példa:** Egy hűvösebb, kevésbé napos évben (vagy hűvösebb borvidéken, mint például Etyek) a szőlőben több sav marad, így a bor üde, ropogós, zöldalmás-citrusos ízű lesz. Ezzel szemben egy forró, napsütéses villányi nyár után a szőlő nagyon érett lesz, a bor pedig testesebb, magasabb alkoholtartalmú, lekvárosabb gyümölcsízekkel.

---

### 2. Miért fontos a talaj minősége?
Érdekes módon a szőlő nem a túlságosan „kövér”, tápanyagdús kerti földet szereti. Akkor adja a legjobb minőséget, ha egy kicsit „küzdenie” kell az életért: a gyökereinek mélyre kell hatolniuk a vízért és az ásványi anyagokért. A jó talaj elvezeti a felesleges esővizet (hogy ne rohadjon el a gyökér), megtartja a nap melegét, és ásványi anyagokkal látja el a tőkét. Ez koncentráltabb, gazdagabb ízű szőlőszemeket eredményez.

* **Példa:** A Badacsony vagy Tokaj vulkanikus, köves (bazaltos, riolittufás) talaja nappal magába szívja a nap melegét, éjszaka pedig visszasugározza a szőlőre, segítve az érést. Emellett az ilyen köves talajról származó boroknak gyakran van egy jellegzetes, „sós”, ásványos, tüzes utóízük, amit egy homokos talajú borban nem érzel.

---

### 3. Hogyan befolyásolja a szőlőfajta a bor ízét?
Minden szőlőfajtának megvan a saját genetikai „személyisége”: más a héjának a vastagsága, a cukorgyűjtő képessége, a savtartalma és az illatanyagai (aromái). A vékonyabb héjú szőlőkből általában világosabb, könnyedebb borok születnek, míg a vastag héjú kékszőlők sok színanyagot és csersavat (tannint – ez adja azt a szájösszehúzó érzést) tartalmaznak, így testesebb, fanyarabb vörösbort adnak.

* **Példa:** Az **Irsai Olivér** fajta természeténél fogva tele van illatos aromákkal, ezért a belőle készült bor szinte parfümös, bodzás, muskotályos ízű és könnyed. Ezzel szemben a **Cabernet Sauvignon** apró, vastag héjú bogyókkal rendelkezik, így a bora mélyvörös színű, erős csersavú, az ízében pedig a fekete ribizli és a fűszeresség dominál.

---

**Összefoglalva kezdőként:** A **szőlőfajta** adja meg az alapízeket, a **talaj** adja a bor tartását és egyediségét, az **időjárás** pedig eldönti, hogy az adott évben mennyire lesz érett, gyümölcsös vagy éppen savas a végeredmény.

> [!NOTE]
> ### 4.3. Saját megfigyelések
>A második válasz a kezdő borász számára sokkal könnyebben érthető volt. A megadott három szempontot külön-külön mutatta be, és mindegyikhez konkrét példát is adott. Különösen hasznosnak találtam az Etyekre, Villányra, Badacsonyra és Tokajra vonatkozó példákat, mert ezek segítenek elképzelni, hogyan jelennek meg a termőhelyi különbségek a borban. A válasz jól követte a promptban megadott kéréseket. Néhány megfogalmazás kissé leegyszerűsítő, például a talaj és az ásványos íz kapcsolatának bemutatása, de kezdőként így is könnyű követni a magyarázatot.


## 5. Harmadik teszt – Meghatározott válaszformátum

### 5.1. Használt prompt
```text
Mutasd be három tényező alapján, hogy mitől függ a szőlő minősége és a bor íze.

Az eredményt egy táblázatban szeretném látni, az alábbi oszlopokkal:

| Tényező | Hogyan befolyásolja a szőlőt? | Milyen hatással van a borra? |

A három tényező legyen:
1. Időjárás
2. Talaj
3. Szőlőfajta

A táblázat alatt röviden foglald össze, hogy ezek közül melyiknek lehet a legnagyobb hatása a bor végső ízére.
```

### 5.2. A modell válasza

Íme a szőlő minőségét és a bor ízét meghatározó három legfontosabb tényező összefoglalása:

| Tényező | Hogyan befolyásolja a szőlőt? | Milyen hatással van a borra? |
| :--- | :--- | :--- |
| **1. Időjárás** | A napsütéses órák száma, a hőmérséklet és a csapadék mennyisége irányítja a szőlő érési ütemét, valamint a bogyók cukor- és savtartalmának egyensúlyát. A túl sok eső felhígíthatja a szemeket, míg a meleg, napos idő segíti a cukrok és az ízanyagok koncentrálódását. | Meghatározza a bor testességét, alkoholtartalmát és savgerincét, valamint létrehozza az úgynevezett évjárat-különbségeket. A melegebb évek/régiók lágyabb, lekvárosabb, magasabb alkoholtartalmú borokat adnak, míg a hűvösebbek élénkebb, frissebb, ropogósabb savú tételeket eredményeznek. |
| **2. Talaj** | Szabályozza a tőkék víz- és tápanyagellátását, valamint a talajfelszín hőmegtartó és fényvisszaverő képességét. A szegényesebb, jó vízelvezetésű (pl. köves, meszes vagy vulkáni) talaj mélyre nyúló gyökérzetre kényszeríti a növényt, ami kisebb bogyókat, de koncentráltabb beltartalmat hoz létre. | Finomhangolja a bor szerkezetét, egyensúlyát és karakterét, gyakran egyedi ásványos (minerális), sós vagy tüzes jegyeket kölcsönözve neki. Míg például az agyagos talaj kerekebb, teltebb borokat adhat, addig a vulkáni vagy meszes talajok feszesebb, elegánsabb savszerkezetet eredményeznek. |
| **3. Szőlőfajta** | Genetikailag meghatározza a bogyó méretét, a héj vastagságát, a színanyagok és a csersav (tannin) mennyiségét, valamint az elsődleges aromavegyületeket. Emellett ettől függ az is, hogy a növény korán vagy későn érik, és mennyire ellenálló a betegségekkel szemben. | Ez adja a bor alapvető fajtajellegét: a színét, a tanninstruktúráját és a legkönnyebben felismerhető illat- és ízjegyeit. Ettől lesz például egy Irsai Olivér intenzíven muskotályos és könnyed, egy Cabernet Sauvignon pedig mély színű, fekete bogyós gyümölcsökre emlékeztető és csersavas. |

### Melyiknek van a legnagyobb hatása a bor végső ízére?

A bor alapvető karakterét és elsődleges ízvilágát leginkább a **szőlőfajta** határozza meg, hiszen ez adja meg az aromák, a savak és a csersavak genetikai keretrendszerét (egy Pinot Noir soha nem lesz olyan nehéz és tanninos, mint egy Shiraz, bármilyen talajon is terem). Ugyanakkor az adott fajtán belüli minőségi különbségekért és az egyediségért egy-egy konkrét évben az **időjárás** felel a leginkább: egy szélsőségesen csapadékos, fagyos vagy aszályos évjárat még a legjobb szőlőfajtát és a legkiválóbb talajt is képes felülírni, drasztikusan megváltoztatva a bor végső ízét és minőségét.

> [!NOTE]
> ### 5.3. Saját megfigyelések
>A harmadik válasz pontosan követte a kért formátumot. A táblázatban mindhárom megadott tényező szerepelt, és külön oszlopban mutatta be, hogyan hatnak a szőlőre, illetve a kész borra. A táblázat jól áttekinthetővé teszi az információkat, ezért könnyebb összehasonlítani a három tényezőt. A végén a modell külön összefoglalta, hogy a szőlőfajta adja a bor alapvető karakterét, de az időjárás is jelentősen befolyásolja az adott évjárat eredményét. Borászati szempontból ezt árnyalnám: egyik tényező hatása sem választható el teljesen a másiktól, és a borászati technológia is alakítja a végeredményt. A kért táblázatos formátumot azonban jól teljesítette.

## 6. A három eredmény összehasonlítása

| Szempont | 1. prompt | 2. prompt | 3. prompt |
|---|---|---|---|
| Pontosság | Sok fontos tényezőt felsorol, szakmailag részletes, de néhány állítása leegyszerűsítő. | A három megadott témát jól bemutatja, bár néhány példa általánosít. | Jól összefoglalja a három tényezőt, de a talaj és az ásványos íz kapcsolatát érdemes óvatosan kezelni. |
| Részletesség | Nagyon részletes, a szőlőművelést és a borkészítést is bemutatja. | Közepesen részletes, minden ponthoz példát ad. | Tömör, a táblázatban a legfontosabb információkat foglalja össze. |
| Áttekinthetőség | Sok információt tartalmaz, de hosszú és kezdőként nehezebben olvasható. | Jól tagolt, egyszerű és könnyen követhető. | A táblázatos forma miatt gyorsan áttekinthető és összehasonlítható. |

> [!NOTE]
>### Saját értékelés
>Számomra a második prompt adta a leghasznosabb választ, mert kezdő borászként könnyen érthető magyarázatot kaptam, konkrét példákkal kiegészítve. Az első prompt válasza szakmailag a legrészletesebb volt. A harmadik prompt pedig akkor bizonyult a legjobbnak, amikor röviden, rendszerezve szerettem volna összehasonlítani a tényezőket.
>A három teszt alapján azt tapasztaltam, hogy a prompt pontosítása jelentősen befolyásolja a válasz jellegét. Ha megadom a célközönséget és a kívánt részletességet, érthetőbb magyarázatot kapok. Ha pedig a válasz formátumát is meghatározom, a modell sokkal könnyebben használható, rendezett eredményt ad.

## 7. Költségellenőrzés

A modell tesztelése után ellenőriztem a Google Cloud Console Billing menüpontjában a költségeket.

`Billing → Reports → Live costs by SKU.`

<img width="1138" height="710" alt="Képernyőfotó 2026-12-04 - 13 50 22" src="https://github.com/user-attachments/assets/c412eb6e-e538-4951-ab2e-1f375f20c4e1" />

<img width="1118" height="147" alt="Képernyőfotó 2026-12-04 - 13 58 02" src="https://github.com/user-attachments/assets/151c0312-b5d6-4356-8987-97021cc350b6" />
