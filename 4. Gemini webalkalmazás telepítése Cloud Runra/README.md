# Gemini webalkalmazás telepítése Cloud Runra

## 1. Cél

A gyakorlat célja egy Gemini-modellt használó prompt elkészítése és tesztelése a Google Cloud Agent Studio felületén, majd a prompt webalkalmazásként történő telepítése Cloud Runra.

A feladat során egy szőlőfajtákat bemutató borászati szakértői promptot készítettem. A felhasználó egy szőlőfajta nevét adja meg, az alkalmazás pedig rövid, szakmai összefoglalót készít róla.

## 2. **Prompt szövege:**

```text
Te egy tapasztalt borászati szakértő vagy. Elemezd a megadott szőlőfajtát: {{szolofajta}}.

Mutasd be röviden:
1. a fajta eredetét és fő termesztési jellemzőit;
2. a szőlő és a belőle készült bor tulajdonságait;
3. a jellemző aroma- és ízjegyeket;
4. a termőhelyi és éghajlati adottságokat;
5. az ajánlott ételpárosításokat.

Magyarul, szakmailag pontosan, közérthetően és áttekinthetően válaszolj.
```

A promptot az Agent Studio felületén hoztam létre, a változót beállítottam, majd elmentettem.

<img width="694" height="716" alt="Képernyőfotó 2026-12-05 - 9 03 37" src="https://github.com/user-attachments/assets/b0c8417c-6791-4c71-aaa5-382fa067975b" />


![A prompt és a változó beállítása](images/01-prompt.png)

## 3. Modell és telepítés

**Google Cloud projekt:** `agent-studio-teszt`

**Modell neve:** [IDE ÍRD BE AZ AGENT STUDIO-BAN LÁTHATÓ MODELL NEVÉT]

**Telepítés módja:** Agent Studio → Deploy as app

**Célkörnyezet:** Google Cloud Run

**Választott hozzáférés:** hitelesítéshez kötött hozzáférés, Google Cloud IAM / IAP beállításokkal.

A telepítés során létrejött a Cloud Run szolgáltatás. Az alkalmazás közvetlen böngészős megnyitásakor azonban jogosultsági hiba jelentkezett.

**Képernyőkép helye:**

`images/02-deployment.png`

![Az Agent Studio telepítési felülete](images/02-deployment.png)

## 4. A telepítés során tapasztalt hiba

A Cloud Run szolgáltatás közvetlen megnyitásakor a következő hibaüzenet jelent meg:

```text
Error: Forbidden

Your client does not have permission to get URL / from this server.
```

A Cloud Run naplójában az alábbi figyelmeztetés is megjelent:

```text
The request was not authenticated. Either allow unauthenticated invocations or set the proper Authorization header. The IAM principal lacks {run.routes.invoke} permission.
```

A hiba alapján a kérés hitelesítése vagy a szolgáltatás meghívásához szükséges jogosultság nem volt megfelelő.

## 5. Az eddig elvégzett hibakeresés

A hiba elhárítására az alábbi lépéseket végeztem el:

1. Ellenőriztem, hogy a megfelelő Google Cloud projekt van-e kiválasztva.
2. A Cloud Shellben a `gcloud config get-value project` parancs eredménye `agent-studio-teszt` lett.
3. Ellenőriztem a Cloud Shell működését az `echo TESZT` paranccsal.
4. A saját Google-fiókomhoz hozzáadtam a Cloud Run Invoker (`roles/run.invoker`) szerepkört a projekt IAM-beállításainál.
5. Újra megpróbáltam megnyitni az alkalmazást az Agent Studio Manage web app felületéről.
6. Megpróbáltam használni a **Set up local access via Cloud Shell** lehetőséget is.

A helyi hozzáférés beállításakor új Cloud Shell-lap nyílt meg, de a dokumentáció szerint automatikusan átadandó parancs nem jelent meg a terminálban. A parancs kézi beillesztésével sem sikerült elindítani a hozzáférést.

A jogosultság hozzáadása után a böngészős megnyitás továbbra is `Forbidden` hibát adott.

**Képernyőképek helye:**

- `images/03-cloud-run-forbidden.png`
- `images/04-cloud-run-log.png`
- `images/05-iam-role.png`
- `images/06-cloud-shell.png`

## 6. A hiba lehetséges oka

A Google Agent Studio hivatalos dokumentációja alapján az Agent Studio Public Preview verziójában a webalkalmazások hozzáférés-kezelése korlátozott lehet.

A dokumentáció szerint hitelesítéshez kötött hozzáférés esetén előfordulhat, hogy az alkalmazás közvetlen Cloud Run URL-je nem nyitható meg, és a helyi Cloud Shell-proxy használata szükséges.

Ez összhangban van azzal, hogy a közvetlen URL megnyitása `Forbidden` hibát eredményezett.

A helyi hozzáférés beállítására szolgáló Agent Studio-menüpont azonban nálam nem adta át automatikusan a szükséges parancsot a Cloud Shellnek. Emiatt ezt a lehetőséget még nem sikerült működés közben ellenőrizni.

Ez jelenleg feltételezett magyarázat, nem bizonyított végleges ok.

**Hivatalos dokumentáció:**

[Deploy a prompt as a web app – Google Cloud](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agent-studio/deploy-vais-prompt)

## 7. A Cloud Run és a Gemini működésének magyarázata

A Cloud Run nem magát a Gemini-modellt futtatja.

A Cloud Run a telepített webalkalmazás kiszolgálásáért felel. Fogadja a felhasználó böngészőjéből érkező kéréseket, kezeli az alkalmazás működését, és biztosítja a webes felület elérhetőségét.

A Gemini-modell hívása a Google Cloud által biztosított modellkiszolgáló infrastruktúrán történik. A webalkalmazás továbbítja a felhasználó által megadott adatot és a promptot a modell felé, majd megjeleníti a kapott választ.

Tehát a Cloud Run az alkalmazást futtatja, a Gemini pedig külön szolgáltatásként végzi a generatív mesterségesintelligencia-feladatot.

## 8. A projekt jelenlegi állapota

A prompt elkészült és el lett mentve, a Cloud Run-telepítés megtörtént, de a hitelesítéshez kötött böngészős teszt jelenleg nem sikeres.

A feladat befejezéséhez még szükséges:
- a helyi hozzáférés működésének ellenőrzése vagy a Preview korlátozásának további vizsgálata;
- egy sikeres modellválasz dokumentálása, ha az alkalmazás elérhetővé válik;
- a Cloud Run szolgáltatás és a hozzá kapcsolódó tárolási erőforrások ellenőrzése;
- a már nem szükséges erőforrások törlése a gyakorlat végén.

A jelenlegi dokumentáció a ténylegesen elvégzett lépéseket és az eddig tapasztalt hibákat rögzíti.
