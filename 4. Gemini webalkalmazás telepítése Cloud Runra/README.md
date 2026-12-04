# Borászati szaktanácsadó webalkalmazás telepítése Cloud Runra

## 1. A feladat célja

A feladat célja egy mesterséges intelligencián alapuló borászati szaktanácsadó webalkalmazás létrehozása és telepítése a Google Cloud Platform segítségével.

Az alkalmazás célja, hogy a felhasználók borászati kérdéseket tehessenek fel, és ezekre érthető, szakmai jellegű válaszokat kapjanak.

A feladat során a Vertex AI Studio / Agent Studio segítségével elkészítettem az alkalmazást, majd a Google Cloud Run szolgáltatásra telepítettem.

## 2. A prompt létrehozása

Első lépésként létrehoztam a borászati szaktanácsadó működését meghatározó promptot.

A prompt célja, hogy az alkalmazás borászati témájú kérdésekre válaszoljon, például a szőlőtermesztéssel, borkészítéssel, borhibákkal és a borok kezelésével kapcsolatban.

A válaszoknak magyar nyelven, érthetően és szakmailag megalapozottan kell megjelenniük.

![A prompt létrehozása](./images/01-prompt-letrehozasa.png)

## 3. A webalkalmazás telepítése Cloud Runra

A prompt és az alkalmazás beállítása után elindítottam a telepítést a Google Cloud Run szolgáltatásra.

A telepítés során az alábbi beállításokat használtam:

- **Szolgáltatás neve:** `genai-app-borszatitancsads-1-1796421432524`
- **Régió:** `europe-west1`
- **CPU:** 1 vCPU
- **Memória:** 512 MiB
- **Maximális példányszám:** 3
- **Port:** 8080

A telepítés eredményeként létrejött a Cloud Run szolgáltatás.

![Cloud Run telepítés](./images/02-cloud-run-telepites.png)

## 4. A Cloud Run szolgáltatás ellenőrzése

A telepítés után ellenőriztem a szolgáltatás állapotát a Google Cloud Console felületén.

A szolgáltatás állapota a telepítés után sikeres volt, a konfiguráció és az útvonalbeállítás is elkészült.

A futtatókörnyezet Python és Uvicorn alapú, a szolgáltatás a 8080-as porton fogadja a kéréseket.

![Cloud Run szolgáltatás](./images/03-cloud-run-szolgaltatas.png)

## 5. Hozzáférés és hitelesítés

A webalkalmazás hozzáférésének szabályozásához Identity-Aware Proxy (IAP) hitelesítést állítottam be.

A hozzáféréshez szükséges jogosultságokat a Google Cloud IAM rendszerében konfiguráltam. A beállítás célja, hogy az alkalmazást csak az arra jogosult felhasználók érhessék el.

![IAP jogosultságok](./images/04-iap-jogosultsag.png)

## 6. Tesztelés és eredmények

A telepítés után megpróbáltam megnyitni a webalkalmazást, és ellenőriztem a hozzáférést.

A tesztelés során a szolgáltatás elindult, azonban a webes felület elérésekor jogosultsági hiba jelentkezett.

A böngészőben megjelenő hibaüzenet:

`Forbidden: Your client does not have permission to get URL / from this server.`

A Cloud Run naplóiban a főoldal eléréséhez kapcsolódó 403-as válaszok is megjelentek.

![Hozzáférési hiba](./images/05-hozzaferesi-hiba.png)

## 7. A tapasztalt probléma

A telepítés technikai része sikeresen lezajlott, a Cloud Run szolgáltatás létrejött és futó állapotba került. A webalkalmazás tényleges elérése azonban a tesztelés során nem működött megfelelően.

A jogosultságok és az IAP-beállítások ellenőrzése ellenére a 403-as hiba továbbra is jelentkezett.

A hiba pontos okát nem sikerült egyértelműen megállapítani, ezért nem állítható, hogy a webalkalmazás teljes funkcionalitása sikeresen tesztelve lett.

## 8. Összegzés – saját megfigyelések

A feladat során megismertem, hogyan lehet egy Agent Studio-ban létrehozott mesterségesintelligencia-alapú alkalmazást Google Cloud Runra telepíteni.

A gyakorlat során tapasztaltam, hogy a sikeres telepítés önmagában még nem garantálja a webalkalmazás elérhetőségét. A hozzáférési jogosultságok és a hitelesítés megfelelő beállítása szintén fontos része a folyamatnak.

Bár a webalkalmazás elérése nem működött megfelelően, a telepítés és a kapcsolódó GCP-beállítások során hasznos gyakorlati tapasztalatokat szereztem.
