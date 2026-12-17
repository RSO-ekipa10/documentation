# 19. Centralizirano beleženje dnevnikov

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 6 | ◐ sklad je pripravljen in preizkušen lokalno, v gruči še ne teče |

## Zahteva

Implementirajte centraliziran sistem za beleženje in analizo dnevnikov.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Orodje za zbiranje (ELK, Fluentd ali podobno) | ✓ | Fluent Bit → Loki → Grafana, repozitorij [observability](https://github.com/RSO-ekipa10/observability) |
| Dnevniki vseh storitev na enem mestu | ◐ | Fluent Bit bere dnevnike vseh podov; v gruči po prvi namestitvi |
| Opozorila glede na vzorce v dnevnikih | ✓ | pravilo "WithdrawalFailed in the logs" |

## Kaj smo naredili

Storitve pišejo dnevnike kot en objekt JSON na vrstico na standardni izhod. Fluent Bit (DaemonSet) jih na vozlišču
prebere, doda oznake in pošlje v Loki, ki jih hrani; Grafana jih prikaže in nad njimi izvaja opozorila. Nobena
storitev ne pozna Lokija ali Fluent Bit.

## Kako deluje

- **Oblika vrstice.** Knjižnica pino: `level`, `time`, `msg`, `service`, `tenantId` (kjer obstaja) in
  `correlationId`. Vrstica, ki ni JSON (na primer sled sklada), ostane besedilo.
- **Oznake v Lokiju.** Loki indeksira samo oznake, zato jih je malo in so stalne: `namespace`, `app`, `tenant` in
  `job`. `correlationId` ni oznaka, ampak se išče v vrstici (`|= "<id>"`), sicer bi vsaka zahteva ustvarila nov niz.
- **Sledenje zahtevi.** `correlationId` potuje z zahtevo in z dogodki, zato ena poizvedba pokaže vse vrstice ene
  operacije po vseh storitvah. Storitev vzame id iz glave `X-Correlation-Id` ali naredi novega in ga vrne v odgovoru.
- **Saga ohrani id zahteve.** Polog in dvig si v bazi zapomnita id korelacije zahteve, ki ju je začela. Bremenitev v
  trading in dogodek, ki polog ali dvig konča, nosita ta id tudi takrat, ko ga konča webhook ponudnika ali ozadno
  opravilo minute pozneje. `causationid` pove, kaj ga je končalo: id dogodka ponudnika ali opravilo (`deposit-check`,
  `payout`). Vrstica iz časa pred tem stolpcem dobi id tistega, kar jo je končalo.
- **Revizijska sled po id.** audit hrani `correlationId` vsakega dogodka, skrbnik organizacije pa z
  `GET /v1/audit?correlationId=<id>` dobi vse dogodke ene operacije ([12](12-event-sourcing-in-cqrs.md)). Funkcija
  za izvoz pošlje svoj id korelacije z vsako stranjo, zato se izvoz najde tudi v dnevnikih storitve audit.
- **Opozorilo.** Grafana vsako minuto izvede poizvedbo
  `sum(count_over_time({namespace="prod"} |= "WithdrawalFailed" [5m]))` in sproži opozorilo, ko v zadnjih petih
  minutah najde vsaj eno vrstico. Opozorilo gre na kontaktno točko po e-pošti; ujemajoče vrstice so tudi zadnja plošča
  nadzorne plošče *Chance / Logs*.

## Analiza

- **Loki namesto Elasticsearch (ELK).** Elasticsearch indeksira vso vsebino in potrebuje več GiB pomnilnika. Loki
  indeksira le oznake, vsebino pa hrani stisnjeno, kar zadošča za naše iskanje (po storitvi, najemniku, id zahteve) in
  gre na majhno vozlišče. Cena: iskanje po prostem besedilu čez dolgo obdobje je počasnejše.
- **Fluent Bit namesto Fluentd.** Ista družina orodij, napisan v C, porabi nekaj MiB namesto nekaj sto.
- **Dnevniki na standardni izhod** namesto v datoteke ali neposredno v Loki: storitev ostane neodvisna od sistema za
  beleženje, Kubernetes pa dnevnike hrani tudi, ko Loki ne teče.
- **Malo oznak.** Vsaka nova kombinacija oznak je nov tok v Lokiju; oznaka z neomejenimi vrednostmi (id uporabnika,
  id zahteve) bi ga upočasnila.
- **Id zahteve shranjen pri pologu in dvigu** namesto novega id ob webhooku. Brez njega bi imel dogodek, ki sago
  konča, id webhooka ali opravila, in pot od klika v vmesniku do pripisa kreditov bi bila razdeljena na več poizvedb.
  Cena: stolpec v shemi vsakega najemnika (nova migracija). Id lahko izbere klicatelj, zato storitev sprejme le 1 do
  128 varnih znakov in drugega zamenja z novim.

## Dokazi

- `docker compose up` v repozitoriju observability zažene vse štiri komponente s prikazno storitvijo; obe opozorili se
  sprožita.
- `helm test` charta preveri, da Loki in Grafana odgovarjata.
- payments: dogodek, ki konča polog, ima id zahteve, ki je polog ustvarila, ne webhooka (`tests/web/webhook-api.test.ts`);
  id ostane isti od zahteve prek bremenitve do dogodka, ki konča dvig (`tests/usecases/provider-events.test.ts`), tudi
  ko polog konča ozadno opravilo (`tests/usecases/jobs.test.ts`); migracija doda stolpec obstoječim shemam
  (`tests/integration/migrations.integration.test.ts`).

## Omejitve in naslednji koraki

- Namestitev v gručo in posnetek nadzorne plošče z dnevniki prave obremenitve.
- payments naj ob neuspelem izplačilu zapiše eno vrstico `warn` z `WithdrawalFailed`, da opozorilo ni odvisno od
  stopnje beleženja drugih storitev.
- Grafana nima nastavljenega strežnika SMTP: opozorilo je vidno kot *Firing*, e-pošta se še ne pošlje.
