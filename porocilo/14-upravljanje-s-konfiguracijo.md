# 14. Upravljanje s konfiguracijo

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 5 | ✓ narejeno |

## Zahteva

Implementirajte koncepte za upravljanje konfiguracije.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Vsi parametri z namenom in privzeto vrednostjo | ✓ | skupna tabela v [prilogi B](priloga-b-nastavitve.md), podrobno v razdelku "Configuration" v README vsake storitve |
| Konfiguracija ločena od kode, spremenljiva brez prevajanja in ponovne namestitve | ✓ | okoljske spremenljivke iz ConfigMap, skrivnosti v datotekah iz Secreta; ključi izvajanja v nadzorovani datoteki |
| Več virov konfiguracije | ✓ | privzete vrednosti v kodi → datoteka izvajanja → okoljske spremenljivke; za skrivnosti datoteke iz Secreta |

## Kaj smo naredili

Ista slika teče v vsakem okolju; razlikuje se le konfiguracija. Vsaka storitev ima en modul (`src/config.ts`), ki
ob zagonu prebere in preveri vse nastavitve. Nastavitve so v štirih skupinah:

| Skupina | Primeri | Vir v gruči | Sprememba |
|---|---|---|---|
| navadne nastavitve | `PORT`, `METRICS_PORT`, `NATS_URL`, `TRADING_BASE_URL`, `AUTH_ISSUER`, `OUTBOX_POLL_MS`, `STREAM_MAX_AGE_DAYS`, `KEYCLOAK_TIMEOUT_MS` | ConfigMap iz vrednosti charta | ponovni zagon poda (samodejno ob spremembi) |
| skrivnosti | `DATABASE_URL`, `PROVIDER_API_KEY`, `WEBHOOK_SECRET`, `KEYCLOAK_CLIENT_SECRET`, `EXCHANGE_RATE_API_KEY` | Secret `<storitev>-env` iz organizacijske skrivnosti GitHub, priklopljen kot datoteke | workflow `cluster`, ki znova zažene samo storitve s spremenjeno vrednostjo |
| ključi izvajanja | `LOG_LEVEL` (vseh sedem mikrostoritev in payment-provider), `FORCE_PAYOUT_FAILURE` (payments), `QUOTING_ENABLED`, `SPREAD_MICRO`, `LEVELS` in `RECHECK_INTERVAL_MS` (market-maker), meje financiranja, najkrajši rok trga, samodejno zapiranje ter omejitvi trgov in povezav na dan (markets), `ORDERS_ENABLED`, `ORDER_AMOUNT_MAX`, `MAX_OFFERS_PER_SIDE` in omejitvi poslov na dan (trading), `HISTORY_MAX_POINTS` in `HISTORY_ENABLED` (market-data) | datoteka iz druge ConfigMap, priklopljena kot mapa | brez ponovnega zagona, v nekaj minutah po združitvi |
| zastavice funkcij | `deposits` in `withdrawals` (payments), `share-links` (tenants) | datoteka `flags.json` v isti ConfigMap | ena vrstica v `deployments`, brez ponovnega zagona |

## Kako deluje

- **Preverjanje ob zagonu.** Produkcijski zagon se ustavi s sporočilom, ki našteje vsako manjkajočo ali napačno
  nastavitev (vrednosti nikoli ne izpiše). Samo `APP_ENV=local` sme izpustiti infrastrukturo in takrat uporabi
  shrambe v pomnilniku. Keycloakov zagonski skript prav tako ne zažene strežnika, dokler katera nastavitev manjka, da v
  realmu ne ostane nobena označba `${...}`.
- **Ključi izvajanja.** Storitev datoteko izvajanja (`runtime.json` ali vrstice `KLJUČ=vrednost`) prebere ob zagonu,
  nato jo nadzoruje in vsakih nekaj sekund prebere znova. Napačna vrednost obdrži veljavno in se zapiše kot
  opozorilo. Varnostni stikali sta izjema: napačna ali prazna vrednost `QUOTING_ENABLED` bota ustavi, nikoli ga
  ne zažene, `AUTO_CLOSE_ENABLED` pa izklopi samodejno zapiranje trgov in to zapiše kot napako.
- **Okolje prevlada nad datoteko.** Ključ, ki ga nastavi okolje, zato ostane do konca procesa. Chart payments je `LOG_LEVEL`
  nastavljal na obeh mestih, sprememba v datoteki pa ni imela učinka; to smo opazili pri pregledu kode 27. 12. 2026. Shema
  vrednosti zdaj ključa izvajanja v `env` ne sprejme. Pri payment-provider sprememba brez ponovnega zagona pomeni še nekaj
  več: seje hrani v pomnilniku in bi jih zaradi podrobnejšega dnevnika izgubil.
- **Pravila trgov brez ponovnega zagona.** markets iz priklopljene ConfigMap bere `LOG_LEVEL`, `MARKET_FUNDING_MIN`,
  `MARKET_FUNDING_MAX`, `MARKET_MIN_LEAD_MS`, `AUTO_CLOSE_ENABLED`, `AUTO_CLOSE_INTERVAL_MS`, `MARKETS_PER_DAY_MAX` in
  `SHARE_LINKS_PER_DAY_MAX`. Nova pravila veljajo
  od naslednje zahteve, obstoječi trgi ostanejo, kot so bili ustvarjeni. Če bi spodnja meja financiranja presegla
  zgornjo, ostaneta obe prejšnji. Izbrisana vrstica vrne zagonsko vrednost, chart pa teh ključev v `env` ne sprejme,
  ker bi okolje prevladalo nad datoteko.
- **Zgodovina cen v market-data.** Med delovanjem se spreminjajo `LOG_LEVEL`, `HISTORY_MAX_POINTS` (koliko razredov
  sme zajeti ena zahteva, privzeto 1000, od 10 do 10 000) in `HISTORY_ENABLED` (`false` zgodovino začasno ustavi).
  Prazna ali napačna vrednost obdrži veljavno, zato tipkarska napaka ustavitve ne razveljavi.
- **Sprememba v gruči.** Ključ izvajanja se spremeni v repozitoriju
  [deployments](https://github.com/RSO-ekipa10/deployments), v datoteki `apps/values.yaml`, na primer:

  ```yaml
  services:
    payments: { settings: { "runtime.LOG_LEVEL": debug, "runtime.FORCE_PAYOUT_FAILURE": "true" } }
  ```

  Argo CD spremeni le ConfigMap izvajanja, kubelet osveži priklopljeno datoteko, storitev jo prebere, pod se ne zažene
  znova in različica storitve ostane ista. Ročna sprememba v gruči ne obstane, ker jo Argo CD razveljavi.
- **Zastavice funkcij.** Funkcijo, ki povzroča težave, izklopimo, ne da bi se vrnili na starejšo različico. payments vpraša, ali
  sme v tej organizaciji začeti nov polog ali izplačilo; vpraša prek OpenFeature, odgovor pa izračuna v svojem procesu iz
  datoteke v zapisu flagd, zato nobena zahteva ni odvisna od dodatne storitve. V `deployments` je izklop ena vrstica:

  ```yaml
  services:
    payments:
      flags:
        deposits: off                                                      # za vse
        withdrawals: { offFor: [0193f1c2-7a4e-7c3b-9d51-2f6a8b0c4e11] }    # samo za te organizacije
  ```

  Nov polog potem dobi `503` s kodo `deposits_paused` in `Retry-After`; že začeti pologi in izplačila se dokončajo. Vsaka
  zastavica ima vrsto (`ops`, `release`, `experiment` ali `permission`) in lastnika, začasna pa še datum, do katerega mora iz
  kode. Preverjanje v `deployments` zavrne zastavico brez lastnika ali po izteku datuma in ob vsaki spremembi preizkusi, da izklop
  res pride do datoteke, ki jo bere payments.
- **Skrivnosti.** Workflow `cluster` ob vklopu gruče organizacijsko skrivnost `PAYMENTS_ENV` (vrstice
  `KLJUČ=vrednost`) zapiše v Secret `payments-env`. Skrivnosti vidi samo repozitorij `deployments`, ne repozitoriji
  storitev. Ko se katera spremeni, isti workflow z izbiro `secrets` zapiše nove vrednosti, znova zažene samo storitve,
  pri katerih so drugačne, in počaka, da spet odgovarjajo. Primerja zgoščene vrednosti; nobene vrednosti ne izpiše.
- **Skrivnosti storitev kot datoteke.** Vseh sedem mikrostoritev in payment-provider Secret priklopi kot mapo
  `/run/secrets/app`, ena datoteka na ključ, samo za branje uporabniku storitve. Pot pove `SECRETS_DIR`, ki jo nastavi
  chart. Skrivnosti tako niso v okolju procesa, kjer bi jih podedoval vsak podproces. Storitev jih prebere enkrat ob
  zagonu z istim modulom (`src/secret-files.ts`); vrednost iz datoteke prevlada nad okoljem, na razvojnem računalniku pa
  zadošča okolje. Brez Secreta se ne zažene in pove, katera nastavitev manjka.
- **Vrednosti, prebrane samo enkrat.** Keycloak skrivnosti odjemalcev, pošto, odjemalca Google in gesla skrbnikov
  prebere ob prvem uvozu realma, PostgreSQL geslo glavnega uporabnika pa ob prvem zagonu na praznem disku. Pozneje jih
  je treba najprej zamenjati v njiju; workflow na to opozori, ko se katera od njih spremeni.
- **Spletni vmesnik** pred zagonom prebere `/config.json`, ki ga nginx streže ob datotekah aplikacije; ista slika
  tako teče z vsakim izdajateljem žetonov.
- **Meje vrednosti** so v kodi in v `values.schema.json` charta enake, zato napačno vrednost zavrne že `helm`.
- **Javni naslovi iz cevovoda.** Vrednosti, ki so odvisne od javnega gostitelja (izdajatelj žetonov `AUTH_ISSUER` v
  tenants, payments, audit, markets, trading in market-data, strani za vrnitev s plačila v payments, Keycloakova
  `KC_HOSTNAME` in `CHANCE_WEB_URL`), so v `values-prod.yaml` namenoma prazne. Cevovod jih ob izdaji izpolni iz
  organizacijske spremenljivke `PUBLIC_HOST` in zapiše v datoteko z različico: `ci-cd.yml` storitve jih našteje kot predloge
  (`env.AUTH_ISSUER=https://{host}/realms/chance`). Pull request z njimi preveri tudi produkcijske vrednosti charta,
  kjer spremenljivka ni vidna, pa z nadomestnim gostiteljem `public-host.invalid`. Različica brez njih se ne zažene,
  namesto da bi vsak žeton zavrnila z 401 ali izdajala žetone in preusmeritve za localhost. Prehod iz iste
  spremenljivke dobi `hostname` (poslušalec, poti, certifikat in izdajatelj žetonov).
- **Račun Let's Encrypt nima kontaktnega naslova.** Naslov ni obvezen, izdana različica pa je javna, zato bi bil
  osebni podatek viden vsem.
- **Skrivnosti prehoda kot datoteke.** oauth2-proxy Secret `gateway-env` priklopi kot datoteke v `/run/secrets/app`
  (ena na ključ, samo za branje), njegova ConfigMap pa navede le poti (`OAUTH2_PROXY_CLIENT_SECRET_FILE`,
  `OAUTH2_PROXY_COOKIE_SECRET_FILE`). Skrivnosti tako niso v okolju procesa, kjer bi jih pokazal `kubectl describe`
  in podedovali podprocesi. Brez Secreta pod čaka, namesto da bi se zagnal brez skrivnosti.
- **Geslo Grafane iz datoteke.** Workflow `cluster` iz organizacijske skrivnosti `OBSERVABILITY_ENV` naredi Secret
  `observability-env`. Grafana ime in geslo skrbnika bere iz priklopljenih datotek (`$__file{...}`), zato gesla ni v
  nobeni datoteki z vrednostmi in ne v okolju procesa.
- **Ena nastavitev za tok in izhodno tabelo.** `STREAM_MAX_AGE_DAYS` (privzeto 30 dni) je hkrati starost, do katere
  tok obdrži sporočilo, in čas, ko izhodna tabela obdrži objavljeno vrstico. Storitev tok nastavi ob povezavi, zato
  spremenjeno vrednost prevzame tudi obstoječi tok. Vse storitve, ki objavljajo, imajo isto vrednost, zato storitev,
  nameščena pozneje, še najde starejše dogodke, predvsem `TenantCreated`.
- **Velikost toka.** `STREAM_MAX_MIB` je prostor, ki ga posrednik rezervira za tok storitve (tenants 128 MiB, payments 192 MiB).
  Vsi tokovi morajo skupaj v njegovih 1024 MiB ([18](18-event-streaming.md)).
- **Meje odpornosti so nastavitve.** Število hkratnih klicev, poskusi, premori in odklopnik (`OUTGOING_*`), hkratne
  zahteve (`MAX_REQUESTS_IN_FLIGHT`) in čas poizvedbe (`DATABASE_STATEMENT_TIMEOUT_MS`) so v vrednostih charta; storitev
  jih ob zagonu preveri in se z vrednostjo zunaj meja ne zažene ([13](13-izolacija-in-toleranca-napak.md)).
- **Časovne omejitve klicev so nastavitve.** tenants ima `KEYCLOAK_TIMEOUT_MS` in `MARKETS_TIMEOUT_MS`, payments
  `PROVIDER_TIMEOUT_MS`, `TRADING_TIMEOUT_MS`, `KEYCLOAK_TIMEOUT_MS` in `EXCHANGE_RATE_TIMEOUT_MS` (privzeto 3 s, od 100 ms do 60 s) za
  en poskus klica. `MARKETS_TIMEOUT_MS` velja samo
  za vprašanje storitvi markets; žeton storitve zanj tenants dobi prej, pod `KEYCLOAK_TIMEOUT_MS`. Vrata metrik `METRICS_PORT`
  (privzeto 9464) ne smejo biti enaka vratom API-ja; chart se z enakimi vrati ne izriše.

## Analiza

- **Okoljske spremenljivke se preberejo samo ob zagonu.** Zahteva pravi, da se konfiguracija spremeni brez ponovne
  namestitve. Za nastavitve, ki jih med delovanjem res spreminjamo (stopnja beleženja, prikaz napake izplačila,
  parametri bota), zato uporabimo nadzorovano datoteko iz ConfigMap. Ostale nastavitve se ne spreminjajo med
  delovanjem in ponovni zagon poda je zanje varnejši (vse se prebere enkrat in preveri skupaj).
- **Datoteka iz ConfigMap namesto konfiguracijskega strežnika.** Strežnik (na primer etcd ali Consul) bi bil še ena
  komponenta, ki mora teči, in še ena točka odpovedi. ConfigMap Kubernetes že ima, sprememba pa gre skozi Git in Argo CD
  kot vse ostalo. Cena: sprememba je pull request, ne en sam ukaz, zato pa ostane zapisano, kdo jo je naredil in kdaj.
- **Zastavice brez svojega strežnika.** Strežnik zastavic (na primer Unleash) bi omogočil spremembo s klikom, bil pa bi še ena
  komponenta, od katere bi bilo odvisno vsako plačilo. Datoteka v ConfigMap uporabi pot, ki jo storitev že ima, sprememba je
  zapisana v Gitu, vmesnik OpenFeature pa ostane isti, če bi strežnik kdaj potrebovali.
- **Skrivnosti ločeno.** Skrivnosti niso v vrednostih charta (javni repozitorij) in ne v stanju Terraforma; workflow
  `cluster` vsako vrednost zamaskira v svojem dnevniku. Kubernetes Secret je le kodiran, ne šifriran; varnejša
  nadgradnja je Azure Key Vault prek identitete delovne obremenitve.
- **Keycloak skrivnosti obdrži v okolju** (`envFrom`), čeprav vse mikrostoritve, oauth2-proxy, PostgreSQL in Grafana
  svoje skrivnosti berejo iz datotek. Njegove možnosti (`KC_DB_PASSWORD`, `KC_BOOTSTRAP_ADMIN_PASSWORD`) nimajo oblike
  `*_FILE`, uvoz realma pa označbe `${...}` napolni samo iz okolja. Vstopni skript, ki bi datoteke prebral in izvozil,
  bi vrednosti vrnil v okolje strežnika in ne bi pridobil ničesar. Keycloakov trezor datotek bi lahko hranil geslo pošte
  in skrivnost Googla, ne pa možnosti in označb uvoza, zato bi skrivnosti razdelil na dva načina.
- **Javni naslov kot spremenljivka organizacije** namesto zapisa v `values-prod.yaml`: naslov se zamenja na enem
  mestu za vse storitve, pull request pa vseeno preveri izrisane vrednosti. Cena: produkcijske vrednosti v repozitoriju
  storitve niso popolne; popolne so šele z datoteko z različico v `deployments`, nov naslov pa pride v gručo z naslednjo
  izdajo storitve.
- **Preveri vse, ustavi takoj.** Storitev z napačno nastavitvijo se ne zažene, namesto da bi delovala napol (na primer
  vsak žeton zavrnila z 401). Sonda zagona tako pokaže napako ob namestitvi, stari pod streže naprej, workflow
  `rollout` pa vrne prejšnjo različico ([6](06-cevovod-ci-cd.md)).

## Dokazi

- Tabele nastavitev: [tenants](https://github.com/RSO-ekipa10/tenants#configuration),
  [payments](https://github.com/RSO-ekipa10/payments#configuration),
  [audit](https://github.com/RSO-ekipa10/audit#configuration),
  [identity](https://github.com/RSO-ekipa10/identity#configuration),
  [trading](https://github.com/RSO-ekipa10/trading#configuration),
  [market-maker](https://github.com/RSO-ekipa10/market-maker#configuration),
  [markets](https://github.com/RSO-ekipa10/markets#configuration),
  [market-data](https://github.com/RSO-ekipa10/market-data#configuration).
- Testi modula konfiguracije in nadzornika datoteke izvajanja (z lažno uro); branje skrivnosti iz datotek preveri
  `tests/secret-files.test.ts`, na primer v markets, trading in market-data.
- Lokalni Kubernetes z Argo CD: stopnja beleženja in prikaz napake izplačila storitve payments sta bila
  spremenjena prek `apps/values.yaml`. ConfigMap je dobila novi vrednosti, storitev ju je prevzela med delovanjem
  (zapis `The runtime configuration changed` v dnevniku), pod je ostal isti, brez ponovnega zagona. Sprememba skrivnosti
  je znova zagnala samo storitev, ki ji pripada.
- AKS: workflow `cluster` je ob [prvi namestitvi](https://github.com/RSO-ekipa10/deployments/actions/runs/51820647735) iz
  organizacijskih skrivnosti naredil dvanajst objektov Secret v 31 sekundah; v dnevniku so samo njihova imena. Storitve so se
  z njimi in z javnimi naslovi iz cevovoda zagnale in prestale preizkus.
- **Izklop funkcije v AKS**, 26. 12. 2026. Program je kot navaden uporabnik vsakih deset sekund začel nov polog.

  | Dogodek | Čas |
  |---|---|
  | [pull request](https://github.com/RSO-ekipa10/deployments/pull/10) s `deposits: off` združen | 11.55.54 |
  | nov polog prvič dobi `503 deposits_paused` in `Retry-After: 300` | 11.56.47, po 53 s |
  | [pull request](https://github.com/RSO-ekipa10/deployments/pull/11), ki vrstico odstrani, združen | 12.05.31 |
  | nov polog spet uspe | 12.06.18, po 47 s |

  Vmes so izplačila delovala, ponovljena zahteva za polog, začet pred izklopom, pa je dobila isti odgovor kot prej. Pod storitve
  payments se ni znova zagnal. Poskus je pokazal tudi napako: preverjanje v `deployments` je prvi pull request zavrnilo, ker je
  njegov test predvideval, da ni izklopljeno še nič. Ob pravi napaki bi izklop odkrili kot neuporaben šele takrat.

  ![Denarnica med izklopom pologov](slike/pologi-ustavljeni.png)
- **Ključ izvajanja brez ponovnega zagona v AKS**, 26. 12. 2026. `runtime.FORCE_PAYOUT_FAILURE` storitve payments smo
  spremenili prek `apps/values.yaml` in nato nazaj:

  | Dogodek | Čas |
  |---|---|
  | [pull request](https://github.com/RSO-ekipa10/deployments/pull/21) z vrednostjo `"true"` združen | 19.49.00 |
  | payments v dnevnik zapiše `The runtime configuration changed` | 19.49.46, po 46 s |
  | [pull request](https://github.com/RSO-ekipa10/deployments/pull/22), ki vrednost odstrani, združen | 20.07.14 |
  | payments prevzame prejšnjo vrednost | 20.07.56, po 42 s |

  Pod je ves čas isti. Kaj se je vmes dogajalo z dvigi, je v poglavju [13](13-izolacija-in-toleranca-napak.md#dokazi).
- **Raven dnevnika brez ponovnega zagona v AKS**, 28. 12. 2026. tenants in payments sta nekaj minut pisala samo opozorila, brez vrstic
  o zahtevah:

  | Dogodek | Čas |
  |---|---|
  | [pull request](https://github.com/RSO-ekipa10/deployments/pull/26) z `runtime.LOG_LEVEL: warn` združen | 9.58.37 |
  | payments in tenants prevzameta novo raven | 10.01.15 in 10.01.25 |
  | [pull request](https://github.com/RSO-ekipa10/deployments/pull/27), ki vrednost odstrani, združen | 10.05.14 |
  | vrstice o zahtevah so spet v dnevniku | 10.07.38 |

  Poda sta ves čas ista. Traja dlje kot 26. 12., ker gre pri storitvah s poskusnim podom tudi sprememba nastavitve najprej skozenj.
- **Zamenjava skrivnosti v AKS**, 28. 12. 2026. Skrivnost, s katero ponudnik podpisuje webhooke in payments podpis preveri, je dobila novo
  vrednost v obeh organizacijskih skrivnostih GitHub, workflow `cluster` z akcijo `secrets` pa jo je v 55 s prinesel v gručo.
  Znova sta se zagnala samo payments in payment-provider. Trije uporabniki so aplikacijo medtem uporabljali naprej:

  | Dejanje | Izid |
  |---|---|
  | stran, trgi, cene, nakup, portfelj, revizijska sled | vseh 82 krogov uspešnih |
  | začetek pologa | približno 8 s `503 provider_unavailable`, sicer uspešen |
  | plačilo pologa v brskalniku | 61 od 62 uspešnih |
  | dvig | 81 izplačanih, 1 povrnjen |

  Eno plačilo in eno izplačilo sta se izgubila s ponudnikom, ki svoje stanje hrani v pomnilniku ([9](09-zunanji-api.md)). Krediti dviga so
  se s kompenzacijo vrnili.
- **Nova funkcija najprej za eno organizacijo**, AKS, 26. 12. 2026. Pridružitev prek deljene povezave je bila v gruči, a izklopljena.
  Uporabnica brez organizacije se je poskušala pridružiti prvi organizaciji, trgovec pa drugi:

  | Dogodek | Čas | Prva organizacija | Druga organizacija |
  |---|---|---|---|
  | pred izdajo | 15.55.24 | `403 share_links_not_enabled` | `403 share_links_not_enabled` |
  | [vključena za prvo](https://github.com/RSO-ekipa10/deployments/pull/15), združeno 15.56.12 | 15.56.51, po 39 s | pridružena | `403` |
  | [vključena za vse](https://github.com/RSO-ekipa10/deployments/pull/16), združeno 16.04.18 | 16.05.36, po 78 s | | pridružen |

  Kdor je bil član že prej, je prek povezave prišel noter ves čas. Različica storitve je bila vso pot ista, spremenila se je ena vrstica.
- identity: testi poženejo `docker-entrypoint.sh` z nastavitvami, ki jih mora zavrniti (manjkajoča nastavitev,
  nastavitve pošte, ki bi odpovedale ob prvem sporočilu, naslov skrbnika platforme, ki ni naslov, njegovo uporabniško
  ime z `@`, manjkajoč odjemalec Google). Isto ime zavrne že shema vrednosti charta.

## Omejitve in naslednji koraki

- Branje ključev storitve markets preverjajo testi (`tests/adapters/runtime-config.test.ts`, `tests/config.test.ts`),
  spremembe med delovanjem v gruči pa še nismo naredili.
