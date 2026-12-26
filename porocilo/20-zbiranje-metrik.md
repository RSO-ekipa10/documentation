# 20. Zbiranje metrik

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 6 | ◐ metrike imajo vse storitve; v AKS jih še nihče ne zbira, optimizacije še ni |

## Zahteva

Implementirajte sistem za zbiranje metrik delovanja aplikacije.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Prometheus, Grafana ali podobno | ✓ | Prometheus in Grafana, repozitorij [observability](https://github.com/RSO-ekipa10/observability) |
| Ključne metrike (odzivnost, obremenitev) | ◐ | RED v vseh sedmih mikrostoritvah in payment-provider, bazen povezav, Keycloak, prehod Traefik, zaostanek potrošnikov v NATS; v AKS se še ne zbirajo |
| Uporaba metrik za optimizacijo | ○ | postopek je opisan, meritev po namestitvi observability |

## Kaj smo naredili

En strežnik Prometheus zbira metrike podov, Grafana jih prikaže na treh nadzornih ploščah: pregled RED (rate,
errors, duration) vseh storitev, RED ene storitve in dnevniki. Devet opozoril bere metrike: napake storitev, izpad in
polnjenje posrednika, naraščajoč zaostanek potrošnikov, notranje napake GraphQL, nenavadno ustvarjanje organizacij in
cilj uspešnih zahtev.

Mikrostoritve in payment-provider štejejo in merijo vsako zahtevo, na katero odgovorijo, z istim modulom
(`src/adapters/metrics/metrics.ts`, prom-client 15), zato so imena in vrata povsod enaka in ena nadzorna plošča bere vse. Keycloak, prehod Traefik in posrednik NATS izpostavijo svoje metrike.

## Kako deluje

**Metrike storitev.**

| Niz | Vrsta | Oznake | Kje |
|---|---|---|---|
| `http_requests_total` | števec | `method`, `route`, `status_code`, `tenant` | vse |
| `http_request_duration_seconds` | histogram, privzeti razredi prom-client (5 ms do 10 s) | `method`, `route`, `status_code`; v tenants in payments še `tenant` | vse |
| `db_pool_connections` | merilnik | `state`: `total` ali `idle` | storitve z bazo |
| `db_pool_waiting_clients` | merilnik | brez | storitve z bazo |
| `service_info` | merilnik, vedno 1 | `version`: commit, ki teče | tenants, audit, payment-provider |
| `deposits_total`, `withdrawals_total` | števca | `outcome` | payments |
| `credits_moved_total`, `flag_refusals_total` | števca | `direction`; `flag` | payments |
| `outbox_oldest_event_age_seconds` | merilnik | brez | payments |
| `tenants_created_total`, `tenant_creation_refused_total` | števca | `reason` pri zavrnitvah | tenants |
| `trading_trades_total`, `trading_orders_refused_total` | števca | `kind` (nakup ali prodaja), pri zavrnitvah še `reason` in `market_status` | trading |
| `markets_auto_close_total` | števec | `outcome` | markets |
| `market_data_projection_events_total`, `graphql_errors_total` | števca | `result`; `code` | market-data |
| `market_maker_quote_runs_total`, `market_maker_refused_puts_total` | števca | `outcome`; brez | market-maker |
| `process_*`, `nodejs_*` | privzete metrike procesa | | vse |

- **Lastna vrata.** `GET /metrics` streže ločen poslušalec na vratih `METRICS_PORT` (privzeto 9464), ki na vse druge
  poti odgovori `404`. Vrata API-ja `/metrics` nikoli ne strežejo, zato ga prehod ne more usmeriti navzven.
- **Oznake z omejenim številom vrednosti.** `route` je predloga poti (`/v1/tenants/:id/members`) ali `unmatched` za
  pot, ki je ne pozna nobena pot storitve; id ali URL nikoli ne postane vrednost oznake. `tenant` je najemnik iz
  žetona, ki ga je storitev preverila, sicer `none`: brez žetona, z zavrnjenim žetonom, za webhook ponudnika (njegov
  dokaz je podpis, ne žeton) in vedno v payment-provider, kjer ključ API predstavlja eno trgovino. Iz glave ali telesa
  se nikoli ne bere. Histogram trajanja te oznake nima: vsaka kombinacija oznak je v njem 14 nizov, organizacijo pa lahko
  ustvari vsak. V tenants in payments jo je treba še odstraniti.
- **Napake in trajanje.** Napake so vrednosti `status_code` od 400 naprej. Trajanje teče od prihoda zahteve do konca
  odgovora, skupaj s preverjanjem žetona.
- **Bazen povezav** se prebere ob vsakem zajemu. Čakajoči odjemalci nad 0 pomenijo, da zahteve čakajo na povezavo:
  bazen (5 povezav na pod) je ozko grlo ali pa povezave držimo predolgo.
- **Ustvarjanje organizacij.** tenants šteje ustvarjene organizacije in zavrnitve po razlogu (nepotrjen naslov,
  ustavljeno ustvarjanje, preveč v zadnji uri, preveč na uporabnika, zasedeno ime). Vsak razlog obstaja od začetka z
  vrednostjo 0, zato je hitrost zavrnitev definirana pred prvo zavrnitvijo.
- **Kaj se zgodi z denarjem.** Zahteva lahko uspe, polog pa vseeno ne: uporabnik zapusti stran za plačilo ali pa ga ponudnik
  zavrne. payments zato šteje izide pologov (`started`, `paid`, `expired`, `failed`) in izplačil (`requested`, `rejected`,
  `paid`, `refunded`) ter prenesene kredite. Šteje po potrditvi transakcije, ki je izid določila, zato ponovljena zahteva ali
  dogodek ne štejeta dvakrat. Veliko začetih in malo plačanih pologov pomeni pokvarjeno pot do plačila, čeprav so vse
  zahteve uspele.
- **Starost izhodne tabele.** `outbox_oldest_event_age_seconds` pove, koliko časa čaka najstarejši neobjavljen dogodek.
  Praviloma je pod sekundo; ko raste, trading in audit o pologih ne izvesta ničesar. Prebere se iz baze ob vsakem
  zajemu, zato raste tudi, ko obstane samo objavljanje.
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
  vrednostmi, zato opozorilo poleg `up == 0` preveri tudi, ali nizi tokov manjkajo. Teh metrik v gruči še nismo zbirali.
- **Cilj uspešnih zahtev.** 99 % zahtev skozi prehod naj v 30 dneh uspe v eni sekundi. Opozorili gledata, kako hitro
  porabljamo dovoljeni odstotek neuspelih: hitro porabo v eni uri in počasnejšo v šestih.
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
  druga, zato imata na pregledu svojo vrstico, izbira storitve in opozorilo na napake pa zanju ne veljata.
- **En strežnik Prometheus** brez operatorja (Prometheus Operator) in brez dolgoročne hrambe: zadošča za eno gručo in
  porabi manj pomnilnika. Cena: brez visoke razpoložljivosti nadzora.
- **Optimizacija.** Postopek: obremenitev z orodjem k6 pred in po spremembi (na primer 20 zahtev na sekundo, 10 minut,
  dva najemnika), na nadzorni plošči najpočasnejša pot z dovolj prometa (p95), v sledi iste zahteve, kje gre čas
  (ponovljene poizvedbe, manjkajoč indeks, klic v zanki), ena sprememba, ponovna meritev pod enako obremenitvijo.

## Dokazi

- V vsaki storitvi: `tests/adapters/metrics.test.ts` (modul), `tests/web/metrics.test.ts` (oznake na pravih zahtevah) in
  `tests/chart.test.ts` (anotacije, ime vrat in pravilo NetworkPolicy, brez katerih bi chart še vedno šel skozi
  `helm lint`, Prometheus pa bi nehal zajemati). Povsod razen v market-maker tudi `tests/web/metrics-wiring.test.ts`
  (vrstice v `src/main.ts`, ki so zunaj pokritosti). Lastne števce preverijo na primer
  `tests/web/tenant-creation-metrics.test.ts` v tenants in `tests/adapters/trading-metrics.test.ts` v trading.
- observability: `scripts/alert-rules.py` pravila opozoril v vsakem pull requestu preizkusi z orodjem `promtool` na
  izmišljenih nizih.
- Merilniki bazena na pravem PostgreSQL z bazenom ene povezave: povezava zasedena, čakanje nanjo, spet prosta
  (integracijski testi tenants, payments in audit).
- identity: integracijski test na pravem Keycloaku preveri metrike s histogrami na vratih za upravljanje in nikjer
  drugje; `tests/realm.test.ts` preveri, da so vgrajene v sliko, da ima pod anotacije, da jih NetworkPolicy spusti iz
  `monitoring` in da jih Service nima.
- gateway: test odstopanj (`tests/drift/chart-and-local.test.ts`) preveri vstopno točko `metrics` na vratih 9464, ki je
  LoadBalancer ne izpostavi in ki ne šteje lastnih zajemov, in da vrednosti ne ponovijo anotacij za odkrivanje.

## Omejitve in naslednji koraki

1. Namestitev observability v AKS, obremenitev in izvedba optimizacije z rezultati pred in po njej (p95, p99, delež
   napak). Poraba pomnilnika ob prvem vklopu ([8](08-namestitev-v-oblak.md#dokazi)) je bila odčitana ročno.
2. Plošči in opozorili za cilj uspešnih zahtev potrebujejo Traefikov razred trajanja pri eni sekundi. Prehod ga še ne
   nastavi, zato bodo do takrat prazni.
3. audit šteje samo zahteve API-ja, ne dogodkov, ki jih zapiše; trading ne šteje klicev gRPC.
4. Ustvarjanje organizacij ima opozorili, svoje plošče pa še ne.
5. Podov Traefika ne izbere nobena NetworkPolicy, zato do vrat 9464 pride vsak pod v gruči. Politika zanje bi morala
   spustiti `web` in `websecure` od povsod in 9464 iz `monitoring`.
