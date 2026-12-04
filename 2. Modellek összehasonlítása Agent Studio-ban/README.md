# 2. Modellek összehasonlítása Agent Studio-ban

## 1. Cél

A feladat célja két különböző Gemini modell összehasonlítása ugyanazon borászati probléma alapján.

Arra keresem a választ, hogy a modellek mennyire képesek felismerni egy borhiba lehetséges okait, megfelelő megoldást javasolni, valamint bemutatni a megelőzés lehetőségeit.

## 2. Felhasznált modellek

1. modell: Gemini 4 neon 

2. modell: Gemini 3.8 Flash

## 3. Használt prompt

```text
Egy borászati problémával kapcsolatban szeretném a szakmai segítségedet kérni.

Az általam készített borban kellemetlen, egérürülékre emlékeztető íz jelent meg, amit egéríznek neveznek. Szeretném megérteni, hogy mi okozza ezt a borhibát, hogyan lehet kezelni, és hogyan előzhető meg a jövőben.

Különösen emeld ki az alábbiakat:

1. Milyen mikrobiológiai és technológiai folyamatok okozhatják az egéríz kialakulását?
2. Milyen körülmények kedveznek a megjelenésének, és hogyan lehet felismerni a borban?
3. Milyen lépéseket javasolnál egy borásznak a hiba kivizsgálására és kezelésére?

A választ magyarul, szakmailag megalapozott, érthető formában kérem. A javaslatokat indokold, és ha szükséges jelezd, hogy a megoldáshoz további vizsgálatokra van-e szükség.
```

<img width="1179" height="714" alt="Képernyőfotó 2026-12-04 - 14 34 14" src="https://github.com/user-attachments/assets/394d1d49-02a1-45a4-b90b-3539bedfbcf4" />


## 4. Gemini 4 Neon válasza:

Az **egéríz** (nemzetközi szakirodalomban *mousiness*, franciául *goût de souris*) az egyik legalattomosabb és legnehezebben kezelhető mikrobiológiai eredetű borbetegség. Bár fogyasztása élelmiszer-biztonsági kockázatot jellemzően nem jelent, a bor élvezeti értékét drasztikusan lerontja. 

Az alábbiakban részletesen bemutatom a jelenség hátterét, felismerésének módját, valamint a kivizsgálás, a kezelés és a megelőzés szakmailag megalapozott lépéseit.

---

### 1. Az egéríz kialakulásának mikrobiológiai és technológiai okai

#### A felelős vegyületek és mikroorganizmusok
Az egéríz hátterében három nitrogéntartalmú heterociklusos vegyület áll:
* **2-acetil-tetrahidropiridin (ATHP)** – ez a legmeghatározóbb komponens,
* **2-acetil-1-pirrolin (APY)**,
* **2-etil-tetrahidropiridin (ETHP)**.

Ezeket a vegyületeket két fő mikroorganizmus-csoport képes előállítani, egymástól függetlenül is:
1. **Tejsavbaktériumok (LAB):** Elsősorban heterofermentatív *Lactobacillus* fajok (pl. *Lentilactobacillus hilgardii*, *Lactobacillus brevis*, *L. fermentum*), de bizonyos körülmények között az almasavbontásért felelős *Oenococcus oeni* egyes törzsei is képesek mindhárom vegyület szintézisére.
2. **Vadélesztők (*Brettanomyces/Dekkera bruxellensis*):** Elsősorban az ATHP és az ETHP képzésében játszanak kulcsszerepet.

#### Biokémiai és technológiai folyamatok
A vegyületek létrejöttéhez specifikus előanyagok (prekurzorok) és környezeti tényezők együttállása szükséges:
* **Aminosavak és seprőn tartás:** Az ATHP és az APY gyűrűszerkezetéhez **L-lizin** és **L-ornitin** aminosavakra van szükség. A durva seprőn való indokolatlanul hosszú tartás során az elhalt élesztősejtek autolízisével ezek az aminosavak nagy mennyiségben szabadulnak fel, tápanyagot adva a káros mikrobáknak.
* **Etanol és acetaldehid:** A vegyületek oldalláncainak kialakulásához etanolra és annak oxidációs termékére, acetaldehidre van szükség – ezért a hiba jellemzően az alkoholos erjedés befejezése *után* jelentkezik.
* **Oxigén és redoxpotenciál:** Az oxigén közvetlen szerepet játszik a folyamatban; kutatások igazolták, hogy *Brettanomyces* jelenlétében a levegővel való érintkezés (aerob környezet) közvetlenül beindíthatja az ATHP bioszintézisét. Emellett bizonyos fémionok (pl. vas) jelenléte is katalizálhatja a reakciót.
* **Technológiai hibák:** A spontán, kontrollálatlan alkoholos vagy almasavbontó erjedés, az elakadt erjedés (maradékcukor jelenléte), a túlzott levegőztetés (darabban hagyott hordók, szakszerűtlen fejtés) és a nem megfelelő pincehigiénia (különösen a régi, nehezen fertőtleníthető fahordók) mind közvetlen kiváltó okok lehetnek.

---

### 2. Hajlamosító körülmények és a hiba felismerése

#### Mikor alakul ki a legnagyobb valószínűséggel?
Az egéríz megjelenésének a következő borparaméterek és pincekörülmények kedveznek leginkább:
* **Magas pH (3,5 felett) / alacsony savtartalom:** Magas pH-n a tejsavbaktériumok és a *Brettanomyces* sokkal gyorsabban szaporodnak, miközben a kén-dioxid mikrobaellenes (molekuláris) hányada drasztikusan lecsökken.
* **Alacsony vagy nulla szabad kén-dioxid ($\text{SO}_2$) szint:** Ez a legfőbb kockázati tényező; különösen gyakori kénmentes vagy minimális beavatkozással készülő (natúr) boroknál, illetve akkor, ha az almasavbontás után elmarad az azonnali kénezés.
* **Magas tárolási hőmérséklet (18 °C felett):** Felgyorsítja a káros mikrobák anyagcseréjét.
* **Oxidatív bánásmód és hosszabb hordós vagy seprős érlelés:** Különösen a vörösborok, illetve a magas pH-jú, szűretlen fehér- és narancsborok veszélyeztetettek.

#### Hogyan ismerhető fel a borban?
Az egéríz érzékszervi viselkedése egészen egyedülálló a borhibák között:
* **Illatban általában NEM érezhető:** A bor savas közegében (pH 3,0–3,8) a felelős N-heterociklusos vegyületek protonált állapotban vannak, így nem illékonyak. Emiatt a pohárba szagolva a bor gyakran teljesen tisztának tűnik.
* **Késleltetett, retronzális utóíz:** Amikor a bor a szájba kerül és keveredik a semleges kémhatású nyállal (pH ~6–7,5), a bor pH-ja megemelkedik, a vegyületek deprotonálódnak és hirtelen illékonnyá válnak. A hiba jellegzetesen **a lenyelés vagy kiköpés után 5–30 másodperccel** jelenik meg a garatban és az orrüreg felé felszállva (retronazálisan).
* **Aromajegyek:** Enyhébb esetben állott pattogatott kukoricára, sós kekszre, jázminrizsre vagy pörkölt gabonára emlékeztet; erősebb megjelenésnél egyértelműen egérketrec, rágcsálóvizelet, ázott bunda jellegű, hosszan megmaradó, kellemetlen utóízt ad.
* **Egyszerű pincei gyorsteszt (bőrteszt):** Cseppentsen néhány csepp bort a tenyerébe vagy a kézfejére, dörzsölje el, majd várjon pár másodpercet és szagolja meg. A bőr magasabb pH-ja felszabadítja az illékony vegyületeket, így a hiba szaglással is azonnal igazolható.
* **Fontos kóstolási sajátosság:** A népesség jelentős része (a szakirodalomban gyakran 30% körüli arányt említenek, ami összefügghet a nyál egyéni pH-jával és a genetikai érzékenységgel) egyáltalán nem, vagy csak alig érzi az egérízt. Emiatt **mindenképpen több kóstoló bevonása szükséges** a diagnózishoz. Emellett a bor levegőzésével (palacknyitás után 30–60 perccel) a hiba intenzitása gyakran felerősödik.

---

### 3. Szakmai lépések a hiba kivizsgálására és kezelésére

#### A) A hiba kivizsgálása (szükséges vizsgálatok)
Mielőtt bármilyen pincei beavatkozást végezne, feltétlenül érdemes laboratóriumi vizsgálatokat kérni, mivel a kezelési stratégia függ attól, hogy jelenleg is zajlik-e aktív mikrobás fertőzés, és pontosan melyik kórokozó van jelen:
1. **Alapvető boranalitika:** pH, titrálható sav, szabad és összes $\text{SO}_2$ (ebből a **molekuláris $\text{SO}_2$** kiszámítása!), illósav (az emelkedett illósav gyakran együtt jár az egérízzel), maradékcukor, almasav- és tejsavtartalom.
2. **Mikrobiológiai vizsgálat:** Mikroszkópos vizsgálat, tenyésztés vagy PCR-vizsgálat a tejsavbaktériumok (*Lactobacillus*, *Pediococcus*, *Oenococcus*) és a *Brettanomyces* jelenlétének és csíraszámának pontos meghatározására.
   * *Megjegyzés:* Az egérízt okozó vegyületek (ATHP, ETHP, APY) közvetlen kémiai mérése rutin borászati laboratóriumokban jellemzően nem elérhető, így a diagnózis az érzékszervi bírálatra, a bőrtesztre és a mikrobiológiai/analitikai háttérre épül.

#### B) Kezelési lehetőségek (reális borászati megközelítés)
Fontos őszintén rögzíteni a jelenlegi borászati tudomány álláspontját: **a már kialakult egéríz teljes, garantált eltávolítására nincs univerzális, mellékhatásmentes csodaszer vagy derítőanyag**. A kezelés célja ezért kétlépcsős: először a folyamat azonnali megállítása, másodszor a meglévő ízhiba mérséklése.

**1. lépés: Azonnali mikrobiológiai stabilizálás (a további romlás megakadályozása)**
* **Célzott kénezés:** A pH ismeretében olyan szintre kell emelni a szabad $\text{SO}_2$-t, hogy a molekuláris $\text{SO}_2$ elérje a 0,6–0,8 mg/l értéket (ez a tejsavbaktériumok és a *Brettanomyces* gátlásának hatékony szintje). *Indoklás:* A kén nemcsak gátolja a mikrobákat, hanem megköti az acetaldehidet és kedvező irányba tolja el a bor redoxpotenciálját is, ami önmagában is mérsékelheti az ízhiba észlelhetőségét.
* **Steril szűrés (0,45 µm membrán):** A leghatékonyabb fizikai módszer a tejsavbaktériumok és a *Brettanomyces* sejtek maradéktalan eltávolítására. *Indoklás:* A vegyületeket nem szűri ki, de megakadályozza, hogy a hiba tovább erősödjön (pl. palackban).
* **Célzott antimikrobiális kezelés (a laboreredmény alapján):**
  * **Kitozán (chitosan):** Hatékonyan pusztítja mind a *Brettanomyces* élesztőket, mind a tejsavbaktériumokat, allergénmentes és kevéssé terheli a bor aromáját.
  * **Lizozim:** Kizárólag a Gram-pozitív tejsavbaktériumok ellen hatékony (élesztőkre/Brettre nem hat). Fehérboroknál fehérjestabilitási, vörösboroknál színkiválási szempontból óvatosságot igényel.
* **Hűtés és szigorú oxigénkizárás:** A bort azonnal fejtse le a seprőről, tárolja hűvösen (12–15 °C alatt), színültig töltött, légmentesen zárt tartályban (inert gáz alkalmazásával).

**2. lépés: A már meglévő egéríz csökkentése (kötelező próbakezelésekkel!)**
Minden alábbi beavatkozás előtt **kis tételes laboratóriumi próbaderítést / próbaházasítást** kell végezni, amelyet több, egérízre érzékeny kóstolónak kell elbírálnia!
* **Savemelés (pH-csökkentés):** Ha a borkönyvi/jogszabályi keretek engedik, borkősavas savpótlással érdemes 3,4–3,5 alá csökkenteni a pH-t. *Indoklás:* Alacsonyabb pH-n a kén hatékonyabb, a mikrobák gátoltabbak, és a kóstoláskor is később, enyhébben deprotonálódnak a vegyületek.
* **Pihentetés reduktív környezetben:** Érdekes és dokumentált jelenség, hogy az egéríz intenzitása stabilizálás (megfelelő kénezés, szűrés, oxigénmentes lezárás) után idővel – a redox-állapot eltolódása miatt – spontán csökkenhet, enyhe esetben akár el is tűnhet. Érdemes a stabilizált tételt néhány hétig/hónapig megfigyelni, mielőtt radikális lépésre szánná el magát.
* **Kezelőanyagok próbája:** Enyhébb esetekben a szakirodalom és a gyakorlat említi a **kazein**, a **mannoproteinek / gumiarábikum**, az **aktív élesztőhéj**, bizonyos **borászati tanninok** (amelyek elfedhetik vagy részben megköthetik a hibát), illetve végső esetben az **aktív szén** alkalmazását. *Figyelem:* Az aktív szén erősen „lecsupaszítja” a bort (eltávolítja a szín- és értékes aromaanyagokat is), hatékonysága pedig egéríz ellen nem garantált.
* **Házasítás:** Ha a bor mikrobiológiailag már **100%-ban stabil és sterilen szűrt**, egy enyhén érintett tétel nagy arányú, magasabb savtartalmú, aromagazdag, egészséges borral házasítva az érzékszervi küszöbérték alá hígítható. *Szigorú szabály:* Soha ne házasítson stabilizálatlan egérízű bort egészséges tétellel, mert átviheti a fertőzést!
* **Súlyos fertőzés esetén:** Ha a hiba erős és a próbakezelések nem hoznak eredményt, a bort nem szabad palackozni – gazdaságilag és szakmailag ilyenkor a lepárlás (borpárlat készítése) marad a reális megoldás.

---

### 4. Hogyan előzhető meg a jövőben?

Mivel a hiba utólagos javítása bizonytalan, a borászatban a megelőzés a legfontosabb:
1. **Szigorú pincehigiénia:** Különös figyelmet kell fordítani a fahordók, csapok, tömlők és szivattyúk fertőtlenítésére. A *Brettanomyces*-szel vagy káros tejsavbaktériumokkal erősen fertőzött régi hordókat érdemes kiselejtezni vagy szakszerűen (gőzölés, ózon, kén) kezelni.
2. **pH-kontroll:** Törekedjen arra, hogy a must és a bor pH-ja 3,5 alatt maradjon (szükség esetén időben elvégzett savkorrekcióval).
3. **Irányított erjesztés:** Megbízható fajélesztők és – ha almasavbontás szükséges – szelektált *Oenococcus oeni* baktériumtörzsek alkalmazása csökkenti a vadmikrobák elszaporodásának esélyét.
4. **Időben történő kénezés:** Az alkoholos erjedés (vagy ha van, az almasavbontás) befejezése után **azonnal** állítsa be a pH-hoz igazított szabad $\text{SO}_2$-szintet.
5. **Seprőkezelés és oxigénvédelem:** Kerülje a magas pH-jú, alacsony kénszintű borok tartós durva seprőn tartását; a borokat mindig tartsa színültig töltve és hűvösen.
6. **Rendszeres érzékszervi ellenőrzés:** Az érlelés során rendszeresen kóstolja a tételeket (lehetőleg más, egérízre érzékeny kollégával együtt), hogy az esetleges mikrobiológiai elváltozást még csírájában el tudja csípni.

Ha megosztja a bor főbb adatait (fehér vagy vörösbor, pH, szabad $\text{SO}_2$, volt-e almasavbontás, tartályos vagy hordós tételről van-e szó), még pontosabban testre tudom szabni a javasolt teendőket.

## 5. Gemini 3.8 Flash válasza:

Az **egéríz** (*franciául: goût de souris, angolul: mousy off-flavor*) a borászat egyik legkellemetlenebb és legnehezebben kezelhető borhibája (illetve borbetegsége). Különösen az utóbbi években, az alacsony kénezésű technológiák és a spontán erjesztés térnyerésével vált ismét gyakorivá.

Az alábbiakban részletesen összefoglalom a kialakulás hátterét, az érzékszervi sajátosságokat, valamint a diagnosztikai és kezelési lépéseket.

---

### 1. Mikrobiológiai és technológiai folyamatok az egéríz kialakulásában

Az egérízt nem maga a „romlott bor”, hanem specifikus mikroorganizmusok által szintetizált illékony nitrogén-heterociklusos vegyületek okozzák:

* **2-acetil-tetrahidropiridin (ATHP)** – a leggyakoribb és legkifejezettebb komponens,
* **2-etil-tetrahidropiridin (ETHP)**,
* **2-acetil-1-pirrolin (APY)**.

Ezeknek a molekuláknak az érzékelési küszöbe rendkívül alacsony: **nanogramm/literes vagy mikrogramm/literes** koncentrációban már markánsan érezhetők.

#### Mikrobiológiai kórokozók:
* **Tejsavbaktériumok (LAB):** Különösen a heterofermentatív törzsek (*Lentilactobacillus hilgardii*, *Lactobacillus brevis*, *Lactiplantibacillus plantarum*), de kedvezőtlen körülmények között bizonyos *Oenococcus oeni* törzsek is képesek mindhárom vegyületet megtermelni.
* **Dekkera / Brettanomyces élesztők (*Brettanomyces bruxellensis*):** Képesek az ATHP és ETHP bioszintézisére, különösen akkor, ha az erjedés után kis mennyiségű oxigén éri a bort.

#### Biokémiai mechanizmus:
A vegyületek képződéséhez a mikroorganizmusoknak aminosav-prekurzorokra van szükségük – elsősorban **L-lizinre** és **L-ornitinre** –, valamint etanolra vagy a szénhidrát-anyagcsere köztitermékeire (acetaldehid, piruvát). A baktériumok vagy a Brettanomyces ezekből a molekulákból szintetizálja a piridin- és pirrolingyűrűs vegyületeket.

---

### 2. Milyen körülmények kedveznek a megjelenésének, és hogyan ismerhető fel?

#### Kedvező feltételek:
1. **Elégtelen kénezés (alacsony szabad $\text{SO}_2$):** A kén hiánya a legfőbb kiváltó ok, mivel a kénessav gátolná a tejsavbaktériumok és a káros élesztők elszaporodását.
2. **Magas pH-érték ($\mathbf{pH > 3,5–3,6}$):** Magas pH mellett a szabad kén hatékony része (a molekuláris kénessav) drasztikusan lecsökken, így a bor védtelen marad, és ideális közeg jön létre a baktériumok szaporodásához.
3. **Oxigénexpozíció (aeráció):** Különösen a *Brettanomyces* fertőzések esetében az oxigén jelenléte (fejtések, darabban hagyott hordók/tartályok, túlzott mikrooxidáció) beindítja vagy nagymértékben felgyorsítja az ATHP termelődését.
4. **Hosszú, védelem nélküli seprőntartás:** Az autolizáló (elhalt) élesztősejtekből bőségesen szabadulnak fel aminosavak (lizin, ornitin), táptalajt biztosítva a baktériumoknak.
5. **Elhúzódó vagy spontán almasavbontás (MLF):** Ha az almasavbontás kontrollálatlanul, nem szelektált kultúrával zajlik, a tejsavbaktériumok könnyen melléktermékként képeznek egérízt.

#### Érzékszervi felismerés – a hiba sajátos „csapdája”:
* **A pohárból szagolva nem vagy alig érezhető:** A tetrahidropiridinek bázikus tulajdonságúak. A bor savas közegében (pH 3,0–3,8) protonált (só) állapotban vannak jelen, ami **nem illékony**. Emiatt a pohárba szagolva a bor illata akár teljesen hibátlannak tűnhet!
* **A nyál pH-puffer hatása (retronazális érzékelés):** Amikor a bort a szájba vesszük és lenyeljük vagy kiköpjük, a szájüregben található nyál (pH 6,8–7,4) megemeli a kémhatást. A molekulák azonnal deprotonálódnak (szabad bázissá válnak), illékonnyá válnak, és a garat felől csapnak fel a szaglóhámra.
* **Karakter:** Állott egérketrec, egérvizelet, pörkölt kukoricapehely (popcorn), pirított mogyoróhéj, basmati rizs kellemetlen, tapadós lecsengése, amely percekig a szájban marad.
* **Anozmia:** A lakosság körülbelül **30%-a genetikailag érzéketlen** erre a vegyületre (nem érzi). Ezért bírálatkor fontos, hogy több ember kóstolja meg a tételt.

#### Gyors teszt a pincében:
* **Kézfej-teszt:** Cseppents egy csepp bort a kézfejedre vagy a tenyeredbe, dörzsöld szét, majd 10-15 másodperc múlva szagold meg. A bőr enyhén lúgosabb felülete és a testhőmérséklet azonnal elpárologtatja a bázikus formát, így az egérszag rögtön érezhetővé válik.
* **Szódabikarbónás próba:** Egy kis mintához adj egy csipet nátrium-hidrogén-karbonátot (szódabikarbónát). A felhabzás és a pH-emelkedés hatására az egérszag a pohárból is azonnal kiugrik.

---

### 3. Lépések a kivizsgálásra és a kezelésre

#### A) Kivizsgálás (Diagnosztika)
1. **Érzékszervi vizsgálat:** Végezzétek el a fenti lúgosítási gyorstesztet legalább 2-3 kóstolóval.
2. **Alap laboratóriumi vizsgálatok:**
   * **Szabad és összes $\text{SO}_2$:** Ellenőrizni kell a védelmi szintet (cél a molekuláris kénessav szintjének kiszámítása).
   * **pH és titrálható savtartalom:** Magas pH (> 3,6) megerősíti a hajlamot.
   * **Illósav-tartalom:** A magas illósav (ecetsav) gyakran jelzi a párhuzamos mikrobiális fertőzést.
   * **Almasav / tejsav arány és maradékcukor:** Zárult-e a malolaktikus és az alkoholos erjedés.
3. **Mikrobiológiai vizsgálat:**
   * Laboratóriumban mikroszkópos vizsgálat, táptalajos leoltás vagy qPCR teszt javasolt a tejsavbaktérium-szám és a *Brettanomyces* sejtszám felmérésére.
   * *Műszeres analízis:* Az ATHP és ETHP GC-MS (gázkromatográfia-tömegspektrometria) módszerrel kimutatható, de ez költséges, ritkán elérhető rutinvizsgálat; a gyakorlatban az érzékszervi és mikrobiológiai diagnózis általában elegendő.

#### B) Kezelési lehetőségek a meglévő tételnél
*Szakmai őszinteség:* Az egéríz a borászatban **irreverzibilisnek vagy rendkívül nehezen orvosolhatónak** számít, mivel a vegyületek kémiailag stabilak, és a szaglási küszöbük extrém alacsony. Az alábbi beavatkozásokkal lehet kísérletezni:

1. **Azonnali mikrobiológiai blokkolás:**
   * **Kénezés:** Emeld a szabad kénessavat úgy, hogy a **molekuláris $\text{SO}_2$ elérje a 0,8 mg/l-t** (ez pl. pH 3,6 mellett legalább 40–50 mg/l szabad ként igényel). Ez elpusztítja vagy inaktiválja a baktériumokat és élesztőket, megakadályozva a hiba további súlyosbodását.
   * **Sterilszűrés (0,45 µm):** Minél előbb szűrd át a bort membránszűrőn a mikroorganizmusok teljes fizikai eltávolítására.
2. **pH csökkentése (savpótlás):**
   * Ha a bor megengedi, borkősav hozzáadásával csökkenthető a pH (pl. 3,3–3,4 köré). Bár ez a szájban a nyál miatt nem tünteti el teljesen az ízt, csökkenti a vegyület szabad formájának arányát és javítja a kén hatásfokát.
3. **Aktív szenes derítés (Laboratóriumi próbadereféssel!):**
   * Speciális, szagtalanító aktív szénnel (10–30 g/hl dózisban) csökkenthető az ATHP-koncentráció.
   * *Hátránya:* Nem szelektív, a bor gyümölcsösségét, primer aromáit és színét is erősen kimeríti („kasztrálja”). Csak előzetes mikroderezési próbák után alkalmazd!
4. **Reduktív pihentetés és idő:**
   * Tapasztalatok szerint, ha a bort sterilszűrik, lekénezik, és **szigorúan oxigénmentes (reduktív), hideg környezetben** tartják hónapokon vagy akár 1-2 éven át, a vegyületek koncentrációja lassan redukálódhat vagy lebomolhat. Ez nem garantált, de előfordul.
5. **Mit NE tegyél? (Házasítás tiltása!):**
   * **Soha ne házasíts egérízes bort tiszta tétellel!** Az elképesztően alacsony érzékelési küszöb miatt a hibás tétel még 5–10%-os arányban is megfertőzi és tönkreteszi az egész tételt.
6. **Legvégső megoldás:**
   * Ha a tétel menthetetlen és a hiba túl markáns, a bort technológiai szeszfőzdébe (lepárlásra) vagy ipari ecetgyártásra érdemes értékesíteni.

---

### 4. Megelőzés a jövőben

* **Kénezési stratégia:** Ne késlekedj az erjedés utáni első kénezéssel, különösen, ha nincs szándékodban almasavbontást végezni. Az almasavbontás végeztével azonnal állítsd be a megfelelő védőkénezést.
* **Oxigén kizárása:** A zajos erjedést követően tarts minden tartályt és hordót teljesen tele (töltögetés), vagy használj védőgázt (argon, szén-dioxid, nitrogén).
* **Irányított almasavbontás:** Spontán baktériumflóra helyett használj megbízható, szelektált *Oenococcus oeni* fajtát, és a folyamat lezárulta után azonnal kénezz.
* **Seprőkezelés:** Ha seprőn érlelsz (sur lie), azt csak teljesen egészséges alapanyagból, alacsony pH-jú, kontrollált tételeknél végezd; a seprőt kóstolással és laborvizsgálattal rendszeresen ellenőrizd.
* **Pincehigiénia:** A fertőzött fahordók a *Brettanomyces* és a tejsavbaktériumok elsődleges gócpontjai. Az érintett hordókat forró gőzzel vagy ózonos mosással sterilizáld, súlyos esetben cseréld le őket.

## 6. Saját megfigyeléseim és gondolataim

> [!NOTE]
> Saját megfigyelésem:
>
> A Gemini 4 Neon válasza nagyon részletes volt, és alaposan bemutatta az egéríz kialakulásának mikrobiológiai hátterét. Hasznos, hogy megnevezte a felelős vegyületeket és a lehetséges mikroorganizmusokat, valamint kitért az aminosavak és az erjedési folyamatok szerepére is. A kivizsgálásnál konkrét laboratóriumi vizsgálatokat javasolt, ami szerintem fontos egy ilyen borászati problémánál. A kezelési lehetőségeket is részletesen ismertette, de néhány javaslatnál, például a kénezésnél és a savkorrekciónál, mindenképpen szükségesnek tartom a bor tényleges paramétereinek ismeretét. A válasz hosszú volt, de szakmai szempontból sok hasznos információt tartalmazott.

> [!NOTE]
> Saját megfigyelésem:
>
> A Gemini 3.8 Flash válasza szintén részletes és jól felépített volt. Tetszett, hogy könnyen követhetően mutatta be a hiba kialakulását, felismerését és kezelését. Különösen érdekesnek találtam a kézfejteszt és a több kóstoló bevonásának említését. A modell konkrétabb kezelési javaslatokat is adott, például az aktív szenes derítést, de ezeknél fontosnak tartom a próba kezelést és a szakmai ellenőrzést. A válaszban szereplő egyes konkrét adagolási és kezelési javaslatokat nem alkalmaznám automatikusan, mert azok a bor összetételétől és állapotától is függenek.

## 7. A két modell összehasonlítása

| Szempont | Gemini 4 Neon | Gemini 3.8 Flash |
|---|---|---|
| A hiba okainak bemutatása | Részletesen ismerteti a felelős vegyületeket, mikroorganizmusokat és a biokémiai folyamatokat. | Hasonlóan részletesen bemutatja a mikrobiológiai hátteret és a vegyületek kialakulását. |
| Szakmai pontosság | Sok szakmai részletet tartalmaz, de a konkrét kezelési értékeket és állításokat ellenőrizni kell. | Szintén sok szakmai információt ad, de néhány konkrét javaslat további ellenőrzést igényel. |
| A felismerés lehetőségei | Kitér a késleltetett utóízre, a bőrtesztre és a több kóstoló bevonására. | Bemutatja a késleltetett érzékelést, a kézfejtesztet és a szódabikarbónás próbát is. |
| Javítási javaslatok | Több kezelési lehetőséget mutat be, és hangsúlyozza a mikrobiológiai stabilizálást. | Konkrétabb kezelési példákat és adagolási értékeket is megad, de ezek alkalmazása körültekintést igényel. |
| Megelőzési tanácsok | Részletesen kitér a pincehigiéniára, a pH-ra, a kénezésre és a seprőkezelésre. | Hasonló megelőzési lehetőségeket sorol fel, különös tekintettel az oxigén kizárására és az irányított erjesztésre. |
| Gyakorlati használhatóság | Alapos kivizsgálási és kezelési tervet ad, laboratóriumi vizsgálatokkal kiegészítve. | Könnyen követhető lépéseket és konkrétabb gyakorlati ötleteket ad. |
| Érthetőség és áttekinthetőség | Nagyon részletes, de a sok szakkifejezés miatt nehezebben olvasható. | Jól tagolt és valamivel könnyebben követhető, bár ez a válasz is tartalmaz sok szakmai kifejezést. |

## 8. Összegzés

A két modell válasza sok hasonlóságot mutatott. Mindkettő helyesen a mikrobiológiai folyamatok felől közelítette meg az egéríz kialakulását, és mindkettő kitért a felismerésre, a laboratóriumi vizsgálatokra, a kezelésre és a megelőzésre.

A Gemini 4 Neon válaszát összességében alaposabbnak és részletesebbnek találtam. Különösen tetszett, hogy a kivizsgálás és a mikrobiológiai stabilizálás fontosságát is hangsúlyozta. A Gemini 3.8 Flash ezzel szemben több konkrét gyakorlati példát és kezelési javaslatot adott, ezért bizonyos részei könnyebben átültethetők a gyakorlatba.

Érdekes különbség volt a házasítás kérdése is: az első modell megfelelő mikrobiológiai stabilizálás után lehetőségként említette, míg a második modell egyértelműen ellenezte. Ez jól mutatja, hogy a modellek válaszait nem szabad automatikusan elfogadni.

Összességében a Gemini 4 Neon válaszát találtam meggyőzőbbnek a részletessége és a kivizsgálásra helyezett hangsúly miatt. Ugyanakkor egyik modell javaslatait sem alkalmaznám ellenőrzés nélkül. Egy tényleges borászati probléma esetén a laboratóriumi eredmények és a borászati szakember véleménye elengedhetetlen lehet.

## 9. Költségellenőrzés

A modellek összehasonlítása után ellenőriztem a Google Cloud Console Billing menüpontjában a költségeket.

`Billing → Reports → Live costs by SKU.`

<img width="1141" height="706" alt="Képernyőfotó 2026-12-04 - 14 47 56" src="https://github.com/user-attachments/assets/d592f947-f51e-4619-8fc9-0284b77beca7" />

<img width="1122" height="222" alt="Képernyőfotó 2026-12-04 - 14 48 26" src="https://github.com/user-attachments/assets/8e99daea-54d5-4568-8932-3180e01ef7dc" />


