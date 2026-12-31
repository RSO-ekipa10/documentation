# Priloga B: nastavitve vseh storitev

Vse nastavitve na enem mestu, z namenom in privzeto vrednostjo. Kako pridejo do storitve in kako se spremenijo, je v poglavju
[14. Upravljanje s konfiguracijo](14-upravljanje-s-konfiguracijo.md); dovoljene meje in podrobnosti so v README vsake storitve.

**Vrsta** pove, od kod vrednost pride in kdaj velja:

| Vrsta | Vir | Sprememba |
|---|---|---|
| okolje | ConfigMap iz vrednosti charta | nov pod |
| skrivnost | datoteka iz Secreta | nov pod |
| izvajanje | nadzorovana datoteka | v nekaj sekundah, brez novega poda |

"Obvezna" pomeni, da se storitev brez nje ne zažene. Lokalno (`APP_ENV=local`) sme večina obveznih manjkati, storitev takrat
uporabi nadomestek v pomnilniku. Samo za lokalni zagon so še `LOCAL_TENANT_IDS` (payments), `FAKE_FUNDING_MODE` (markets) in
`SEED_CREDITS` (trading).

## Skupne nastavitve

| Nastavitev | Privzeto | Vrsta | Pomen | Storitve |
|---|---|---|---|---|
| `APP_ENV` | `production` | okolje | `local` dovoli lokalne nadomestke | vse |
| `PORT` | 8080 | okolje | vrata HTTP | vse |
| `METRICS_PORT` | 9464 | okolje | ločena vrata za `/metrics` | vse |
| `LOG_LEVEL` | `info` | izvajanje | podrobnost dnevnika | vse |
| `SECRETS_DIR` | brez | okolje | mapa s skrivnostmi, ena datoteka na ključ | vse |
| `SHUTDOWN_DELAY_MS` | 5000; market-maker 0 | okolje | kako dolgo po SIGTERM še streže, ko ni več pripravljena | vse |
| `SERVICE_VERSION` | `unknown` | okolje, vgrajena v sliko | različica v sledeh, v prvih štirih tudi v dnevniku in metrikah, v market-maker v metrikah | tenants, payments, audit, payment-provider, markets, trading, market-data, market-maker |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | brez, sledi se ne pošiljajo | okolje | kam gredo sledi | iste |
| `DATABASE_URL` | obvezna | skrivnost | povezava do lastne baze | tenants, payments, audit, markets, trading, market-data |
| `DATABASE_POOL_MAX` | 5; trading v produkciji, markets in market-data 4 | okolje | največ povezav do baze na pod | iste |
| `DATABASE_STATEMENT_TIMEOUT_MS` | 5000 | okolje | najdaljši stavek v bazi | tenants, payments, audit |
| `NATS_URL` | obvezna | okolje | posrednik sporočil | vse razen payment-provider |
| `STREAM_MAX_AGE_DAYS` | 30 | okolje | kako dolgo tok in izhodna tabela hranita dogodke | tenants, payments, audit, markets, trading |
| `STREAM_MAX_MIB` | tenants 128, payments 192 | okolje | prostor, ki ga posrednik rezervira za tok storitve | tenants, payments |
| `OUTBOX_POLL_MS` | 300 | okolje | premor prenosnika pri prazni izhodni tabeli | tenants, payments, markets, trading |
| `AUTH_JWKS_URL`, `AUTH_ISSUER`, `AUTH_AUDIENCE` | obvezne | okolje | ključi, izdajatelj in prejemnik žetonov | tenants, payments, audit, markets, trading, market-data |
| `AUTH_ROLES_CLAIM`, `AUTH_TENANT_CLAIM` | `realm_access.roles`, `organization` | okolje | kje v žetonu sta vloga na platformi in organizacija | iste |
| `RUNTIME_CONFIG_POLL_MS` | 10 000 | okolje | kako pogosto se datoteka izvajanja prebere znova | tenants, payments, audit, payment-provider, markets, trading, market-data, market-maker |
| `RUNTIME_CONFIG_DIR` | brez | okolje | mapa z datoteko izvajanja in zastavicami | tenants, payments, audit, payment-provider |
| `RUNTIME_CONFIG_FILE` | brez | okolje | datoteka izvajanja | markets, trading, market-data, market-maker |
| `MAX_REQUESTS_IN_FLIGHT` | 100 | okolje | zahtev hkrati; naslednja dobi `503` | tenants, payments, audit, payment-provider |
| `MAX_REQUESTS_IN_FLIGHT_PER_TENANT` | polovica prejšnje | okolje | koliko od teh sme biti ene organizacije; naslednja dobi `429` | tenants, payments, audit |
| `MAX_EVENT_LOOP_DELAY_MS` | 500 | okolje | zamik zanke dogodkov, nad katerim zahteve zavrača | tenants, payments, audit, payment-provider |

Klici drugih storitev v tenants in payments imajo iste meje:

| Nastavitev | Privzeto | Pomen |
|---|---|---|
| `OUTGOING_CONCURRENCY` | tenants 10, payments 20 | klicev iste odvisnosti hkrati |
| `OUTGOING_CONCURRENCY_PER_TENANT` | polovica prejšnje | koliko od teh sme imeti ena organizacija (samo payments) |
| `OUTGOING_ATTEMPTS` | 3 | poskusov na klic, s prvim |
| `OUTGOING_RETRY_INITIAL_MS`, `OUTGOING_RETRY_MAX_MS` | 250, 2000 | prvi in najdaljši premor med poskusi |
| `OUTGOING_BUDGET_MS` | 6000 | do kdaj po začetku se sme začeti nov poskus |
| `OUTGOING_CIRCUIT_OPEN_MS` | 10 000 | kako dolgo odprt odklopnik zavrača klice |

## tenants

| Nastavitev | Privzeto | Vrsta | Pomen |
|---|---|---|---|
| `TENANTS_PER_USER_MAX` | 3 | okolje | organizacij na uporabnika |
| `TENANT_CREATIONS_PER_HOUR_MAX` | 20 | okolje | novih organizacij na uro na vsej platformi |
| `TENANT_CREATION` | `open` | okolje | `closed` ustavi ustvarjanje |
| `INVITES_PER_HOUR_MAX` | 100 | okolje | vabil na uro v eni organizaciji |
| `ROLE_CHANGES_PER_DAY_MAX` | 100 | okolje | sprememb vlog v 24 urah v eni organizaciji; odvzem vloge ni nikoli zavrnjen |
| `IDENTITY_SYNC_POLL_MS` | 500 | okolje | premor usklajevanja s Keycloakom |
| `KEYCLOAK_URL`, `KEYCLOAK_REALM`, `KEYCLOAK_CLIENT_ID` | obvezne | okolje | Keycloak in odjemalec za Admin API |
| `KEYCLOAK_CLIENT_SECRET` | obvezna | skrivnost | skrivnost tega odjemalca |
| `KEYCLOAK_TIMEOUT_MS`, `MARKETS_TIMEOUT_MS` | 3000 | okolje | čas za en poskus klica |
| `MARKETS_BASE_URL`, `MARKETS_ADMISSION_CLIENT_ID` | obvezni | okolje | markets, ki potrdi povezavo za deljenje |
| `MARKETS_ADMISSION_CLIENT_SECRET` | obvezna | skrivnost | skrivnost odjemalca za ta klic |
| zastavica `share-links` | izključena; v AKS vključena | izvajanje | pridružitev prek povezave |

## payments

| Nastavitev | Privzeto | Vrsta | Pomen |
|---|---|---|---|
| `PROVIDER_BASE_URL` | obvezna | okolje | plačilni ponudnik |
| `PROVIDER_API_KEY`, `WEBHOOK_SECRET` | obvezni | skrivnost | ključ trgovca in skrivnost za podpis webhookov |
| `TRADING_DEBIT_TRANSPORT` | `grpc` | okolje | bremenitev prek `grpc` ali `rest` |
| `TRADING_GRPC_URL`, `TRADING_BASE_URL` | po izbranem načinu | okolje | naslov storitve trading |
| `KEYCLOAK_TOKEN_URL` | obvezna | okolje | kje payments dobi žeton storitve za klic v trading |
| `KEYCLOAK_CLIENT_ID` | `payments` | okolje | odjemalec za ta žeton |
| `KEYCLOAK_CLIENT_SECRET` | obvezna | skrivnost | skrivnost tega odjemalca |
| `EXCHANGE_RATE_API_KEY` | brez | skrivnost | ključ za menjalne tečaje; brez njega jih payments ne bere |
| `EXCHANGE_RATE_API_URL` | `https://v6.exchangerate-api.com` | okolje | storitev z menjalnimi tečaji, samo HTTPS |
| `PROVIDER_TIMEOUT_MS`, `TRADING_TIMEOUT_MS`, `KEYCLOAK_TIMEOUT_MS`, `EXCHANGE_RATE_TIMEOUT_MS` | 3000 | okolje | čas za en poskus klica |
| `DEPOSIT_SUCCESS_URL`, `DEPOSIT_CANCEL_URL` | obvezni | okolje | kam plačilna stran vrne kupca |
| `MAX_OPEN_DEPOSITS_PER_USER`, `MAX_OPEN_DEPOSITS_PER_TENANT` | 5, 200 | okolje | koliko neplačanih pologov hkrati |
| `MAX_PER_DAY_PER_USER`, `MAX_PER_DAY_PER_TENANT` | 50, 500 | okolje | koliko pologov in koliko dvigov v 24 urah |
| `JOB_POLL_MS` | 1000 | okolje | premor opravil v ozadju |
| `FORCE_PAYOUT_FAILURE` | `false` | izvajanje | izplačila namenoma spodletijo, za prikaz povračila |
| zastavici `deposits`, `withdrawals` | vključeni | izvajanje | novi pologi in dvigi, za vse ali po organizacijah |

## markets

| Nastavitev | Privzeto | Vrsta | Pomen |
|---|---|---|---|
| `MARKET_FUNDING_MIN`, `MARKET_FUNDING_MAX` | 100, 100 000 | izvajanje | meji financiranja trga v kreditih |
| `MARKETS_PER_DAY_MAX` | 50 | izvajanje | novih trgov organizacije v 24 urah |
| `SHARE_LINKS_PER_DAY_MAX` | 50 | izvajanje | novih povezav za deljenje ene osebe v 24 urah |
| `MARKET_MIN_LEAD_MS` | 300 000 | izvajanje | najmanj časa do zaprtja novega trga |
| `AUTO_CLOSE_ENABLED` | `true` | izvajanje | samodejno zapiranje; neveljavna vrednost ga izklopi |
| `AUTO_CLOSE_INTERVAL_MS` | 15 000 | izvajanje | premor med pregledi |
| `OPENING_RETRY_INTERVAL_MS` | 5000 | okolje | kako pogosto se pregledajo odpiranja v teku |
| `TRADING_URL` | obvezna | okolje | notranji API storitve trading |
| `KEYCLOAK_URL`, `KEYCLOAK_REALM`, `MARKETS_CLIENT_ID` | obvezni; `markets` | okolje | žeton storitve za klic v trading |
| `MARKETS_CLIENT_SECRET` | obvezna | skrivnost | skrivnost tega odjemalca |
| `FUNDING_TIMEOUT_MS`, `FUNDING_RETRIES` | 3000, 2 | okolje | čas in ponovitve klica za financiranje |
| `FUNDING_CIRCUIT_FAILURES`, `FUNDING_CIRCUIT_HALF_OPEN_MS` | 5, 10 000 | okolje | odklopnik tega klica |
| `INTERNAL_AUTH_AUDIENCE`, `INTERNAL_AUTH_CLIENT_CLAIM`, `INTERNAL_AUTH_TENANTS_CLIENT_ID` | `AUTH_AUDIENCE`, `azp`, `tenants-markets` | okolje | kdo sme klicati notranji API |

## trading

| Nastavitev | Privzeto | Vrsta | Pomen |
|---|---|---|---|
| `INTERNAL_PORT`, `GRPC_PORT` | 8081, 8082 | okolje | vrata notranjega API in bremenitve gRPC |
| `ORDERS_ENABLED` | `true` | izvajanje | `false` ustavi nakupe in prodaje |
| `ORDER_AMOUNT_MAX` | 100 000 | izvajanje | največji znesek naročila v kreditih |
| `USER_TRADES_PER_DAY_MAX`, `TENANT_TRADES_PER_DAY_MAX` | 300, 1000 | izvajanje | poslov uporabnika in organizacije v 24 urah |
| `MAX_OFFERS_PER_SIDE` | 10 | izvajanje | največ ponudb bota na strani trga |
| `INTERNAL_AUTH_AUDIENCE`, `INTERNAL_CLIENT_CLAIM` | `AUTH_AUDIENCE`, `azp` | okolje | preverjanje žetonov storitev |
| `MARKETS_CLIENT_ID`, `PAYMENTS_CLIENT_ID`, `MARKET_MAKER_CLIENT_ID` | ime storitve | okolje | katera storitev sme kateri notranji klic |

## market-data

| Nastavitev | Privzeto | Vrsta | Pomen |
|---|---|---|---|
| `HISTORY_ENABLED` | `true` | izvajanje | `false` ustavi zgodovino cen |
| `HISTORY_MAX_POINTS` | 1000 | izvajanje | največ intervalov v eni zahtevi |
| `GRAPHQL_INTROSPECTION` | `false` | okolje | ali GraphQL pokaže svojo shemo |
| `GRAPHQL_MAX_DEPTH`, `GRAPHQL_MAX_COMPLEXITY` | 5, 5000 | okolje | najgloblja in najdražja dovoljena poizvedba |

## market-maker

| Nastavitev | Privzeto | Vrsta | Pomen |
|---|---|---|---|
| `QUOTING_ENABLED` | `true` | izvajanje | `false` ustavi bota; neveljavna vrednost prav tako |
| `SPREAD_MICRO` | 20 000 | izvajanje | razpon med ponudbama DA in NE, v milijoninkah kredita |
| `LEVELS` | 3 | izvajanje | ponudb na strani trga |
| `RECHECK_INTERVAL_MS` | 30 000 | izvajanje | premor med pregledi vseh odprtih trgov |
| `TRADING_URL`, `KEYCLOAK_URL`, `KEYCLOAK_REALM` | obvezne | okolje | trading in žeton zanj |
| `MARKET_MAKER_CLIENT_ID` | `market-maker` | okolje | odjemalec bota |
| `MARKET_MAKER_CLIENT_SECRET` | obvezna | skrivnost | skrivnost tega odjemalca |
| `TRADING_TIMEOUT_MS`, `TRADING_RETRIES` | 3000, 2 | okolje | čas poskusa in ponovitve branja; pisanje se ne ponavlja |
| `TRADING_CIRCUIT_FAILURES`, `TRADING_CIRCUIT_HALF_OPEN_MS` | 5, 10 000 | okolje | odklopnik klicev v trading |

## audit

| Nastavitev | Privzeto | Vrsta | Pomen |
|---|---|---|---|
| `VERIFY_MAX_ENTRIES` | 100 000 | okolje | največ vnosov, ki jih preveri ena zahteva za preverjanje verige |

## payment-provider

| Nastavitev | Privzeto | Vrsta | Pomen |
|---|---|---|---|
| `PROVIDER_API_KEY`, `WEBHOOK_SECRET` | obvezni | skrivnost | isti vrednosti kot v payments |
| `PUBLIC_BASE_URL` | obvezna | okolje | javni naslov plačilnih strani |
| `WEBHOOK_URL` | naslov storitve payments | okolje | kam gredo webhooki |
| `WEBHOOK_CONCURRENCY` | 5 | okolje | webhookov hkrati |
| `CHECKOUT_TTL_MINUTES` | 30 | okolje | kako dolgo velja plačilna stran |
| `PAYOUT_DELAY_MS` | 2000 | okolje | koliko traja izplačilo |
| `STORE_CAP` | 10 000 | okolje | največ sej in največ izplačil v pomnilniku |
| `STORE_KEEP_MINUTES` | 60 | okolje | kako dolgo zaključena seja ali izplačilo ne odstopi mesta novim |

## identity (Keycloak)

Samo nastavitvi za obremenitev; povezave, pošta in odjemalci so v README repozitorija.

| Nastavitev | V chartu | Vrsta | Pomen |
|---|---|---|---|
| `KC_DB_POOL_MAX_SIZE` | 15 | okolje | povezav do baze, manj kot 20, kolikor jih dovoli vloga `keycloak` |
| `KC_HTTP_POOL_MAX_THREADS` | 10 | okolje | zahtev hkrati, manj kot povezav |

## Spletni vmesnik

Datoteka `/config.json`, ki jo aplikacija prebere pred zagonom. Nobena vrednost ni skrivna.

| Nastavitev | Privzeto | Pomen |
|---|---|---|
| `issuer` | obvezna | Keycloakov realm, ki izda žetone |
| `clientId` | `web` | javni odjemalec aplikacije |
| `apiBase` | isti izvor | predpona poti API |
| `depositSuccessPath`, `depositCancelPath` | `/deposits/success`, `/deposits/cancelled` | strani po plačilu |
| `auditExportUrl` | brez, izvoz ni ponujen | naslov funkcije za izvoz |

## Funkcija audit-export

Nastavitve aplikacije v Azure Functions.

| Nastavitev | Privzeto | Pomen |
|---|---|---|
| `AUDIT_API_BASE_URL` | obvezna | javni naslov prehoda |
| `EXPORT_MAX_ROWS` | 50 000 | največ vrstic v datoteki |
| `EXPORT_PAGE_SIZE` | 500 | vnosov na stran |
| `EXPORT_CONCURRENCY` | 10 | izvozov hkrati na instanco |
| `EXPORT_DEADLINE_MS` | 180 000 | rok celega izvoza |
| `UPSTREAM_PAGE_TIMEOUT_MS`, `UPSTREAM_RETRIES` | 15 000, 2 | čas ene strani in ponovitve |
| `UPSTREAM_RETRY_BASE_MS`, `UPSTREAM_RETRY_MAX_MS` | 250, 10 000 | prvi in najdaljši premor |
| `UPSTREAM_BREAKER_THRESHOLD`, `UPSTREAM_BREAKER_RESET_MS` | 5, 30 000 | odklopnik |
| `AUTH_TENANT_CLAIM` | `organization` | organizacija v žetonu, samo za ime datoteke |
| `EXPORT_CSV_BOM` | `true` | oznaka UTF-8 na začetku datoteke CSV |
