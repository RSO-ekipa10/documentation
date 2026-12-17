# 20. Zbiranje metrik

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 6 | ◐ sklad je pripravljen, storitve metrik še ne izpostavljajo |

## Zahteva

Implementirajte sistem za zbiranje metrik delovanja aplikacije.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Prometheus, Grafana ali podobno | ✓ | Prometheus in Grafana, repozitorij [observability](https://github.com/RSO-ekipa10/observability) |
| Ključne metrike (odzivnost, obremenitev) | ◐ | nadzorne plošče RED so pripravljene; storitve še nimajo `/metrics` |
| Uporaba metrik za optimizacijo | ○ | postopek je opisan, meritev po prvi namestitvi |

## Kaj smo naredili

En strežnik Prometheus zbira metrike podov, Grafana jih prikaže na treh nadzornih ploščah: pregled RED (rate,
errors, duration) vseh storitev, RED ene storitve in dnevniki. Opozorilo se sproži, ko storitev dve minuti vrača več
kot 5 % napak 5xx.

## Kako deluje

- **Dogovor za storitve.** Storitev izpostavi `GET /metrics` na vratih 9464 (prom-client): privzete metrike procesa
  Node.js, števec `http_requests_total` in histogram `http_request_duration_seconds` z oznakami `method`, `route`,
  `status_code` in `tenant`.
- **Odkrivanje.** Anotacije poda `prometheus.io/scrape`, `prometheus.io/port` in `prometheus.io/path`; ničesar ni
  treba registrirati. NetworkPolicy storitve dovoli imenski prostor `monitoring` na vratih `metrics`.
- **Oznake z omejenim številom vrednosti.** `route` je predloga poti (`/v1/markets/:id`), ne URL; `tenant` je id
  najemnika (najemnikov je malo). Nikoli id uporabnika ali trga, ker bi vsak ustvaril nov časovni niz.

## Analiza

- **RED za storitve.** Število zahtev, delež napak in trajanje so tri vprašanja, ki jih postavimo vsaki storitvi pri
  napaki: ali dobi promet, ali odgovarja pravilno, ali odgovarja dovolj hitro. Histogram trajanja omogoča percentile
  (p95, p99), ki pokažejo počasne zahteve, ki jih povprečje skrije.
- **En strežnik Prometheus** brez operatorja (Prometheus Operator) in brez dolgoročne hrambe: zadošča za eno gručo in
  porabi manj pomnilnika. Cena: brez visoke razpoložljivosti nadzora.
- **Optimizacija.** Postopek: obremenitev z orodjem k6 pred in po spremembi (na primer 20 zahtev na sekundo, 10 minut,
  dva najemnika), na nadzorni plošči najpočasnejša pot z dovolj prometa (p95), v dnevnikih iste zahteve, kje gre čas
  (ponovljene poizvedbe, manjkajoč indeks, klic v zanki), ena sprememba, ponovna meritev pod enako obremenitvijo.

## Omejitve in naslednji koraki

1. `/metrics` v vsaki storitvi.
2. Namestitev v gručo, obremenitev in izvedba optimizacije z rezultati pred in po njej (p95, p99, delež napak).
