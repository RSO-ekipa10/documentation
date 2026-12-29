# 19. Centralizirano beleženje dnevnikov

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 6 | ✓ v AKS teče od 26. 12. 2026, zbrani dnevniki in sledi so pregledani |

## Zahteva

Implementirajte centraliziran sistem za beleženje in analizo dnevnikov.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Orodje za zbiranje (ELK, Fluentd ali podobno) | ✓ | Fluent Bit → Loki → Grafana, repozitorij [observability](https://github.com/RSO-ekipa10/observability) |
| Dnevniki vseh storitev na enem mestu | ✓ | Fluent Bit bere dnevnike podov v `prod`, `gateway` in `monitoring`; v AKS so v Lokiju vrstice vseh naših storitev ([dokazi](#dokazi)) |
| Opozorila glede na vzorce v dnevnikih | ✓ | pravila "WithdrawalFailed in the logs", "A service logs errors" in "Something needs a person" |

## Kaj smo naredili

Storitve pišejo dnevnike kot en objekt JSON na vrstico na standardni izhod. Fluent Bit (DaemonSet) jih na vozlišču
prebere, doda oznake in pošlje v Loki, ki jih hrani; Grafana jih prikaže in nad njimi izvaja opozorila. Nobena
storitev ne pozna Lokija ali Fluent Bit.

## Kako deluje

- **Oblika vrstice.** Knjižnica pino: `level`, `time`, `msg`, `service`, `tenantId` (kjer obstaja) in
  `correlationId`. Vrstica, ki ni JSON (na primer sled sklada), ostane besedilo.
- **Oznake v Lokiju.** Loki indeksira samo oznake, zato jih je malo in so stalne: `namespace`, `app`, `tenant` in
  `job`. `correlationId` ni oznaka, ampak se išče v vrstici (`|= "<id>"`), sicer bi vsaka zahteva ustvarila nov niz.
- **Kaj se iz dnevnika prehoda izloči.** Koda vabila ali id plačilne strani delujeta za vsakogar, ki ju prebere. Fluent
  Bit zato pot shrani kot `/v1/invites/:hidden/accept` ali `/checkout/:hidden` in skrije tudi vsak drug del poti s 16
  ali več znaki, ki ni UUID in ni ime datoteke. Naslove obiskovalcev izbriše, tudi iz sporočil Traefikovega
  dnevnika; odrezano vrstico Traefika shrani kot `:hidden`. Tudi nginx spletne aplikacije naslova ne zapiše. Ostane v enem
  dnevniku, Keycloakovem: ob neuspeli prijavi zapiše naslov in vpisano ime, ker se ugibanje gesel drugače ne vidi. Loki ga po
  treh dneh izbriše.
- **Sledenje zahtevi.** `correlationId` potuje z zahtevo in z dogodki, zato ena poizvedba pokaže vse vrstice ene
  operacije po vseh storitvah. Storitev vzame id iz glave `X-Correlation-Id` ali naredi novega in ga vrne v odgovoru.
- **Saga ohrani id zahteve.** Polog in dvig si v bazi zapomnita id korelacije zahteve, ki ju je začela. Bremenitev v
  trading in dogodek, ki polog ali dvig konča, nosita ta id tudi takrat, ko ga konča webhook ponudnika ali ozadno
  opravilo minute pozneje. `causationid` pove, kaj ga je končalo: id dogodka ponudnika ali opravilo (`deposit-check`,
  `payout`). Vrstica iz časa pred tem stolpcem dobi id tistega, kar jo je končalo.
- **Revizijska sled po id.** audit hrani `correlationId` vsakega dogodka, skrbnik organizacije pa z
  `GET /v1/audit?correlationId=<id>` dobi vse dogodke ene operacije ([12](12-event-sourcing-in-cqrs.md)). Funkcija
  za izvoz pošlje svoj id korelacije z vsako stranjo, zato se izvoz najde tudi v dnevnikih storitve audit.
- **Sledi (traces).** Dnevnik pove, kaj se je zgodilo, sled pa, kje je šel čas. Vseh sedem mikrostoritev in
  payment-provider z OpenTelemetry izmerijo vsako zahtevo in v njej klice drugih storitev, stavke SQL, čakanje na povezavo do baze in
  objavo dogodka. Id sledi potuje v glavi `traceparent`, pri dogodku kot glava sporočila, zato je zapis v revizijsko sled del
  sledi zahteve, ki je dogodek povzročila. Vsaka vrstica dnevnika zahteve ima `trace_id`.
- **Kam gredo sledi.** Hrani jih Tempo v observability, tri dni kot dnevnike; sprejema OTLP prek HTTP. V Grafani vodi
  povezava od vrstice dnevnika do sledi in nazaj. Naslov je nastavitev charta `tracing.endpoint`; za AKS je zapisana v
  repozitoriju [deployments](https://github.com/RSO-ekipa10/deployments), drugod je prazna in storitve sledi ne pošiljajo.
  Počasna shramba zahteve ne zadrži: čaka največ 2048 izmerjenih korakov, ostali se zavržejo.
- **Kaj v sledeh ni.** Sled nima vrednosti iz stavkov SQL, naslovov URL, glav in id-jev uporabnikov.
- **Ko Loki ne odgovarja,** Fluent Bit neposlane dnevnike shrani na disk vozlišča (do 100 MB) in jih pošlje pozneje.
- **Opozorilo.** Grafana vsako minuto izvede poizvedbo
  `sum(count_over_time({namespace="prod", app="payments"} |= "WithdrawalFailed" [5m]))` in sproži opozorilo, ko v
  zadnjih petih minutah najde vsaj eno vrstico. payments ob neuspelem izplačilu zapiše vrstico `warn`, ki se začne z
  `WithdrawalFailed`, pravilo pa bere samo njene vrstice. Ujemajoče vrstice so tudi zadnja plošča
  nadzorne plošče *Chance / Logs*. Drugo pravilo za vsako storitev prešteje vrstice ravni error in fatal ter se sproži, ko jih je v
  petih minutah več kot deset. Tako se pokažejo tudi napake dela, ki ne odgovarja na zahteve, na primer opravil v ozadju.
  Neuspela objava dogodka se zapiše kot `warn` in se ponovi, zato je to pravilo ne šteje. Tretje se sproži ob vrstici s poljem
  `needsPerson`: storitev jo zapiše, ko sama ne more naprej in mora odločiti človek. Opozorilo je vidno v Grafani, po e-pošti pa
  se ne pošlje, ker strežnika SMTP ni.

## Analiza

- **Loki namesto Elasticsearch (ELK).** Elasticsearch indeksira vso vsebino in potrebuje več GiB pomnilnika. Loki
  indeksira le oznake, vsebino pa hrani stisnjeno, kar zadošča za naše iskanje (po storitvi, najemniku, id zahteve) in
  gre na majhno vozlišče. Cena: iskanje po prostem besedilu čez dolgo obdobje je počasnejše.
- **Fluent Bit namesto Fluentd.** Ista družina orodij, napisan v C, porabi nekaj MiB namesto nekaj sto.
- **Dnevniki na standardni izhod** namesto v datoteke ali neposredno v Loki: storitev ostane neodvisna od sistema za
  beleženje, Kubernetes pa dnevnike hrani tudi, ko Loki ne teče.
- **Malo oznak.** Vsaka nova kombinacija oznak je nov tok v Lokiju; oznaka z neomejenimi vrednostmi (id uporabnika,
  id zahteve) bi ga upočasnila.
- **Sledi neposredno v Tempo, brez zbiralnika in vzorčenja.** Prometa je malo, zato lahko shranimo vse, vsaka komponenta
  manj pa pomeni manj pomnilnika. Cena: ob večjem prometu bo treba vzorčiti.
- **Lastne točke merjenja namesto pripravljenih knjižnic.** Te same zapišejo tudi naslove URL in stavke SQL, v katerih so
  kode vabil in id-ji uporabnikov. Cena: nekaj datotek kode, enakih v vsaki storitvi.
- **Id zahteve shranjen pri pologu in dvigu** namesto novega id ob webhooku. Brez njega bi imel dogodek, ki sago
  konča, id webhooka ali opravila, in pot od klika v vmesniku do pripisa kreditov bi bila razdeljena na več poizvedb.
  Cena: stolpec v shemi vsakega najemnika (nova migracija). Id lahko izbere klicatelj, zato storitev sprejme le 1 do
  128 varnih znakov in drugega zamenja z novim.

## Dokazi

- `docker compose up` v repozitoriju observability zažene vseh pet komponent s prikazno storitvijo; opozorili za neuspel
  dvig in za napake se sprožita. Tempo je bil dodan pozneje in lokalno preizkušen samo zunaj zabojnika.
- `scripts/gateway-log-check.py` s pravim Fluent Bit preveri, da se kode vabil in naslovi iz dnevnika prehoda izbrišejo;
  teče v cevovodu.
- Testi sledi: `tests/web/tracing.test.ts` in `tests/integration/tracing.integration.test.ts` v tenants in payments,
  `tests/tracing.test.ts` v payment-provider in audit.
- Preizkus charta po namestitvi preveri, da Grafana, Prometheus, Loki in Tempo odgovarjajo. V AKS je uspel 26. 12. 2026.
  Zbiranja dnevnikov s Fluent Bit ne preverja.
- **Zbrani dnevniki v AKS**, 26. 12. 2026, ena ura med 18.12 in 19.12, promet so bili naši preizkusi. V Lokiju so vrstice 16
  aplikacij: prehoda (Traefik 7570, oauth2-proxy 3830), vseh naših storitev (na primer trading 4382, audit 1867, tenants 802,
  markets 388), spletnega vmesnika, Keycloaka, PostgreSQL, NATS in samega nadzora.
- **En polog v dnevnikih in sledi**, AKS, 26. 12. 2026 ob 19.10.42. Uporabnik je v brskalniku položil kredite. Iskanje po
  `trace_id` najde 11 vrstic treh storitev, iskanje po id zahteve pa tudi vrstici storitve trading, ki sledi takrat še ni imela. Sled v
  Tempu pokaže, kje je šel čas:

  | Od začetka | Trajanje | Storitev | Korak |
  |---|---|---|---|
  | 0 ms | 111 ms | payments | `POST /v1/deposits` |
  | 8 ms | 13 ms | payments | ključi za preverjanje žetona pri Keycloaku |
  | 36 ms | 9 ms | payments | transakcija, ki shrani polog |
  | 57 ms | 33 ms | payments | klic ponudnika, od tega 14 ms v payment-provider |
  | 96 ms | 13 ms | payments | transakcija, ki shrani naslov strani za plačilo |
  | 273 ms | 52 ms | payment-provider | webhook `checkout.session.completed` |
  | 292 ms | 19 ms | payments | `POST /v1/webhooks/payment-provider` |

  Na koncu iste sledi audit dogodek `DepositSucceeded` zapiše v revizijsko sled. Enako se v eni sledi vidi sprememba
  vloge člana: `PUT` v tenants traja 13 ms, objava dogodka čaka v izhodni tabeli do 262. milisekunde, zapis v audit traja 14 ms.
- **En nakup v eni sledi**, AKS, 27. 12. 2026 ob 16.23: ista sled vodi skozi trading, market-maker, market-data in audit.
- **Opozorilo iz dnevnikov v AKS**, 26. 12. 2026. Med [prikazom kompenzacije](13-izolacija-in-toleranca-napak.md#dokazi) je
  payments prvo vrstico `WithdrawalFailed` zapisal ob 19.50.01, Grafana pa je opozorilo sprožila ob 19.50.10.
- payments: dogodek, ki konča polog, ima id zahteve, ki je polog ustvarila, ne webhooka (`tests/web/webhook-api.test.ts`);
  id ostane isti od zahteve prek bremenitve do dogodka, ki konča dvig (`tests/usecases/provider-events.test.ts`), tudi
  ko polog konča ozadno opravilo (`tests/usecases/jobs.test.ts`); migracija doda stolpec obstoječim shemam
  (`tests/integration/migrations.integration.test.ts`).
- **Ena sled v dnevnikih petih storitev**, AKS, 27. 12. 2026 ob 19.39. Poizvedba v Grafani išče po `trace_id` odprtja trga
  in najde 19 vrstic: markets, trading, audit, market-maker in market-data.

  ![Vrstice ene sledi iz petih storitev v Grafani](slike/sled-v-dnevnikih.png)
- **Opozorila v AKS**, 28. 12. 2026: Grafana je naložila vseh takratnih 11 pravil, med njimi "A service logs errors", in nobeno
  ni v napaki.
- **Poraba pomnilnika in diska v AKS**, 28. 12. 2026, pomnilnik ob meritvi in največ v 60 urah:

  | Komponenta | Zdaj | Največ |
  |---|---|---|
  | Grafana | 331 MiB | 381 MiB |
  | Prometheus | 107 MiB | 159 MiB |
  | Loki | 71 MiB | 205 MiB |
  | Tempo | 68 MiB | 245 MiB |
  | Fluent Bit | 7 MiB | 10 MiB |

  Po treh dneh so na diskih, velikih po 1.945 MiB, Prometheus zasedel 26 MiB, Loki 22 MiB in Tempo 76 MiB.

## Omejitve in naslednji koraki

- Posneti nadzorno ploščo z dnevniki prave obremenitve.
- **Lažno opozorilo.** Opozorilo `WithdrawalFailed` se je v AKS 26. 12. 2026 sprožilo, čeprav ni spodletelo nobeno
  izplačilo. trading ob zagonu v dnevnik zapiše imena dogodkov, ki jih bere, med njimi tudi to, pravilo pa je besedo
  iskalo v dnevnikih vseh storitev. Popravljeno pravilo
  ([observability #14](https://github.com/RSO-ekipa10/observability/pull/14)) bere samo vrstice storitve payments.
  Grafana pravila prebere le ob zagonu, zato zdaj sprememba pravil zamenja njen pod ([20](20-zbiranje-metrik.md)).
- Prehod sledi zna pošiljati, a so izklopljene, ker Traefik prevzame id sledi, ki ga pošlje odjemalec.
- Grafana nima nastavljenega strežnika SMTP: opozorilo je vidno kot *Firing*, e-pošta se še ne pošlje.
