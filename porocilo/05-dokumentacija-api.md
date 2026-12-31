# 5. Dokumentacija API

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 4 | ✓ narejeno |

## Zahteva

Ustvarite dokumentacijo za API.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| OpenAPI ali Postman za končne točke | ✓ | `contracts/openapi.yaml` (OpenAPI 3.1) v tenants, payments, audit, markets, trading, market-data, payment-provider in audit-export; shema GraphQL v market-data |
| Formati zahtev in odgovorov | ✓ | sheme v pogodbah, preverjene s testi |
| Primeri tovorov | ✓ | pri vseh telesih JSON v osmih pogodbah, teh je več kot 400; brez primera je le sedem odgovorov HTML plačilne strani; test zavrne telo brez primera |
| Sporočila o napakah za vsako storitev | ✓ | enotna oblika RFC 9457 s stalnim poljem `code` |

## Kaj smo naredili

Vsaka storitev z API-jem ima pogodbo OpenAPI 3.1, napisano pred kodo, prav tako funkcija za izvoz revizijske sledi.
market-maker API-ja nima: je bot, ki bere dogodke in kliče trading, zato ima samo pogodbo dogodkov.
Dogodki, ki jih storitev objavlja ali bere, so opisani v AsyncAPI 3.0 (`contracts/asyncapi.yaml`), pravila za
uporabnike pogodbe pa v `contracts/README.md`. Notranji API-ji (bremenitev in financiranje v trading) imajo svojo
pogodbo, ločeno od javne. Bremenitev prek gRPC ima pogodbo v Protocol Buffers
(`contracts/trading-debit.proto`, [17](17-graphql-in-grpc.md)).

Pogodbe se dajo brati v brskalniku, brez namestitve in brez gruče:

| Storitev | Kaj je v API-ju | Swagger UI | Datoteka |
|---|---|---|---|
| tenants | organizacije, člani, vloge, vabila | [odpri](https://petstore.swagger.io/?url=https://raw.githubusercontent.com/RSO-ekipa10/tenants/main/contracts/openapi.yaml) | [openapi.yaml](https://github.com/RSO-ekipa10/tenants/blob/main/contracts/openapi.yaml) |
| payments | pologi, dvigi in menjalni tečaji | [odpri](https://petstore.swagger.io/?url=https://raw.githubusercontent.com/RSO-ekipa10/payments/main/contracts/openapi.yaml) | [openapi.yaml](https://github.com/RSO-ekipa10/payments/blob/main/contracts/openapi.yaml) |
| audit | revizijska sled in njeno preverjanje | [odpri](https://petstore.swagger.io/?url=https://raw.githubusercontent.com/RSO-ekipa10/audit/main/contracts/openapi.yaml) | [openapi.yaml](https://github.com/RSO-ekipa10/audit/blob/main/contracts/openapi.yaml) |
| markets | trgi in deljene povezave | [odpri](https://petstore.swagger.io/?url=https://raw.githubusercontent.com/RSO-ekipa10/markets/main/contracts/openapi.yaml) | [openapi.yaml](https://github.com/RSO-ekipa10/markets/blob/main/contracts/openapi.yaml) |
| trading | nakup, prodaja, portfelj | [odpri](https://petstore.swagger.io/?url=https://raw.githubusercontent.com/RSO-ekipa10/trading/main/contracts/openapi.yaml) | [openapi.yaml](https://github.com/RSO-ekipa10/trading/blob/main/contracts/openapi.yaml) |
| market-data | cene in njihova zgodovina | [odpri](https://petstore.swagger.io/?url=https://raw.githubusercontent.com/RSO-ekipa10/market-data/main/contracts/openapi.yaml) | [openapi.yaml](https://github.com/RSO-ekipa10/market-data/blob/main/contracts/openapi.yaml) |
| payment-provider | plačilne seje in izplačila | [odpri](https://petstore.swagger.io/?url=https://raw.githubusercontent.com/RSO-ekipa10/payment-provider/main/contracts/openapi.yaml) | [openapi.yaml](https://github.com/RSO-ekipa10/payment-provider/blob/main/contracts/openapi.yaml) |
| audit-export | izvoz sledi v datoteko | [odpri](https://petstore.swagger.io/?url=https://raw.githubusercontent.com/RSO-ekipa10/audit-export/main/contracts/openapi.yaml) | [openapi.yaml](https://github.com/RSO-ekipa10/audit-export/blob/main/contracts/openapi.yaml) |

## Kako deluje

- **Pogodba najprej.** Pogodba nastane pred kodo; storitev, ki kliče drugo, ima med svojimi pogodbami tudi opis klicev,
  ki jih pričakuje (markets in market-maker v `contracts/outgoing/`). Kopije tujih pogodb so v `contracts/external/`.
- **Testi pogodb.** Testi preverijo, da ima vsaka pot v kodi svojo operacijo v pogodbi in obratno, ter da vsak odgovor
  ustreza shemi. Sprememba API-ja brez spremembe pogodbe zato ne gre skozi cevovod, prav tako ne sprememba, ki bi
  podrla obstoječega odjemalca ([6](06-cevovod-ci-cd.md)).
- **Primeri.** Vsako telo zahteve in odgovora v pogodbi ima cel primer z uresničljivimi vrednostmi; kjer ima en status
  več kod napak, ima vsaka svojega. Besedila napak so taka, kot jih storitev res pošlje. Vnosi revizijske sledi v
  primeru so prava veriga: bralec lahko na njih preveri pravilo zgoščenih vrednosti.
- **Napake.** Vse storitve vračajo napake kot `application/problem+json` (RFC 9457): `type`, `title`, `status`,
  `detail` in stalno polje `code` (na primer `insufficient_credits`, `market_not_open`), na katerega se lahko zanese
  odjemalec. Napaka validacije našteje napačna polja. Koda loči tudi odgovore z istim statusom: `503` pridružitve prek
  deljene povezave pove, ali ni dosegljiva storitev markets (`market_service_unavailable`) ali Keycloak
  (`identity_provider_unavailable`).
- **Napake plasti HTTP.** Tudi kar ogrodje zavrne, preden zahteva pride do kode storitve, je problem s svojo kodo in
  je v pogodbi: v tenants in payments `413 payload_too_large` (telo nad 16 KiB), `415 unsupported_media_type` (telo v
  obliki, ki je storitev ne bere, na primer obrazec) in `414` za predolg id v poti. Odjemalec tako vse napake bere na
  en način.
- **Odgovori prehoda.** 401 in 403 preverjanja žetona, 403 zaprtih poti, 429 omejevanja in 504 časovne omejitve
  vrneta Traefik in oauth2-proxy brez telesa RFC 9457; odjemalec jih loči po statusu. Odgovor vsake odprte poti
  objavi njeno omejitev v glavi `RateLimit-Policy` ([23](23-api-gateway.md)).
- **Spletni vmesnik** ima kopije pogodb in iz njih preverja meje vnosov, preden pošlje zahtevo.

## Analiza

- **OpenAPI namesto zbirke Postman.** Pogodba OpenAPI je strojno berljiva in jo testi uporabijo neposredno; zbirka
  Postman bi bila ločen opis, ki bi se razšel s kodo. Iz OpenAPI se da prikaz (Swagger UI, Redoc) ali zbirko Postman
  ustvariti po potrebi.
- **AsyncAPI za dogodke.** Dogodki so prav tako API: druge storitve se nanje zanašajo. Brez pogodbe bi se sprememba
  polja v dogodku pokazala šele kot napaka bralca.
- **Kopija tuje pogodbe s kontrolno vsoto** namesto skupne knjižnice: storitvi ostaneta neodvisni, sprememba izvirne
  pogodbe pa se opazi, ko kopija ni več enaka.

## Dokazi

- [tenants/contracts](https://github.com/RSO-ekipa10/tenants/tree/main/contracts),
  [payments/contracts](https://github.com/RSO-ekipa10/payments/tree/main/contracts),
  [trading/contracts](https://github.com/RSO-ekipa10/trading/tree/main/contracts),
  [markets/contracts](https://github.com/RSO-ekipa10/markets/tree/main/contracts),
  [market-data/contracts](https://github.com/RSO-ekipa10/market-data/tree/main/contracts) (tudi shema GraphQL),
  [audit/contracts](https://github.com/RSO-ekipa10/audit/tree/main/contracts) (tudi pravilo verige zgoščenih vrednosti
  s primerom, da jo lahko preveri kdorkoli).
- Testi pogodb v `tests/` vsake storitve; v audit-export testi držijo funkcijo enako njeni pogodbi in vsak klic
  storitve audit enak kopiji pogodbe te storitve. Funkcija vnose, ki jih prebere, preveri proti tej pogodbi tudi med
  delovanjem ([16](16-serverless-funkcija.md)).
- **Pregled z orodjem Redocly CLI**, 27. 12. 2026: vseh osem pogodb iz tabele in notranja pogodba storitve trading so po
  OpenAPI 3.1 veljavne, brez napak. Opozorila so predvsem o manjkajoči licenci, naslovu `localhost` in sondah zdravja brez
  odgovora 4xx.
- Testi primerov: telo brez primera, primer, ki ne ustreza shemi, ali napaka z napačnim naslovom ustavi cevovod. V audit
  test znova izračuna zgoščene vrednosti vnosov, v audit-export iz primera strani sledi nastaneta natanko prikazani
  datoteki CSV in JSON Lines.

## Omejitve in naslednji koraki

- Povezave zgoraj odprejo javno stran projekta Swagger. Namenjene so branju: naslov v pogodbah je lokalni zagon, klicev s
  tuje strani na naš javni naslov pa brskalnik ne dovoli.
