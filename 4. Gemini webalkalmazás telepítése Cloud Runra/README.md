# Agent Studio – Borápolási tanácsadó Webalkalmazás (Cloud Run)

Agent Studio segítségével létrehozott és **Google Cloud Run**-ra telepített generatív AI webalkalmazás dokumentációját, konfigurációs adatait és a tesztelés során szerzett tapasztalatokat tartalmazza.

---

## 1. Projekt áttekintés és cél

* **Alkalmazás témája:** Személyre szabott bőrápolási tanácsadás generatív AI segítségével (Gemini modell).
* **Platform:** Google Cloud – Vertex AI Studio / Agent Studio & Cloud Run.
* **Projektazonosító (Project ID):** `agent-studio-teszt`
* **Projektszám (Project Number):** `845699368634`
* **Régió:** `europe-west1`
* **Fejlesztő / Tesztelő fiók:** `benedek600@gmail.com`

---

## 2. Repó struktúra (javasolt felépítés)

```text
.
├── README.md                     # Teljes projekt- és hibadokumentáció (4., 5., 6. pont)
├── docs/
│   ├── architecture.md           # Részletes architektúra és IAP működési folyamat
│   └── cloud-run-service.yaml    # Tisztított Cloud Run szolgáltatás leíró (titkos kulcsok nélkül)
└── .gitignore                    # Érzékeny adatok és lokális fájlok kizárása
```

---

## 3. Telepítés és konfiguráció (4. pont)

### 3.1. Prompt létrehozása és mentése
1. A **Vertex AI Studio / Agent Studio** felületén (`europe-west1` régióban) létrehoztam a bőrápolási tanácsadó promptot bemeneti változóval (pl. bőrtípus / bőrprobléma megadásához).
2. A promptot elmentettem a projektben (`aiplatform.googleapis.com/prompt-id: projects/845699368634/locations/europe-west1/datasets/1950142201535135744`).

### 3.2. Telepítés Cloud Runra
A mentett promptból a **Deploy as web app** funkcióval indítottam el a telepítést, **hitelesítéshez kötött hozzáféréssel (Identity-Aware Proxy – IAP)**.

* **Cloud Run szolgáltatás neve:** `genai-app-borszatitancsads-1-1796421432524`
* **Aktív revízió:** `genai-app-borszatitancsads-1-1796421432524-00002-7dg`
* **Konténerkép (Artifact Registry):** `europe-west1-docker.pkg.dev/agent-studio-teszt/cloud-run-source-deploy/genai-app-borszatitancsads-1-1796421432524`
* **Erőforrás-korlátok:** `1 vCPU` (`1000m`), `512 MiB` memória, max. 3 példány (`maxScale: 3`), `8080`-as port.
* **Állapot:** Sikeresen telepítve és elindítva (`Ready: True`, `ConfigurationsReady: True`, `RoutesReady: True`).
* **Alapértelmezett Cloud Run URL (kulcs nélkül):**
  `https://genai-app-borszatitancsads-1-1796421432524-wqq47avaeq-ew.a.run.app`

> **Biztonsági megjegyzés:** A dokumentáció és a repository szigorúan nem tartalmazza a *Manage App* felületen generált `?key=SECRET_KEY` paramétert.

---

## 4. Architektúra és működés (5. pont)

Az Agent Studio automatizált telepítője a következő komponensekből építi fel a megoldást:

1. **Forráskód és konténerizáció:** A Cloud Build a Google Cloud Storage bucketből (`run-sources-agent-studio-teszt-europe-west1`) felépíti a Python/Uvicorn alapú webalkalmazás konténerképét, és eltárolja az **Artifact Registry**-ben.
2. **Cloud Run futtatási környezet:** A konténer a `0.0.0.0:8080` porton indul el (`INFO: Uvicorn running on http://0.0.0.0:8080`), és a startup TCP próba sikeresen lefut (`Default STARTUP TCP probe succeeded`).
3. **Hitelesítés és hozzáférés-védelem (IAP):**
   * A szolgáltatáson engedélyezve van az Identity-Aware Proxy (`run.googleapis.com/iap-enabled: "true"`).
   * A bejövő kérések először az IAP / Google OAuth hitelesítési rétegen haladnak át, amely ellenőrzi a felhasználó jogosultságát (`IAP-secured Web App User` – `roles/iap.httpsResourceAccessor`), majd az IAP Service Agent (`service-845699368634@gcp-sa-iap.iam.gserviceaccount.com`) a `Cloud Run Invoker` (`roles/run.invoker`) szerepkör segítségével továbbítja a kérést a konténer felé.

---

## 5. Tesztelés, hibák és korlátok dokumentációja (6. pont)

### 5.1. Megfigyelt viselkedés és hibaüzenetek
Bár a Cloud Run szolgáltatás és maga a konténer hibátlanul elindult (`Application startup complete`, `Ready: True`), a böngészős megnyitás során hozzáférési blokkolásba ütköztem:

1. **Kezdeti megnyitáskor:**
   * `Error code 11` / `You don't have access` (`User: benedek600@gmail.com`).
2. **OAuth és IAP jogosultságok beállítása után (tiszta inkognitóablakban is):**
   * A Google-fiók hitelesítése sikeresen lefutott (bejelentkezés megtörtént), azonban közvetlenül utána a szerver a következő hibát adta vissza mind az alap URL-re, mind a *Manage App* felületről indított URL-re:
   ```text
   Error: Forbidden
   Your client does not have permission to get URL / from this server.
   ```
3. **Cloud Run naplóelemzés (Logs):**
   * A Cloud Run naplók megerősítették, hogy a `GET /` és `GET /favicon.ico` kérések `0 ms` feldolgozási idővel **`403` (Forbidden)** státuszkóddal utasítódtak el — azaz még a konténer elérése előtt, a Cloud Run / IAP hozzáférési peremrétegen akadtak el.

### 5.2. Elvégzett hibakeresési lépések
* **OAuth Consent Screen ellenőrzése:** A `benedek600@gmail.com` fiók felvétele a *Test users* listába (*Testing* státusz mellett).
* **IAM szerepkörök beállítása:**
  * Felhasználói szinten az `IAP-secured Web App User` (`roles/iap.httpsResourceAccessor`) szerepkör ellenőrzése.
  * Az IAP Service Agent (`service-845699368634@gcp-sa-iap.iam.gserviceaccount.com`) számára a `Cloud Run Invoker` (`roles/run.invoker`) szerepkör ellenőrzése/beállítása.
* **Tiszta újratelepítés és inkognitós teszt:** A korábbi példány törlése után újbóli telepítés (`genai-app-borszatitancsads-1-1796421432524`), valamint tesztelés több fióktól mentes inkognitóablakból és a Vertex AI Studio *Manage App* felületéről.
* **Szabálykövetés:** A biztonsági és platformszintű korlátozások megkerülésével (pl. nyilvános/nem hitelesített kényszerítéssel vagy túlzott `Owner` jogosultság osztásával) nem éltem.

### 5.3. Következtetés és lehetséges következő lépések
* A `0 ms` idejű `403` válaszok és a sikeres OAuth-belépés utáni elutasítás arra utalnak, hogy az **Agent Studio Preview** webalkalmazás-telepítés és az IAP-integráció között személyes (`@gmail.com`) fiók / projekt szintű jogosultsági vagy előzetes (*Preview*) korlátozás áll fenn.
* **Lehetséges következő lépések éles vagy szervezeti környezetben:**
  1. Tesztelés Google Workspace (szervezeti) fiókkal, ahol a szervezeti OAuth *Internal* mód és az IAP erőforrás-házirendek teljes körűen támogatottak.
  2. Az IAP erőforrás-szintű házirend (*Security > Identity-Aware Proxy*) és a Cloud Run IAP-integráció állapotának felülvizsgálata projekt-adminisztrátorral.

---

## 6. Erőforrás-takarítás (Cleanup)

A gyakorlat befejezése és a dokumentáció rögzítése után a felesleges költségek elkerülése érdekében az alábbi erőforrások törlése javasolt a `agent-studio-teszt` projektben (`europe-west1`):

1. **Cloud Run:** `genai-app-borszatitancsads-1-1796421432524` szolgáltatás törlése.
2. **Artifact Registry:** `cloud-run-source-deploy` repóban található konténerképek törlése.
3. **Cloud Storage:** `run-sources-agent-studio-teszt-europe-west1` bucketben lévő forrás-archívumok törlése.
4. **Vertex AI Studio:** Mentett teszt prompt eltávolítása (opcionális).
