# 20. Zbiranje metrik

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 6 | ◐ metrike v štirih storitvah, Keycloaku, prehodu in posredniku, optimizacija še ne |

## Zahteva

Implementirajte sistem za zbiranje metrik delovanja aplikacije.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Prometheus, Grafana ali podobno | ✓ | Prometheus in Grafana, repozitorij [observability](https://github.com/RSO-ekipa10/observability) |
| Ključne metrike (odzivnost, obremenitev) | ◐ | RED v tenants, payments, payment-provider in audit, bazen povezav, Keycloak, prehod Traefik, zaostanek potrošnikov v NATS; markets, trading, market-data in market-maker še brez `/metrics` |
| Uporaba metrik za optimizacijo | ○ | postopek je opisan, meritev po prvi namestitvi |

## Kaj smo naredili

En strežnik Prometheus zbira metrike podov, Grafana jih prikaže na treh nadzornih ploščah: pregled RED (rate,
errors, duration) vseh storitev, RED ene storitve in dnevniki. Opozorilo se sproži, ko storitev dve minuti vrača več
kot 5 % napak 5xx.

Storitve tenants, payments, payment-provider in audit štejejo in merijo vsako zahtevo, na katero odgovorijo, z istim
modulom (`src/adapters/metrics/metrics.ts`, prom-client 15), zato so imena, oznake in vrata povsod enaka in ena
nadzorna plošča bere vse. Keycloak, prehod Traefik in posrednik NATS izpostavijo svoje metrike.

## Kako deluje

**Metrike storitev.**

| Niz | Vrsta | Oznake | Kje |
|---|---|---|---|
| `http_requests_total` | števec | `method`, `route`, `status_code`, `tenant` | vse štiri |
| `http_request_duration_seconds` | histogram, privzeti razredi prom-client (5 ms do 10 s) | iste | vse štiri |
| `db_pool_connections` | merilnik | `state`: `total` ali `idle` | tenants, payments, audit |
| `db_pool_waiting_clients` | merilnik | brez | tenants, payments, audit |
| `tenants_created_total`, `tenant_creation_refused_total` | števca | `reason` pri zavrnitvah | tenants |
| `process_*`, `nodejs_*` | privzete metrike procesa | | vse štiri |

- **Lastna vrata.** `GET /metrics` streže ločen poslušalec na vratih `METRICS_PORT` (privzeto 9464), ki na vse druge
  poti odgovori `404`. Vrata API-ja `/metrics` nikoli ne strežejo, zato ga prehod ne more usmeriti navzven.
- **Oznake z omejenim številom vrednosti.** `route` je predloga poti (`/v1/tenants/:id/members`) ali `unmatched` za
  pot, ki je ne pozna nobena pot storitve; id ali URL nikoli ne postane vrednost oznake. `tenant` je najemnik iz
  žetona, ki ga je storitev preverila, sicer `none`: brez žetona, z zavrnjenim žetonom, za webhook ponudnika (njegov
  dokaz je podpis, ne žeton) in vedno v payment-provider, kjer ključ API predstavlja eno trgovino. Iz glave ali telesa
  se nikoli ne bere.
- **Napake in trajanje.** Napake so vrednosti `status_code` od 400 naprej. Trajanje teče od prihoda zahteve do konca
  odgovora, skupaj s preverjanjem žetona.
- **Bazen povezav** se prebere ob vsakem zajemu. Čakajoči odjemalci nad 0 pomenijo, da zahteve čakajo na povezavo:
  bazen (5 povezav na pod) je ozko grlo ali pa povezave držimo predolgo.
- **Ustvarjanje organizacij.** tenants šteje ustvarjene organizacije in zavrnitve po razlogu (nepotrjen naslov,
  ustavljeno ustvarjanje, preveč v zadnji uri, preveč na uporabnika, zasedeno ime). Vsak razlog obstaja od začetka z
  vrednostjo 0, zato je hitrost zavrnitev definirana pred prvo zavrnitvijo.
- **Keycloak** streže `/metrics` na vratih za upravljanje 9000, ob sondah zdravja, s svojimi imeni (Micrometer, na
  primer `http_server_requests_seconds`) in s histogrami trajanja zahtev. Vrata HTTP 8080 na `/metrics` odgovorijo
  `404`.
- **Traefik** streže svoje nize (`traefik_*`: po vstopni točki, po storitvi v ozadju, proces) na lastni vstopni točki
  `metrics`, vrata 9464 kot pri storitvah. Vstopna točka ni `web` ne `websecure` in je ni v Service LoadBalancer.
  Zajemi ne gredo v dnevnik dostopa in v števce vstopne točke, sicer bi šteli kot promet. Anotacije za odkrivanje na
  pod zapiše uradni chart Traefika iz te vstopne točke, zato jih vrednosti ne ponovijo.
- **NATS** metrike daje uradni izvoznik (`prometheus-nats-exporter`) v istem podu kot strežnik, na vratih 7777:
  `nats_consumer_num_pending` (zaostanek potrošnika), `nats_consumer_num_ack_pending`,
  `nats_consumer_num_redelivered` ter zasedenost diska tokov. Ko strežnik ne teče, izvoznik še odgovarja z zadnjimi
  vrednostmi, zato mora opozorilo poleg `up == 0` preveriti tudi, ali nizi tokov manjkajo. Teh metrik v gruči še nismo
  zbirali.
- **Odkrivanje.** Prometheus zajame vsak pod z anotacijami `prometheus.io/scrape`, `prometheus.io/port` in
  `prometheus.io/path`; ničesar ni treba registrirati, oznaka `service` je ime charta. V chartu storitve vrednost
  `metrics.port` postane `METRICS_PORT`, vrata zabojnika `metrics` in anotacija. Service teh vrat nima, izris pa se
  ustavi, če so enaka vratom API-ja. NetworkPolicy do njih spusti samo imenski prostor `monitoring`.

## Analiza

- **RED za storitve.** Število zahtev, delež napak in trajanje so tri vprašanja, ki jih postavimo vsaki storitvi pri
  napaki: ali dobi promet, ali odgovarja pravilno, ali odgovarja dovolj hitro. Histogram trajanja omogoča percentile
  (p95, p99), ki pokažejo počasne zahteve, ki jih povprečje skrije.
- **Ločena vrata namesto poti na vratih API-ja.** Prehod usmerja po predponi poti, zato bi bila pot `/metrics` na
  vratih API-ja od javnosti oddaljena eno napako v tabeli poti. Vrata, ki jih Service ne izpostavi, so zunaj gruče
  nedosegljiva ne glede na pravila prehoda. Cena: še ena vrata in pravilo NetworkPolicy v vsakem chartu; dve
  storitvi, zagnani na enem računalniku, potrebujeta različni vrati.
- **Merilniki bazena ob RED.** RED pove, da je storitev počasna, ne pa zakaj. Čakajoči odjemalci bazena ločijo
  čakanje na povezavo od počasne poizvedbe in povedo, ali pomaga večji bazen.
- **Isti modul v vsakem repozitoriju** namesto skupne knjižnice: storitve ostanejo neodvisne, testi vsake storitve pa
  preverijo imena in oznake. Cena: popravek modula je treba prenesti v vse repozitorije.
- **Keycloakove in Traefikove metrike take, kot so.** Oba jih imata vgrajene, zato ju ni treba ovijati. Cena: imena so
  druga, zato ju plošči RED storitev ne pokažeta. Od Traefika vzamemo le vrata in odkrivanje po dogovoru platforme.
- **En strežnik Prometheus** brez operatorja (Prometheus Operator) in brez dolgoročne hrambe: zadošča za eno gručo in
  porabi manj pomnilnika. Cena: brez visoke razpoložljivosti nadzora.
- **Optimizacija.** Postopek: obremenitev z orodjem k6 pred in po spremembi (na primer 20 zahtev na sekundo, 10 minut,
  dva najemnika), na nadzorni plošči najpočasnejša pot z dovolj prometa (p95), v dnevnikih iste zahteve, kje gre čas
  (ponovljene poizvedbe, manjkajoč indeks, klic v zanki), ena sprememba, ponovna meritev pod enako obremenitvijo.

## Dokazi

- V tenants, payments, payment-provider in audit: `tests/adapters/metrics.test.ts` (modul), `tests/web/metrics.test.ts`
  (oznake na pravih zahtevah), `tests/web/metrics-wiring.test.ts` (vrstice v `src/main.ts`, ki so zunaj pokritosti) in
  `tests/chart.test.ts` (anotacije, ime vrat in pravilo NetworkPolicy, brez katerih bi chart še vedno šel skozi
  `helm lint`, Prometheus pa bi nehal zajemati). V tenants še `tests/web/tenant-creation-metrics.test.ts`.
- Merilniki bazena na pravem PostgreSQL z bazenom ene povezave: povezava zasedena, čakanje nanjo, spet prosta
  (integracijski testi tenants, payments in audit).
- identity: integracijski test na pravem Keycloaku preveri metrike s histogrami na vratih za upravljanje in nikjer
  drugje; `tests/realm.test.ts` preveri, da so vgrajene v sliko, da ima pod anotacije, da jih NetworkPolicy spusti iz
  `monitoring` in da jih Service nima.
- gateway: test odstopanj (`tests/drift/chart-and-local.test.ts`) preveri vstopno točko `metrics` na vratih 9464, ki je
  LoadBalancer ne izpostavi in ki ne šteje lastnih zajemov, in da vrednosti ne ponovijo anotacij za odkrivanje.

## Omejitve in naslednji koraki

1. `/metrics` v markets, trading, market-data in market-maker.
2. Plošča za Keycloak, Traefik, NATS, bazen povezav in ustvarjanje organizacij ter opozorilo na zaostanek potrošnikov: plošči RED bereta samo
   `http_requests_total` in `http_request_duration_seconds`.
3. audit šteje samo zahteve API-ja, ne dogodkov, ki jih zapiše.
4. Namestitev v gručo, obremenitev in izvedba optimizacije z rezultati pred in po njej (p95, p99, delež napak).
5. Podov Traefika ne izbere nobena NetworkPolicy, zato do vrat 9464 pride vsak pod v gruči. Politika zanje bi morala
   spustiti `web` in `websecure` od povsod in 9464 iz `monitoring`.
