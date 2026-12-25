# 17. GraphQL in gRPC

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 5 | ◐ storitve imajo oboje, spletna stran GraphQL še ne uporablja |

## Zahteva

Uporabite GraphQL in gRPC za komunikacijo med storitvami.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| GraphQL za poizvedovanje po podatkih v eni mikrostoritvi | ✓ | [market-data](https://github.com/RSO-ekipa10/market-data), `POST /v1/market-data/graphql` |
| gRPC za komunikacijo med dvema storitvama | ✓ | [payments](https://github.com/RSO-ekipa10/payments) → [trading](https://github.com/RSO-ekipa10/trading), bremenitev ob dvigu |
| Prikaz obeh v aplikaciji | ◐ | dvig v denarnici (gRPC); stran trga (GraphQL) še ne |

## Kaj smo naredili

Ko uporabnik dvigne denar, mora payments pred izplačilom vzeti kredite pri tradingu. Ta klic gre prek gRPC:
`chance.trading.v1.Debits/DebitCredits` na vratih 8082, znotraj gruče prek HTTP/2 brez TLS.

market-data na svoje tri poizvedbe (seznam trgov, en trg, zgodovina cen) odgovarja tudi prek GraphQL.

## Kako deluje

### gRPC: bremenitev ob dvigu

- **Pogodba.** [`trading-debit.proto`](https://github.com/RSO-ekipa10/trading/blob/main/contracts/trading-debit.proto)
  našteje sporočila in vse statuse ter pove, kateri so dokončni. payments ima njeno natančno kopijo, test pa primerja
  kontrolno vsoto. V cevovodu tradinga `buf breaking` zavrne spremembo, ki bi podrla starejšega odjemalca
  ([6](06-cevovod-ci-cd.md)).
- **Dostop.** V metapodatku `authorization` gre isti žeton storitve kot pri REST; trading sprejme samo odjemalca
  `payments`. Prehod teh vrat ne usmerja, NetworkPolicy pa jih dovoli le podom payments.
- **Nikoli dvakrat.** gRPC in REST izvedeta isti primer uporabe z istim zapisom po id dviga, zato ponovitev prek drugega
  protokola vrne shranjeni izid. Dokončna sta samo dva odgovora: bremenitev je uspela ali pa kreditov ni dovolj. Po vsakem
  drugem dvig počaka in opravilo vpraša znova.
- **Odpornost** je ista kot pri klicih REST: časovna omejitev poskusa kot rok klica (deadline), ponovni poskusi s
  proračunom, odklopnik ([13](13-izolacija-in-toleranca-napak.md)). Ponavljanje v knjižnici gRPC je izklopljeno, da se
  poskusi ne množijo.
- **Vse replike dobijo klice.** gRPC drži eno dolgo povezavo, zato bi prek običajnega Service vse bremenitve končale v
  enem podu. payments zato vpraša Service brez lastnega naslova (headless) `trading-grpc`, poveže se z vsakim podom in jih
  uporablja po vrsti (`round_robin`). trading povezavo po približno petih minutah konča, da odjemalec opazi nove pode.
- **Zdravje.** Strežnik ima standardno storitev `grpc.health.v1.Health`; med zaustavljanjem vrne `NOT_SERVING`.
- **Preklop nazaj.** `TRADING_DEBIT_TRANSPORT=rest` vrne klic na REST.

### GraphQL: branje v market-data

- **Shema** je v [`schema.graphql`](https://github.com/RSO-ekipa10/market-data/blob/main/contracts/graphql/schema.graphql).
  Poizvedbe `markets`, `market` in `history` uporabljajo iste primere uporabe, žetone in pravila najemnikov kot REST.
- **Samo branje.** market-data je bralni model ([12](12-event-sourcing-in-cqrs.md)), zato mutacij ni.
- **Brez poizvedbe za vsak trg.** Zgodovine cen za celo stran trgov prebere ena poizvedba v bazi.
- **Omejitve.** Poizvedbo, ki je pregloboka, predraga ali prevelika, storitev zavrne, še preden jo izvede.

## Analiza

- **gRPC samo za notranji klic.** Pogodba je stroga, rok klica je del protokola, sporočilo je majhno. Brskalnik ga ne more
  klicati neposredno, zato zunanji API ostaja REST. Cena: ena vrata in en Service več, porazdelitev klicev mora urediti
  odjemalec, za razhroščevanje pa potrebujemo orodje, kot je grpcurl.
- **REST smo obdržali.** Storitvi sta se zato lahko preklopili ena za drugo, preklop pa ostane varovalka, dokler gRPC ne
  preživi prvih tednov. Cena: dve pogodbi za isto operacijo.
- **Privzete nastavitve gRPC niso dovolj.** Po daljšem izpadu bi knjižnica pred novo povezavo čakala do dve minuti. Zato po
  klicu brez povezave naslednji takoj vzpostavi novo.
- **GraphQL v eni storitvi.** Stran trga potrebuje naenkrat podatke trga, zadnjo ceno in zgodovino; z eno poizvedbo izbere
  natanko ta polja. Združevanja več storitev (federacijski prehod) ne potrebujemo. Cena: predpomnjenje na ravni HTTP je
  težje kot pri REST, ena zahteva pa lahko zahteva veliko več dela, zato so potrebne omejitve.

## Dokazi

- Preizkus payments s pravo storitvijo trading (dve instanci, PostgreSQL) v Dockerju, 23. 12. 2026:

  | Preizkus | Izid |
  |---|---|
  | ista bremenitev dvakrat, tudi prek drugega protokola | krediti vzeti enkrat |
  | premalo kreditov | dokončna zavrnitev, tudi po dopolnitvi stanja |
  | žeton druge storitve | `PERMISSION_DENIED`, brez ponovitve |
  | ustavitev ene instance med 2456 bremenitvami | ena je videla napako in uspela v drugem poskusu; nobena izgubljena ali podvojena |
  | trading minuto nedosegljiv | prva bremenitev 2,6 s po vrnitvi, vse natanko enkrat |

- payments: `tests/adapters/trading-grpc-client.test.ts` in `tests/adapters/trading-grpc-connection.test.ts`.
- trading: `tests/web/grpc-debits.test.ts` (pravi odjemalec in strežnik prek HTTP/2), `tests/web/grpc-health.test.ts` in
  `tests/contracts/grpc-contract.test.ts`.
- market-data: `tests/web/graphql.test.ts`, `tests/web/graphql-limits.test.ts` in `tests/contracts/graphql.test.ts`.

## Omejitve in naslednji koraki

- payments in trading v AKS tečeta s to nastavitvijo, dviga pa tam še ni bilo. Preveriti je treba klic in iskanje podov prek
  DNS gruče.
- market-data v AKS še ni nameščena.
- Na novo dodan pod dobi prvo bremenitev šele, ko se konča ena od obstoječih povezav (izmerjeno 4 min 22 s).
- Poizvedbo GraphQL uporabiti na strani trga.
