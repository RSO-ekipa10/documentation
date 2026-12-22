# 14. Upravljanje s konfiguracijo

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 5 | ✓ narejeno |

## Zahteva

Implementirajte koncepte za upravljanje konfiguracije.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Vsi parametri z namenom in privzeto vrednostjo | ✓ | razdelek "Configuration" v README vsake storitve |
| Konfiguracija ločena od kode, spremenljiva brez prevajanja in ponovne namestitve | ✓ | okoljske spremenljivke iz ConfigMap in Secret; ključi izvajanja v nadzorovani datoteki |
| Več virov konfiguracije | ✓ | privzete vrednosti v kodi → datoteka izvajanja → okoljske spremenljivke |

## Kaj smo naredili

Ista slika teče v vsakem okolju; razlikuje se le konfiguracija. Vsaka storitev ima en modul (`src/config.ts`), ki
ob zagonu prebere in preveri vse nastavitve. Nastavitve so v treh skupinah:

| Skupina | Primeri | Vir v gruči | Sprememba |
|---|---|---|---|
| navadne nastavitve | `PORT`, `METRICS_PORT`, `NATS_URL`, `TRADING_BASE_URL`, `AUTH_ISSUER`, `OUTBOX_POLL_MS`, `STREAM_MAX_AGE_DAYS`, `KEYCLOAK_TIMEOUT_MS` | ConfigMap iz vrednosti charta | ponovni zagon poda (samodejno ob spremembi) |
| skrivnosti | `DATABASE_URL`, `PROVIDER_API_KEY`, `WEBHOOK_SECRET`, `KEYCLOAK_CLIENT_SECRET` | Secret `<storitev>-env` iz organizacijske skrivnosti GitHub | ponovni zagon poda (samodejno ob spremembi) |
| ključi izvajanja | `LOG_LEVEL`, `FORCE_PAYOUT_FAILURE` (payments), `QUOTING_ENABLED` in `SPREAD_MICRO` (market-maker) | datoteka iz druge ConfigMap, priklopljena kot mapa | brez ponovnega zagona, v približno minuti |

## Kako deluje

- **Preverjanje ob zagonu.** Produkcijski zagon se ustavi s sporočilom, ki našteje vsako manjkajočo ali napačno
  nastavitev (vrednosti nikoli ne izpiše). Samo `APP_ENV=local` sme izpustiti infrastrukturo in takrat uporabi
  shrambe v pomnilniku. Keycloakov zagonski skript prav tako ne zažene strežnika, dokler katera nastavitev manjka, da v
  realmu ne ostane nobena označba `${...}`.
- **Ključi izvajanja.** Storitev datoteko izvajanja (`runtime.json` ali vrstice `KLJUČ=vrednost`) prebere ob zagonu,
  nato jo nadzoruje in vsakih nekaj sekund prebere znova. Napačna vrednost obdrži veljavno in se zapiše kot
  opozorilo. Varnostno stikalo bota je izjema: napačna ali prazna vrednost `QUOTING_ENABLED` bota ustavi, nikoli ga
  ne zažene.
- **Sprememba v gruči.** `helm upgrade ... --set-string runtime.SPREAD_MICRO=40000` spremeni le ConfigMap izvajanja;
  kubelet osveži priklopljeno datoteko, storitev jo prebere, pod se ne zažene znova. Trajna sprememba gre v
  `values-prod.yaml` prek pull requesta.
- **Skrivnosti.** Cevovod organizacijsko skrivnost `PAYMENTS_ENV` (vrstice `KLJUČ=vrednost`) zapiše v Secret
  `payments-env`, zgoščeno vrednost pa v anotacijo poda, zato se podi znova zaženejo natanko ob spremembi.
- **Spletni vmesnik** pred zagonom prebere `/config.json`, ki ga nginx streže ob datotekah aplikacije; ista slika
  tako teče z vsakim izdajateljem žetonov.
- **Meje vrednosti** so v kodi in v `values.schema.json` charta enake, zato napačno vrednost zavrne že `helm`.
- **Javni naslovi iz cevovoda.** Vrednosti, ki so odvisne od javnega gostitelja (izdajatelj žetonov `AUTH_ISSUER` v
  tenants, payments in audit, strani za vrnitev s plačila v payments, Keycloakova `KC_HOSTNAME` in `CHANCE_WEB_URL`),
  so v `values-prod.yaml` namenoma prazne. Cevovod jih izpolni iz organizacijske spremenljivke `PUBLIC_HOST`: `ci-cd.yml`
  storitve jih našteje kot predloge (`env.AUTH_ISSUER=https://{host}/realms/chance`). Pull request z njimi preveri tudi
  produkcijske vrednosti charta, kjer spremenljivka ni vidna, pa z nadomestnim gostiteljem `public-host.invalid`.
  Izdaja brez njih se ne zažene, namesto da bi vsak žeton zavrnila z 401 ali izdajala žetone in preusmeritve za
  localhost. Prehod iz iste spremenljivke dobi `hostname` (poslušalec, poti, certifikat in izdajatelj žetonov).
- **Kontakt ACME iz skrivnosti.** Kontaktni naslov računa Let's Encrypt prehod dobi iz organizacijske skrivnosti
  `ACME_EMAIL` prek vhoda `secret-values` ([6](06-cevovod-ci-cd.md)): v javnem repozitoriju in v dnevnikih zagonov ga
  ni, prazen pa ustavi namestitev.
- **Skrivnosti prehoda kot datoteke.** oauth2-proxy Secret `gateway-env` priklopi kot datoteke v `/run/secrets/app`
  (ena na ključ, samo za branje), njegova ConfigMap pa navede le poti (`OAUTH2_PROXY_CLIENT_SECRET_FILE`,
  `OAUTH2_PROXY_COOKIE_SECRET_FILE`). Skrivnosti tako niso v okolju procesa, kjer bi jih pokazal `kubectl describe`
  in podedovali podprocesi. Brez Secreta pod čaka, namesto da bi se zagnal brez skrivnosti.
- **Ena nastavitev za tok in izhodno tabelo.** `STREAM_MAX_AGE_DAYS` (privzeto 30 dni) je hkrati starost, do katere
  tok obdrži sporočilo, in čas, ko izhodna tabela obdrži objavljeno vrstico. Storitev tok nastavi ob povezavi, zato
  spremenjeno vrednost prevzame tudi obstoječi tok. Vse storitve, ki objavljajo, imajo isto vrednost, zato storitev,
  nameščena pozneje, še najde starejše dogodke, predvsem `TenantCreated`.
- **Meje odpornosti so nastavitve.** Število hkratnih klicev, poskusi, premori in odklopnik (`OUTGOING_*`), hkratne
  zahteve (`MAX_REQUESTS_IN_FLIGHT`) in čas poizvedbe (`DATABASE_STATEMENT_TIMEOUT_MS`) so v vrednostih charta; storitev
  jih ob zagonu preveri in se z vrednostjo zunaj meja ne zažene ([13](13-izolacija-in-toleranca-napak.md)).
- **Časovne omejitve klicev so nastavitve.** tenants ima `KEYCLOAK_TIMEOUT_MS` in `MARKETS_TIMEOUT_MS`, payments
  `PROVIDER_TIMEOUT_MS`, `TRADING_TIMEOUT_MS` in `KEYCLOAK_TIMEOUT_MS` (privzeto 3 s, od 100 ms do 60 s) za en poskus
  klica. `MARKETS_TIMEOUT_MS` velja samo
  za vprašanje storitvi markets; žeton storitve zanj tenants dobi prej, pod `KEYCLOAK_TIMEOUT_MS`. Vrata metrik `METRICS_PORT`
  (privzeto 9464) ne smejo biti enaka vratom API-ja; chart se z enakimi vrati ne izriše.

## Analiza

- **Okoljske spremenljivke se preberejo samo ob zagonu.** Zahteva pravi, da se konfiguracija spremeni brez ponovne
  namestitve. Za nastavitve, ki jih med delovanjem res spreminjamo (stopnja beleženja, prikaz napake izplačila,
  parametri bota), zato uporabimo nadzorovano datoteko iz ConfigMap. Ostale nastavitve se ne spreminjajo med
  delovanjem in ponovni zagon poda je zanje varnejši (vse se prebere enkrat in preveri skupaj).
- **Datoteka iz ConfigMap namesto konfiguracijskega strežnika.** Strežnik (na primer etcd ali Consul) bi bil še ena
  komponenta, ki mora teči, in še ena točka odpovedi. ConfigMap Kubernetes že ima, sprememba pa gre skozi Helm in Git
  kot vse ostalo.
- **Skrivnosti ločeno.** Skrivnosti niso v vrednostih charta (javni repozitorij) in ne v stanju Terraforma; cevovod
  jih zamaskira v dnevniku namestitve. Kubernetes Secret je le kodiran, ne šifriran; varnejša nadgradnja je Azure Key
  Vault prek identitete delovne obremenitve.
- **Keycloak skrivnosti obdrži v okolju** (`envFrom`), čeprav naj storitve Secret berejo kot datoteke
  ([6](06-cevovod-ci-cd.md)). Njegove možnosti (`KC_DB_PASSWORD`, `KC_BOOTSTRAP_ADMIN_PASSWORD`) nimajo oblike
  `*_FILE`, uvoz realma pa označbe `${...}` napolni samo iz okolja. Vstopni skript, ki bi datoteke prebral in izvozil,
  bi vrednosti vrnil v okolje strežnika in ne bi pridobil ničesar. Keycloakov trezor datotek bi lahko hranil geslo
  pošte in skrivnost Googla, ne pa možnosti in označb uvoza, zato bi skrivnosti razdelil na dva načina.
- **Javni naslov kot spremenljivka organizacije** namesto zapisa v `values-prod.yaml`: naslov se zamenja na enem
  mestu za vse storitve, pull request pa vseeno preveri izrisane vrednosti. Cena: produkcijske vrednosti v
  repozitoriju niso popolne; kdor namesti brez cevovoda, mora naslove podati sam.
- **Preveri vse, ustavi takoj.** Storitev z napačno nastavitvijo se ne zažene, namesto da bi delovala napol (na primer
  vsak žeton zavrnila z 401). Sonda zagona tako pokaže napako ob namestitvi, cevovod pa izdajo vrne.

## Dokazi

- Tabele nastavitev: [tenants](https://github.com/RSO-ekipa10/tenants#configuration),
  [payments](https://github.com/RSO-ekipa10/payments#configuration),
  [audit](https://github.com/RSO-ekipa10/audit#configuration),
  [identity](https://github.com/RSO-ekipa10/identity#configuration),
  [trading](https://github.com/RSO-ekipa10/trading#configuration),
  [market-maker](https://github.com/RSO-ekipa10/market-maker#configuration).
- Testi modula konfiguracije in nadzornika datoteke izvajanja (z lažno uro).
- identity: testi poženejo `docker-entrypoint.sh` z nastavitvami, ki jih mora zavrniti (manjkajoča nastavitev,
  nastavitve pošte, ki bi odpovedale ob prvem sporočilu, naslov skrbnika platforme, ki ni naslov, njegovo uporabniško
  ime z `@`, manjkajoč odjemalec Google). Isto ime zavrne že shema vrednosti charta.

## Omejitve in naslednji koraki

- Skupna tabela parametrov vseh storitev v tem poročilu.
- Prikaz spremembe ključa izvajanja v gruči po prvi namestitvi.
