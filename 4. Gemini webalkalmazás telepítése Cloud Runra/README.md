# Gemini webalkalmazás telepítése Cloud Runra

## 1. Cél

Egy Gemini modellt használó prompt elkészítése és tesztelése volt a cél a Google Cloud Agent Studio felületén, majd a prompt webalkalmazásként történő telepítése Cloud Runra.

Egy szőlőfajtákat bemutató borászati szakértői promptot készítettem. A felhasználó egy szőlőfajta nevét adja meg, az alkalmazás pedig rövid, szakmai összefoglalót készít róla.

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

### A Google hivatalos dokumentációjában felsorolt IAM-szerepkörök

| Hozzárendelés | Szerepkör neve | Szerepkör azonosítója |
|---|---|---|
| Saját felhasználói fiók | Agent Platform User | `roles/aiplatform.user` |
| Saját felhasználói fiók | Service Usage Admin | `roles/serviceusage.serviceUsageAdmin` |
| Saját felhasználói fiók | Project IAM Admin | `roles/resourcemanager.projectIamAdmin` |
| Saját felhasználói fiók | Cloud Run Admin | `roles/run.admin` |
| Saját felhasználói fiók | Cloud Run Source Developer | `roles/run.sourceDeveloper` |
| Compute Engine alapértelmezett szolgáltatásfiók | Vertex AI Service Agent | `roles/aiplatform.serviceAgent` |
| Compute Engine alapértelmezett szolgáltatásfiók | Cloud Build Service Account | `roles/cloudbuild.builds.builder` |

### A hibakeresés során külön hozzáadott jogosultság

| Hozzárendelés | Szerepkör neve | Szerepkör azonosítója | Eredmény |
|---|---|---|---|
| Saját felhasználói fiók | Cloud Run Invoker | `roles/run.invoker` | A hozzáadás után is Forbidden hiba jelentkezett. |

**Hivatalos Google-dokumentáció:**

[Deploy a prompt as a web application – Google Cloud dokumentáció](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agent-studio/deploy-vais-prompt)

*Megjegyzés: Csak azokat a szerepköröket jelölöm ténylegesen ellenőrzöttnek vagy hozzáadottnak, amelyeket a Google Cloud IAM felületén valóban ellenőriztem. A szolgáltatásfiókhoz tartozó jogosultságokat nem a saját felhasználói fiókhoz kell rendelni.*

A Google dokumentációja alapján ezután megpróbáltam a Set up local access via Cloud Shell lehetőséget használni. A leírás szerint ennek a funkciónak automatikusan létre kell hoznia és át kell adnia a szükséges parancsot a Cloud Shell terminálnak.

Azonban nálam nem adta át automatikusan a szükséges parancsot a Cloud Shellnek.

<img width="628" height="90" alt="Képernyőfotó 2026-12-05 - 10 01 11" src="https://github.com/user-attachments/assets/a9d2aee9-2e5e-433d-8561-b98bc372d94f" />

A hozzáférés megoldásához felmerült a nyilvános elérés engedélyezése is, de ezt nem választottam, mert a feladat célja a hitelesítéshez kötött hozzáférés kipróbálása, és nem szerettem volna az alkalmazást bárki számára elérhetővé tenni.

## Hivatalos dokumentáció

A Google Agent Studio hivatalos dokumentációja alapján az Agent Studio Public Preview verziójában a webalkalmazások hozzáférés-kezelése korlátozott lehet.

A dokumentáció szerint hitelesítéshez kötött hozzáférés esetén előfordulhat, hogy az alkalmazás közvetlen Cloud Run URL-je nem nyitható meg, és a helyi Cloud Shell proxy használata szükséges.

Ez összhangban van azzal, hogy a közvetlen URL megnyitása `Forbidden` hibát eredményezett.

[Deploy a prompt as a web app – Google Cloud](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agent-studio/deploy-vais-prompt)

## A Cloud Run és a Gemini működése

A Cloud Run nem magát a modellt futtatja.

A Cloud Run a telepített webalkalmazás kiszolgálásáért felel. Fogadja a felhasználó böngészőjéből érkező kéréseket, kezeli az alkalmazás működését, és biztosítja a webes felület elérhetőségét.

A modell hívása a Google Cloud által biztosított modellkiszolgáló infrastruktúrán történik. A webalkalmazás továbbítja a felhasználó által megadott adatot és a promptot a modell felé, majd megjeleníti a választ.

A Cloud Run az alkalmazást futtatja, a Gemini pedig külön szolgáltatásként végzi a generatív mesterséges intelligencia feladatot.

