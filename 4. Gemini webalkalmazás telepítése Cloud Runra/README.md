# 4. feladat – Gemini-alapú webalkalmazás létrehozása és telepítése Cloud Runra

## 1. A feladat célja

A feladat célja egy Gemini-modellre épülő, változó bemenetet használó prompt létrehozása a Google Cloud Vertex AI Studio / Agent Studio felületén, majd az abból generált webalkalmazás telepítése a Google Cloud Run szolgáltatásra.

Az alkalmazás témája a bőrápolási tanácsadás. A felhasználó a saját bőrtípusának vagy bőrproblémájának megadásával kérhet általános tanácsokat a Gemini-modelltől.

A webalkalmazást hitelesítéshez kötött hozzáféréssel, az Identity-Aware Proxy (IAP) segítségével szerettem volna elérhetővé tenni.

## 2. A prompt létrehozása

A Vertex AI Studio / Agent Studio felületén létrehoztam egy bőrápolási tanácsadó promptot.

A prompt egy bemeneti változót használ, amely lehetővé teszi, hogy a felhasználó különböző bőrtípusokkal vagy bőrproblémákkal kapcsolatban kérjen tanácsot.

A promptot elmentettem a Google Cloud projektben.

**A prompt főbb beállításai:**
- Téma: bőrápolási tanácsadás
- Modell: Gemini – a pontos modellváltozat a Studio felületén ellenőrizhető
- Bemenet: változóként megadott bőrtípus vagy bőrprobléma
- Nyelv: magyar

> [!NOTE]
> A prompt létrehozása és mentése sikeres volt. A prompt tesztelése során a modell megfelelő választ adott.

## 3. Webalkalmazás telepítése Cloud Runra

A mentett promptból a Vertex AI Studio / Agent Studio **Deploy as web app** funkciójával webalkalmazást hoztam létre.

A telepítés során hitelesítéshez kötött hozzáférést választottam az Identity-Aware Proxy (IAP) használatával.

**A telepítés adatai:**

| Beállítás | Érték |
|---|---|
| Platform | Google Cloud Run |
| Régió | `europe-west1` |
| Szolgáltatás neve | `genai-app-borszatitancsads-1-1796421432524` |
| Aktív revízió | `genai-app-borszatitancsads-1-1796421432524-00002-7dg` |
| CPU | 1 vCPU |
| Memória | 512 MiB |
| Maximális példányszám | 3 |
| Konténerport | 8080 |
| Hitelesítés | Identity-Aware Proxy (IAP) |

**Telepítés eredménye:** a Cloud Run szolgáltatás sikeresen létrejött és elindult.

> [!NOTE]
> A Cloud Run állapotjelzései szerint a szolgáltatás, a konfiguráció és az útvonalak is sikeresen elkészültek. A böngészős hozzáférés tesztelése azonban nem járt sikerrel.

## 4. A webalkalmazás működése

A létrehozott alkalmazás több Google Cloud szolgáltatás együttműködésével működik:

1. A felhasználó megnyitja a webalkalmazást.
2. Megadja a bőrtípusát vagy a bőrproblémáját.
3. A webalkalmazás továbbítja a kérést a Gemini-modellnek a Vertex AI szolgáltatáson keresztül.
4. A Gemini elkészíti a választ.
5. A webalkalmazás megjeleníti az eredményt.

A Cloud Run a webalkalmazás futtatására és kiszolgálására szolgál. A Gemini-modell nem a Cloud Run konténerében fut, hanem a Vertex AI szolgáltatáson keresztül érhető el.

## 5. Hozzáférés és hitelesítés

Az alkalmazás védelméhez az Identity-Aware Proxy (IAP) szolgáltatást használtam.

Az IAP feladata, hogy ellenőrizze a felhasználó személyazonosságát és hozzáférési jogosultságát, mielőtt az alkalmazás elérhetővé válna.

A konfiguráció során elvégeztem a következő lépéseket:

- IAP szolgáltatásidentitás létrehozása.
- Az IAP szolgáltatásfiókjának Cloud Run Invoker jogosultságának beállítása.
- Saját Google-fiók hozzáadása az IAP hozzáférési jogosultságaihoz.
- OAuth-konfiguráció létrehozása a Google Auth Platformon.

A beállított fontosabb szerepkörök:

| Szerepkör | Feladat |
|---|---|
| `roles/iap.httpsResourceAccessor` | Az IAP által védett alkalmazás felhasználói elérésének engedélyezése |
| `roles/run.invoker` | A Cloud Run szolgáltatás meghívásának engedélyezése az IAP szolgáltatásidentitása számára |

> [!NOTE]
> A szükséges jogosultságokat ellenőriztem, és a parancsok sikeresen lefutottak. Ennek ellenére a böngészős hozzáférés továbbra sem működik.

## 6. Tesztelés és eredmények

### 6.1. Prompt tesztelése

A promptot a Vertex AI Studio felületén teszteltem. A bemeneti változó megadásával a Gemini megfelelő választ adott a bőrápolási témában.

<text>**Eredmény:** sikeres.</text>

### 6.2. Cloud Run telepítés tesztelése

A Cloud Run szolgáltatás létrejött, a konténer elindult, és a szolgáltatás állapota sikeres telepítést jelzett.

A naplókban a következő események jelentek meg:

- `Application startup complete`
- `Default STARTUP TCP probe succeeded`
- `Ready: True`
- `ConfigurationsReady: True`
- `RoutesReady: True`

<text>**Eredmény:** a telepítés sikeres.</text>

### 6.3. Webalkalmazás böngészős tesztelése

Az alkalmazás URL-jének megnyitásakor a hitelesítés után a következő hibaüzenet jelent meg:

```text
Error: Forbidden

Your client does not have permission to get URL `/` from this server.
```

A korábbi hozzáférési teszt során `You don't have access` hibaüzenet is megjelent.

A Cloud Run naplókban a fő
