# 20. Zbiranje metrik

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 6 | ✓ metrike vseh storitev se zbirajo in so pregledane tudi v AKS; ena optimizacija je izmerjena pred spremembo in po njej |

## Zahteva

Implementirajte sistem za zbiranje metrik delovanja aplikacije.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Prometheus, Grafana ali podobno | ✓ | Prometheus in Grafana, repozitorij [observability](https://github.com/RSO-ekipa10/observability) |
| Ključne metrike (odzivnost, obremenitev) | ✓ | RED v vseh sedmih mikrostoritvah in payment-provider, bazen povezav, lastni števci storitev, Keycloak, prehod Traefik, zaostanek potrošnikov v NATS; izmerjene vrednosti iz AKS so med [dokazi](#dokazi) |
| Uporaba metrik za optimizacijo | ✓ | izvoz revizijske sledi prebere dnevnik v 1,2 s namesto v 3,4 s ([dokazi](#dokazi)) |

## Kaj smo naredili

En strežnik Prometheus zbira metrike podov, Grafana jih prikaže na treh nadzornih ploščah: pregled RED (rate,
errors, duration) vseh storitev, RED ene storitve in dnevniki. Od enaindvajsetih opozoril jih osemnajst bere metrike: izpad in napake
storitev, izpad baze in posrednika, polnjenje diskov, zaostanek dogodkov, notranje napake GraphQL, iztek certifikata, nenavadno
ustvarjanje organizacij in cilj uspešnih zahtev. Tri berejo dnevnike.

Mikrostoritve in payment-provider štejejo in merijo vsako zahtevo, na katero odgovorijo, z istim modulom
(`src/adapters/metrics/metrics.ts`, prom-client 15), zato so imena in vrata povsod enaka in ena nadzorna plošča bere vse.
Keycloak, prehod Traefik in posrednik NATS izpostavijo svoje metrike.

## Kako deluje

**Metrike storitev.**

| Niz | Vrsta | Oznake | Kje |
|---|---|---|---|
| `http_requests_total` | števec | `method`, `route`, `status_code`, `tenant` | vse |
| `http_request_duration_seconds` | histogram, privzeti razredi prom-client (5 ms do 10 s) | `method`, `route`, `status_code` | vse |
| `db_pool_connections` | merilnik | `state`: `total` ali `idle` | tenants, payments, audit, markets, trading, market-data |
| `db_pool_waiting_clients` | merilnik | brez | iste |
| `service_info` | merilnik, vedno 1 | `version`: commit, ki teče | vse |
| `deposits_total`, `withdrawals_total` | števca | `outcome` | payments |
| `credits_moved_total`, `flag_refusals_total` | števca | `direction`; `flag` | payments |
| `outbox_oldest_event_age_seconds` | merilnik | brez | payments, tenants, markets, trading |
| `tenants_created_total`, `tenant_creation_refused_total` | števca | `reason` pri zavrnitvah | tenants |
| `trading_trades_total`, `trading_orders_refused_total` | števca | `kind` (`buy` ali `sale`), pri zavrnitvah še `reason` in `market_status` | trading |
| `markets_auto_close_total` | števec | `outcome` | markets |
| `market_data_projection_events_total`, `graphql_errors_total` | števca | `result`; `code` | market-data |
| `market_data_projection_trade_sequence_gap` | histogram | brez | market-data |
| `market_maker_quote_runs_total`, `market_maker_refused_puts_total` | števca | `outcome`; brez | market-maker |
| `process_*`, `nodejs_*` | privzete metrike procesa | | vse |

- **Lastna vrata.** `GET /metrics` streže ločen poslušalec na vratih `METRICS_PORT` (privzeto 9464), ki na vse druge
  poti odgovori `404`. Vrata API-ja `/metrics` nikoli ne strežejo, zato ga prehod ne more usmeriti navzven.
- **Oznake z omejenim številom vrednosti.** `route` je predloga poti (`/v1/tenants/:id/members`) ali `unmatched` za
  pot, ki je ne pozna nobena pot storitve; id ali URL nikoli ne postane vrednost oznake. `tenant` je najemnik iz
  žetona, ki ga je storitev preverila, sicer `none`: brez žetona, z zavrnjenim žetonom, za webhook ponudnika (njegov
  dokaz je podpis, ne žeton) in vedno v payment-provider, kjer ključ API predstavlja eno trgovino. Iz glave ali telesa
  se nikoli ne bere. V market-maker je vedno `none`. Histogram trajanja te oznake nima: vsaka kombinacija oznak je v njem 14
  nizov, organizacijo pa lahko ustvari vsak.
- **Napake in trajanje.** Napake so vrednosti `status_code` od 400 naprej. Trajanje teče od prihoda zahteve do konca
  odgovora, skupaj s preverjanjem žetona. Zahteva, pri kateri je odjemalec zaprl povezavo pred koncem odgovora, ima
  `status_code` `499` in čas do takrat; brez nje bi manjkale prav najpočasnejše. Klicev gRPC v trading ti nizi ne štejejo.
- **Bazen povezav** se prebere ob vsakem zajemu. Čakajoči odjemalci nad 0 pomenijo, da zahteve čakajo na povezavo: bazen
  (5 povezav na pod, v markets, trading in market-data 4) je ozko grlo ali pa povezave držimo predolgo.
- **Ustvarjanje organizacij.** tenants šteje ustvarjene organizacije in zavrnitve po razlogu (nepotrjen naslov,
  ustavljeno ustvarjanje, preveč v zadnji uri, preveč na uporabnika, zasedeno ime). Vsak razlog obstaja od začetka z
  vrednostjo 0, zato je hitrost zavrnitev definirana pred prvo zavrnitvijo.
- **Kaj se zgodi z denarjem.** Zahteva lahko uspe, polog pa vseeno ne: uporabnik zapusti stran za plačilo ali pa ga ponudnik
  zavrne. payments zato šteje izide pologov (`started`, `paid`, `expired`, `failed`) in izplačil (`requested`, `rejected`,
  `paid`, `refunded`) ter prenesene kredite. Šteje po potrditvi transakcije, ki je izid določila, zato ponovljena zahteva ali
  dogodek ne štejeta dvakrat. Veliko začetih in malo plačanih pologov pomeni pokvarjeno pot do plačila, čeprav so vse
  zahteve uspele.
- **Starost izhodne tabele.** `outbox_oldest_event_age_seconds` pove, koliko časa čaka najstarejši neobjavljen dogodek.
  Praviloma je pod sekundo; ko raste, druge storitve o novih pologih, organizacijah, trgih ali poslih ne izvejo ničesar. Prebere se iz baze ob vsakem
  zajemu, zato raste tudi, ko obstane samo objavljanje.
- **Števci drugih storitev.** trading šteje posle in zavrnjena naročila z razlogom; markets samodejna zapiranja; market-data,
  kaj se je zgodilo s prebranim dogodkom, koliko poslov trga še manjka pod najvišjo videno številko in napake GraphQL
  po kodi; market-maker izide postavljanja ponudb.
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
  vrednostmi, zato opozorilo poleg `up == 0` preveri tudi, ali nizi tokov manjkajo.
- **Odkrivanje.** Prometheus zajame vsak pod z anotacijami `prometheus.io/scrape`, `prometheus.io/port` in
  `prometheus.io/path`; ničesar ni treba registrirati, oznaka `service` je ime charta. V chartu storitve vrednost
  `metrics.port` postane `METRICS_PORT`, vrata zabojnika `metrics` in anotacija. Service teh vrat nima, izris pa se
  ustavi, če so enaka vratom API-ja. NetworkPolicy do njih spusti samo imenski prostor `monitoring`.
- **Plošči.** Pregled RED ima spodaj še vrstico za prehod in Keycloak, ki imata svoja imena metrik, in vrstico za cilj
  uspešnih zahtev. RED ene storitve ima vrstico zasičenosti: zaostanek potrošnikov v JetStream, zaostanek zanke dogodkov
  (p99), bazen povezav (zasedene in čakajoče) in napake GraphQL po kodi.

**Opozorila.** Grafana vsako minuto preveri enaindvajset pravil. Kontaktna točka je e-pošta, strežnik SMTP še ni nastavljen,
zato je opozorilo vidno le kot *Firing*.

| Opozorilo | Kdaj se sproži |
|---|---|
| `WithdrawalFailed` v dnevnikih | vsaj ena vrstica v zadnjih 5 minutah ([19](19-centralizirano-belezenje.md)) |
| storitev piše napake v dnevnik | več kot 10 vrstic ravni error ali fatal v zadnjih 5 minutah |
| nekaj čaka na človeka | v zadnjem dnevu vsaj ena vrstica s poljem `needsPerson` |
| storitev ne deluje | noben njen pod 10 minut ne odgovarja ali ga ni |
| pod ne odgovarja | en pod 10 minut ne odgovarja, drugi iste storitve pa |
| baza ne deluje | vsebnika PostgreSQL 10 minut ni med meritvami vozlišča |
| spletna aplikacija ali preverjanje žetonov ne deluje | vsebnika `web` ali `oauth2-proxy` 10 minut ni med meritvami vozlišč |
| storitev vrača napake | več kot 5 % odgovorov 5xx 2 minuti, pri več kot 0,05 zahteve na sekundo |
| posrednik ne deluje | izvoznik NATS 2 minuti ne odgovarja ali nima nizov tokov |
| disk JetStream se polni | tokovi 5 minut zasedajo več kot 80 % omejitve |
| disk se polni | zasedenega več kot 80 %, 10 minut |
| disk varnostnih kopij se polni | zasedenega več kot 80 % ob zadnji meritvi v 26 urah |
| dogodki čakajo v izhodni tabeli | najstarejši čaka več kot 5 minut, še 5 minut zapored |
| zaostanek potrošnika raste | več kot 10 čakajočih sporočil in število narašča, 10 minut |
| notranje napake GraphQL | nova napaka `internal_error` v zadnjih 5 minutah |
| certifikat bo potekel | velja še manj kot 14 dni |
| pod se znova in znova zaganja | več kot 2 ponovna zagona v 30 minutah |
| veliko novih organizacij | več kot 10 v eni uri |
| veliko zavrnjenih ustvarjanj | več kot 20 v eni uri |
| proračun napak hitro gori | hitrost porabe nad 14,4 v zadnji uri in zadnjih 5 minutah |
| proračun napak gori | hitrost porabe nad 6 v zadnjih 6 urah in zadnjih 30 minutah |

**Sprememba pravil.** Grafana pravila prebere samo ob zagonu. Njen pod zato nosi anotacijo s kontrolno vsoto datoteke
`helm/alerting/rules.yaml`: ko se pravila spremenijo, Argo CD zamenja pod in nova veljajo, ko je pripravljen. Vsoto
zapišemo ročno, `chart-ci` pa zavrne pull request, v katerem se ne ujema z datoteko.

**Cilj za zahteve.** 99 % zahtev skozi prehod uspe v 1 sekundi, v obdobju 30 dni. Zahteva je dobra, če Traefik odgovori
s statusom pod 500 v največ 1 s; 4xx je napaka klicatelja. Hitrost porabe (burn rate) je delež slabih zahtev, deljen z
dovoljenim 1 %: pri 1 proračun traja natanko 30 dni. Zadnji dve pravili merita to hitrost in molčita, kadar je v daljšem
oknu manj kot 100 zahtev. 30-dnevne vrednosti ne merimo, ker Prometheus hrani tri dni. Traefikov histogram privzeto nima
razreda pri 1 s, zato ga prehod doda (`metrics.prometheus.buckets`,
[gateway #12](https://github.com/RSO-ekipa10/gateway/pull/12)).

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
- **Cilj na prehodu.** Merimo to, kar doživi uporabnik, ne vsake storitve posebej. Opozorilo na hitrost porabe
  proračuna z dvema oknoma ujame hud izpad hitro in počasno slabšanje pozneje, kratek sunek pa ga ne sproži. Cena:
  prehod, ki ne teče, ne šteje ničesar in tega pravili ne vidita.
- **En strežnik Prometheus** brez operatorja (Prometheus Operator) in brez dolgoročne hrambe: zadošča za eno gručo in
  porabi manj pomnilnika. Cena: brez visoke razpoložljivosti nadzora.
- **Kje optimizirati.** Pri našem prometu so vse poti hitre, zato smo iskali opravilo, na katero uporabnik res čaka. Izvoz
  celotne revizijske sledi je trajal več sekund, čeprav je ena stran v storitvi audit gotova v nekaj milisekundah. Metrika
  ene poti tega ne pokaže: počasno je bilo število klicev, ne klic. Večja stran je cenejša od dodatnega pomnilnika,
  predpomnilnika ali vzporednega branja, ki zaradi kazalcev niti ni mogoče. Cena: ena stran je večja (380 KiB namesto 76)
  in traja dlje.
- **Obremenitev.** Skripta [`load/phases.js`](https://github.com/RSO-ekipa10/observability/blob/main/load/phases.js) za
  orodje k6 gre skozi prehod kot uporabniki dveh organizacij: večinoma bere trge, portfelj in ponudbe, v eni od 50
  ponovitev kupi za 1 kredit. Deset navideznih uporabnikov minuto narašča, pet minut drži in minuto upada. Meritev
  spodleti, če je neuspelih več kot 1 % zahtev ali če p95 preseže 500 ms. Več uporabnikov z enega naslova ne pomaga:
  prehod trading omeji na 10 zahtev na sekundo na naslov, nad tem bi merili odgovore `429`.

## Dokazi

- V vsaki storitvi: `tests/adapters/metrics.test.ts` (modul), `tests/web/metrics.test.ts` (oznake na pravih zahtevah) in
  `tests/chart.test.ts` (anotacije, ime vrat in pravilo NetworkPolicy, brez katerih bi chart še vedno šel skozi
  `helm lint`, Prometheus pa bi nehal zajemati). Povsod razen v market-maker tudi `tests/web/metrics-wiring.test.ts`
  (vrstice v `src/main.ts`, ki so zunaj pokritosti). Lastne števce preverijo na primer
  `tests/web/tenant-creation-metrics.test.ts` v tenants in `tests/adapters/trading-metrics.test.ts` v trading.
- observability: `scripts/alert-rules.py` pravila opozoril v vsakem pull requestu preizkusi z orodjem `promtool` na
  izmišljenih nizih.
- AKS, 26. 12. 2026: po namestitvi so odgovorili Grafana, Prometheus, Loki in Tempo, Prometheus pa uspešno zajema vsaj en cilj.
  Ta preizkus ne pove, ali zajema metrike vseh storitev, zato smo to pogledali posebej: Prometheus istega dne ob 19.12
  uspešno zajema vseh osem storitev, Keycloak, NATS, Traefik, cert-manager in Fluent Bit.
- **Odzivnost v AKS**, 26. 12. 2026 od 16.17 do 19.17, promet so bili naši preizkusi v brskalniku in delo market-makerja:

  | Storitev in pot | Zahtev | p50 | p95 | p99 |
  |---|---|---|---|---|
  | markets `POST /v1/shared-markets/lookup` | 1070 | 5 ms | 25 ms | 80 ms |
  | trading `POST /v1/trading/orders` | 40 | 11 ms | 24 ms | 25 ms |
  | payments `POST /v1/deposits` | 27 | 14 ms | 24 ms | 25 ms |
  | trading `GET /v1/trading/portfolio` | 724 | 7 ms | 21 ms | 28 ms |
  | tenants `GET /v1/me` | 305 | 5 ms | 19 ms | 35 ms |
  | market-data `GET /v1/market-data/markets` | 36 | 4 ms | 15 ms | 44 ms |
  | audit `GET /v1/audit` | 1089 | 3 ms | 9 ms | 21 ms |
  | trading `GET /v1/internal/markets/:marketId/bot-book` | 3757 | 3 ms | 6 ms | 12 ms |

  Prve zahteve na vsako pot po zagonu poda v tabeli ni, ker Prometheus novega niza ne šteje od nič. Take zahteve so
  počasnejše: polog, pri katerem je payments najprej prebral še ključe Keycloaka, je trajal 111 ms
  ([sled](19-centralizirano-belezenje.md#dokazi)). Vrednosti veljajo za majhen promet.
- **Obremenitev celotne aplikacije v AKS**, 27. 12. 2026 od 16.46 do 16.53. Skripta k6
  ([observability](https://github.com/RSO-ekipa10/observability#load-test)) je z desetimi navideznimi uporabniki dveh organizacij
  brala trge, portfelj in ponudbe ter občasno kupovala: 3530 zahtev, približno 8 na sekundo, neuspela ni nobena. Časi so izmerjeni
  na računalniku, ki je poganjal skripto, zato vsebujejo tudi pot do gruče:

  | Pot | p50 | p95 | Najdaljši |
  |---|---|---|---|
  | vse | 37 ms | 44 ms | 1,01 s |
  | seznam trgov | 37 ms | 42 ms | 482 ms |
  | en trg | 36 ms | 40 ms | 138 ms |
  | portfelj | 40 ms | 50 ms | 1,01 s |
  | ponudba za nakup | 37 ms | 41 ms | 817 ms |
  | nakup | 51 ms | 58 ms | 59 ms |

  Noben pod se ni znova zagnal. market-data je porabil največ 64 % rezerviranega procesorja, zato je ostal pri enem podu
  ([7](07-helm-charts.md)).
- **Optimizacija izvoza**, 26. 12. 2026. Izvoz bere audit stran za stranjo, funkcija pa teče v drugi regiji kot gruča.
  Dnevnik dostopa prehoda je za izvoz celotnega dnevnika organizacije (pet izvozov zapored) pokazal:

  | | Prej: 100 vnosov na stran | Potem: 500 vnosov na stran |
  |---|---|---|
  | vnosov | 18.855 | 18.927 |
  | zahtev na izvoz | 189 | 38 |
  | ena stran v prehodu in storitvi audit, povprečje | 6,6 ms | 18,7 ms |
  | branje vseh strani | 3,3 do 3,5 s | 1,2 do 1,4 s |

  Od 18 ms na stran je bilo prej v gruči porabljenih manj kot 7 ms, ostalo je bila pot med regijama. audit zato zdaj na zahtevo
  da do 500 vnosov ([audit #25](https://github.com/RSO-ekipa10/audit/pull/25)), funkcija pa jih toliko prosi
  ([audit-export #9](https://github.com/RSO-ekipa10/audit-export/pull/9)). Kako se ista sprememba pozna pod obremenitvijo, je v
  poglavju [16](16-serverless-funkcija.md#dokazi).
- **Cilj za zahteve**, iste tri ure, prešteto v dnevniku dostopa prehoda: 17.126 odgovorov, med njimi nobeden `5xx`. Dlje kot
  sekundo je trajalo 6 zahtev (1,6 do 3,1 s), dobrih je torej 99,96 %. Vseh šest je šlo na prijavne obrazce
  Keycloaka. Zadnjo smo poiskali po času: prošnja za novo geslo, pri kateri Keycloak pošlje e-pošto, preden odgovori.
- Merilniki bazena na pravem PostgreSQL z bazenom ene povezave: povezava zasedena, čakanje nanjo, spet prosta
  (integracijski testi tenants, payments in audit).
- identity: integracijski test na pravem Keycloaku preveri metrike s histogrami na vratih za upravljanje in nikjer
  drugje; `tests/realm.test.ts` preveri, da so vgrajene v sliko, da ima pod anotacije, da jih NetworkPolicy spusti iz
  `monitoring` in da jih Service nima.
- gateway: test odstopanj (`tests/drift/chart-and-local.test.ts`) preveri vstopno točko `metrics` na vratih 9464, ki je
  LoadBalancer ne izpostavi in ki ne šteje lastnih zajemov, in da vrednosti ne ponovijo anotacij za odkrivanje.
- **Nadzorna plošča `RED overview` med obremenitvenim testom**, AKS, 27. 12. 2026 od 16.46 do 16.53. Vidi se porast zahtev
  pri trading in market-data, odgovorov 5xx ni, obremenitev je prikazana tudi po najemnikih.

  ![Zahteve, napake in trajanje po storitvah med obremenitvenim testom](slike/obremenitev-v-grafani.png)
- AKS, 28. 12. 2026: podatke ima tudi spodnja vrstica plošče `RED overview`, za prehod Traefik in Keycloak.

## Omejitve in naslednji koraki

1. Naslednjega ozkega grla še ne poznamo: prehod omeji zahteve z enega naslova, zato je bila obremenitev z enega računalnika
   premajhna, da bi ga pokazala. Poraba
   pomnilnika ob prvem vklopu ([8](08-namestitev-v-oblak.md#dokazi)) je bila odčitana ročno.
2. Opozorili cilja za zahteve v AKS še nista bili preizkušeni s počasnimi ali neuspelimi zahtevami. Deset pravil, dodanih
   28. 12. 2026 po zadnjem zagonu gruče (izpadi, spletna aplikacija, diski, izhodna tabela, certifikat, ponovni zagoni, `needsPerson`), je preizkušenih
   samo v pull requestu, v AKS pa še ne. Neuspela nočna varnostna kopija opozorila nima.
3. audit šteje samo zahteve API-ja, ne dogodkov, ki jih zapiše; trading ne šteje klicev gRPC.
4. Ustvarjanje organizacij ima opozorili, svoje plošče pa še ne. Plošč nimajo niti lastni števci storitev (pologi, posli,
   samodejno zapiranje, projekcije, postavljanje ponudb).
5. Podov Traefika ne izbere nobena NetworkPolicy, zato do vrat 9464 pride vsak pod v gruči. Politika zanje bi morala
   spustiti `web` in `websecure` od povsod in 9464 iz `monitoring`.
