# Követelményspecifikáció

**Projekt:** Automatizált infrastruktúra-üzemeltetés: deployment-stratégiák empirikus összehasonlítása rolling, blue-green és canary megközelítésben

## 1. Cél

A projekt célja egy automatizált, felhőnatív szoftverszállítási környezet, amelyben ellenőrzött körülmények között összehasonlítható a rolling, a blue-green és a canary deployment-stratégia. Az összehasonlítás három szempont szerint történik:

- **erőforrásköltség:** CPU és memória használat frissítéskor
- **szolgáltatás-kiesés (downtime):** hány sikertelen kérés, illetve a szolgáltatás romlás ideje frissítés alatt;
- **visszagörgetés (rollback) hatékonysága:** hibás kiadásnál mennyi idő alatt és mekkora veszteséggel jár a visszaállás

A vizsgálat alanya egy Go nyelvű gRPC mikroszolgáltatás, amely Python kódot futtat. Három verziója van: egy stabil és két szándékosan hibás. A hibás verziók valós üzemi kockázatokat modelleznek: memóriacsúcsot és válaszidő-növekedést.

## 2. Hatókör

### 2.1. A projekt része

1. A go mikroszolgáltatás és három különböző verziója konténerizálva.
2. GitHub Actions alapú CI/CD pipeline buildeléssel, teszteléssel, biztonsági elemzéssel (Trivy, SonarQube) és LocalStack-alapú felhőkompatibilitási ellenőrzéssel.
3. A Minikube-klaszter erőforrásainak és az NGINX Ingress hálózati szabályainak Terraform-alapú, könnyen reprodukálható megépítése.
4. A deployment-stratégiák frissítés, illetve kézi/automatikus rollback végrehajtása a forgalomirányítási szabályok befolyásolásával.
5. Megfigyelhetőség Prometheusszal és Grafanával, melyek segítségével ábrázolni és mérni lehet a downtime-ot és az erőforrásköltségeket.
6. Terhelés alapú tesztelés Grafana k6-tal.

### 2.2. Nem része a projektnek

- Éles/nyilvános üzemeltetés vagy valódi felhőszolgáltató (AWS) használata. A felhőkompatibilitást kizárólag emulációval ellenőrizzük.
- Többcsomópontos klaszter, magas rendelkezésre állás a klaszter szintjén.
- A beküldött Python kód elkülönítése. A biztonsági elemzés nem a futtatot kódra tartozik, hanem a szoftverellátási láncra
- Felhasználókezelés és hitelesítés.

## 3. Környezet és szereplők

| Szereplő vagy elem   | Leírás                                                   |
| -------------------- | -------------------------------------------------------- |
| Fejlesztő-üzemeltető | Egyetlen személy, aki fejleszt, kiad és méréseket végez. |
| Lokális gép          | A Minikube-klaszter                                      |
| GitHub               | Kódtár, GitHub Actions.                                  |
| Kliens               | A k6 terhelésgenerátor és kézi teszteléskor a `grpcurl`. |

## 4. Fogalmak

| Fogalom          | Jelentés ebben a projektben                                                                                               |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Stabil verzió    | `v1.0.0`, az elvárt működésű kiadás.                                                                                      |
| Hibás verzió     | `v1.1.0` (memóriacsúcs) vagy `v1.2.0` (válaszidő-növekedés).                                                              |
| Sikertelen kérés | Olyan kérés, mely gRPC-hibával vagy kliensoldali időtúllépéssel zárul. A Python kód hibája nem számít sikertelen kérésnek |
| Downtime         | TODO                                                                                                                      |
| Rollback-idő     | A hiba észlelésének kezdetétől a stabil verzióra visszaálláshoz szükséges idő                                             |


## 5. Funkcionális követelmények

**Prioritás:** K = kötelező, A = ajánlott, O = opcionális.
**Állapot:** Kész, Részben, Tervezett.

### 5.1. Vizsgált szolgáltatás

| Követelmény                                                                                                                    | Prioritás | Állapot |
| ------------------------------------------------------------------------------------------------------------------------------ | --------- | ------- |
| A szolgáltatás gRPC segítségével fogad Python forráskódot lefuttatja, és visszaadja a stdout-ot, a stderr-t, a kilépési kódot. | K         | Kész    |
| A futtatás időkorlátos (alapértelmezés szerint 5 mp). Időtúllépéskor a Python folyamat leáll, a kilépési kód -1.               | K         | Kész    |
| Három verzió készül egy közös alapból, verziók valszeg git tagekkel? TODO                                                      | K         | Kész    |

### 5.2. Konténerizálás

| Követelmény                                                                                                   | Prioritás | Állapot   |
| ------------------------------------------------------------------------------------------------------------- | --------- | --------- |
| Minden verzióból image készül, amelynek tagje megegyezik a git taggel.                                        | K         | Részben   |
| Az image többfázisú buildből készül; a futtatókörnyezet csak a binárist és a Python interpretert tartalmazza. | K         | Kész      |
| A konténer nem root felhasználóként fut.                                                                      | K         | Tervezett |
| Az alap image-ek verziója rögzített.                                                                          | A         | Tervezett |

### 5.3. CI/CD pipeline

TODO

### 5.4. Infrastruktúra mint kód

TODO

### 5.5. Deployment-vezérlés



### 5.6. Terhelésgenerálás

TODO

### 5.7. Megfigyelhetőség

TODO

## 6. Nem funkcionális követelmények

TODO

## 7. Korlátok és feltételezések

1. **Egycsomópontos klaszter.** A Minikube egy gépen fut, ezért a „költség” itt erőforrás-felhasználást jelent (CPU-idő, memória), nem pénzt.
2. **Közös hardver.** A klaszter, a mérőeszközök és a terhelésgenerátor ugyanazon a gépen osztoznak. Ez a mérések érvényességét fenyegető tényező.
3. TODO

## 8. Nyomon követés: követelmény → fázis

| Fázis                              | Követelmények |
| ---------------------------------- | ------------- |
| 1. Szolgáltatás és konténerizálás  |               |
| 2. CI/CD pipeline                  |               |
| 3. Infrastruktúra mint kód         |               |
| 4. Deployment-vezérlés és terhelés |               |
| 5. Megfigyelhetőség                |               |


## 9. Nyitott kérdések

