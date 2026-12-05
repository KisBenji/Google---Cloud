# Gemini webalkalmazás telepítése Cloud Runra

## 1. Cél

A gyakorlat célja egy Gemini-modellt használó prompt elkészítése és tesztelése a Google Cloud Agent Studio felületén, majd a prompt webalkalmazásként történő telepítése Cloud Runra.

A feladat során egy szőlőfajtákat bemutató borászati szakértői promptot készítettem. A felhasználó egy szőlőfajta nevét adja meg, az alkalmazás pedig rövid, szakmai összefoglalót készít róla.

## 2. **Prompt szövege:**

```text
Borászati szakértő vagy. Elemezd a megadott szőlőfajtát: xy fajta.

Mutasd be röviden:
1. a fajta eredetét és fő termesztési jellemzőit;
2. a szőlő és a belőle készült bor tulajdonságait;
3. a jellemző aroma- és ízjegyeket;

A választ magyarul, szakmailag pontosan készítsd el.
```

A promptot az Agent Studio felületén hoztam létre, a változót beállítottam, majd elmentettem.

<img width="694" height="716" alt="Képernyőfotó 2026-12-05 - 9 03 37" src="https://github.com/user-attachments/assets/b0c8417c-6791-4c71-aaa5-382fa067975b" />


## 3. Modell és telepítés

**Modell neve:** Gemini 3.8 Flash

**Telepítés módja:** Agent Studio → Deploy as app

<img width="583" height="457" alt="Képernyőfotó 2026-12-05 - 9 04 48" src="https://github.com/user-attachments/assets/b05021f4-893c-482e-acad-544e7904e3a4" />


**Választott hozzáférés:** hitelesítéshez kötött hozzáférés, Google Cloud IAM / IAP beállításokkal.

<img width="585" height="632" alt="Képernyőfotó 2026-12-05 - 9 08 18" src="https://github.com/user-attachments/assets/4f9cea83-e9e3-452d-8695-197132976a00" />

A telepítés során létrejött a Cloud Run szolgáltatás. Az alkalmazás közvetlen böngészős megnyitásakor azonban jogosultsági hiba jelentkezett.

<img width="727" height="114" alt="Képernyőfotó 2026-12-05 - 9 39 21" src="https://github.com/user-attachments/assets/4088c769-6c2a-41b6-9a76-739e5d98de07" />

A Cloud Run naplójában az alábbi figyelmeztetés is megjelent:

```text
The request was not authenticated. Either allow unauthenticated invocations or set the proper Authorization header. The IAM principal lacks {run.routes.invoke} permission.
```

## Jogosultságok ellenőrzése és hibakeresés

A hiba jelentkezése után ellenőriztem a Google Cloud projekt jogosultságait, és a Google hivatalos telepítési dokumentációja alapján hozzáadtam a szükséges szerepköröket.

Ellenőriztem a saját felhasználói fiókom jogosultságait, valamint a telepítéshez használt szolgáltatásfiók beállításait. A saját fiókomhoz hozzáadtam a Cloud Run Invoker szerepkört is.

A jogosultságok beállítása után ismét megpróbáltam megnyitni az alkalmazást, de a hiba továbbra is fennállt.

A Google dokumentációja alapján ezután megpróbáltam a Set up local access via Cloud Shell lehetőséget használni. A leírás szerint ennek a funkciónak automatikusan létre kell hoznia és át kell adnia a szükséges parancsot a Cloud Shell terminálnak.

Nálam azonban a Cloud Shell megnyitása után a dokumentáció szerinti parancs nem jelent meg. Többször újra megpróbáltam a helyi hozzáférés beállítását, ellenőriztem a megfelelő Google-fiókot és a projektazonosítót, valamint a Cloud Shell működését is. A terminál önálló parancsok futtatására működött, de az Agent Studio által generált parancs automatikus átadása nem sikerült.

<img width="628" height="90" alt="Képernyőfotó 2026-12-05 - 10 01 11" src="https://github.com/user-attachments/assets/a9d2aee9-2e5e-433d-8561-b98bc372d94f" />


A hozzáférés megoldásához felmerült a nyilvános elérés engedélyezése is, de ezt nem választottam, mert a feladat célja a hitelesítéshez kötött hozzáférés kipróbálása, és nem szerettem volna az alkalmazást bárki számára elérhetővé tenni.

A próbálkozások után az alkalmazás továbbra sem volt megnyitható.

## Hivatalos dokumentáció

A Google Agent Studio hivatalos dokumentációja alapján az Agent Studio Public Preview verziójában a webalkalmazások hozzáférés-kezelése korlátozott lehet.

A dokumentáció szerint hitelesítéshez kötött hozzáférés esetén előfordulhat, hogy az alkalmazás közvetlen Cloud Run URL-je nem nyitható meg, és a helyi Cloud Shell proxy használata szükséges.

Ez összhangban van azzal, hogy a közvetlen URL megnyitása `Forbidden` hibát eredményezett.

A helyi hozzáférés beállítására szolgáló Agent Studio-menüpont azonban nálam nem adta át automatikusan a szükséges parancsot a Cloud Shellnek. Emiatt ezt a lehetőséget még nem sikerült működés közben ellenőrizni.

Ez jelenleg feltételezett magyarázat, nem bizonyított végleges ok.

[Deploy a prompt as a web app – Google Cloud](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agent-studio/deploy-vais-prompt)

## A Cloud Run és a Gemini működése

A Cloud Run nem magát a modellt futtatja.

A Cloud Run a telepített webalkalmazás kiszolgálásáért felel. Fogadja a felhasználó böngészőjéből érkező kéréseket, kezeli az alkalmazás működését, és biztosítja a webes felület elérhetőségét.

A modell hívása a Google Cloud által biztosított modellkiszolgáló infrastruktúrán történik. A webalkalmazás továbbítja a felhasználó által megadott adatot és a promptot a modell felé, majd megjeleníti a választ.

A Cloud Run az alkalmazást futtatja, a Gemini pedig külön szolgáltatásként végzi a generatív mesterséges intelligencia feladatot.

