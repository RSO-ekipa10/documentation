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
  operacije po vseh storitvah.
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

## Dokazi

- `docker compose up` v repozitoriju observability zažene vse štiri komponente s prikazno storitvijo; obe opozorili se
  sprožita.
- `helm test` charta preveri, da Loki in Grafana odgovarjata.

## Omejitve in naslednji koraki

- Namestitev v gručo in posnetek nadzorne plošče z dnevniki prave obremenitve.
- payments naj ob neuspelem izplačilu zapiše eno vrstico `warn` z `WithdrawalFailed`, da opozorilo ni odvisno od
  stopnje beleženja drugih storitev.
- Grafana nima nastavljenega strežnika SMTP: opozorilo je vidno kot *Firing*, e-pošta se še ne pošlje.
