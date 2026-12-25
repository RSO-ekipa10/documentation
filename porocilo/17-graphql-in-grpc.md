# 17. GraphQL in gRPC

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 5 | ◐ gRPC deluje, GraphQL še ne |

## Zahteva

Uporabite GraphQL in gRPC za komunikacijo med storitvami.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| GraphQL za poizvedovanje po podatkih v eni mikrostoritvi | ○ | market-data |
| gRPC za komunikacijo med dvema storitvama | ✓ | payments → trading (bremenitev ob dvigu) |
| Prikaz obeh v aplikaciji | ◐ | dvig v denarnici (gRPC); stran trga (GraphQL) še ne |

## Kaj smo naredili

Ko uporabnik dvigne denar, mora payments pred izplačilom vzeti kredite pri tradingu. Ta klic gre prek gRPC:
`chance.trading.v1.Debits/DebitCredits` na vratih 8082. GraphQL v market-data še ni narejen.

## Kako deluje

- **Pogodba.** [`trading-debit.proto`](https://github.com/RSO-ekipa10/trading/blob/main/contracts/trading-debit.proto) je v
  repozitoriju trading; poleg sporočil našteje vse statuse in pove, kateri so dokončni. payments ima njeno natančno kopijo,
  test pa primerja kontrolno vsoto. V cevovodu tradinga `buf breaking` zavrne spremembo, ki bi podrla starejšega odjemalca.
- **Prijava.** V metapodatkih gre isti žeton storitve kot pri REST. trading ga preveri in sprejme samo payments.
- **Nikoli dvakrat.** Ključ je id dviga. gRPC in REST si delita isti zapis, zato ponovitev prek drugega protokola vrne
  shranjeni izid. Dokončna sta samo dva odgovora: bremenitev je uspela ali pa kreditov ni dovolj. Po vsakem drugem dvig
  počaka in opravilo vpraša znova.
- **Odpornost** je ista kot pri klicih REST: časovna omejitev poskusa kot rok klica (deadline), ponovni poskusi s
  proračunom, odklopnik ([13](13-izolacija-in-toleranca-napak.md)). Ponavljanje v knjižnici gRPC je izklopljeno, da se
  poskusi ne množijo.
- **Vse replike dobijo klice.** gRPC drži eno dolgo povezavo, zato bi prek običajnega Service vse bremenitve končale v
  enem podu. payments zato vpraša Service brez naslova (headless), poveže se z vsakim podom in jih uporablja po vrsti
  (`round_robin`). trading povezavo po petih minutah konča, da odjemalec opazi nove pode.
- **Preklop nazaj.** `TRADING_DEBIT_TRANSPORT=rest` vrne klic na REST.

## Analiza

- **gRPC samo za notranji klic.** Pogodba je stroga, rok klica je del protokola, sporočilo je majhno. Brskalnik ga ne more
  klicati neposredno, zato zunanji API ostaja REST. Cena: ena vrata več v omrežnih pravilih, za razhroščevanje pa
  potrebujemo orodje, kot je grpcurl.
- **REST smo obdržali.** Notranji API ga ima za druge klice, preklop pa je varovalka, dokler gRPC ne preživi prvih tednov.
- **Privzete nastavitve gRPC niso dovolj.** Po daljšem izpadu bi knjižnica pred novo povezavo čakala do dve minuti. Zato po
  klicu brez povezave naslednji takoj vzpostavi novo.
- **GraphQL (načrtovano)** bo samo za branje v market-data: stran trga potrebuje naenkrat podatke trga, zadnjo ceno in
  zgodovino, odjemalec pa izbere polja. Poizvedbe bo treba omejiti po globini in velikosti.

## Dokazi

- Preizkus s pravo storitvijo trading (dve instanci, PostgreSQL) v Dockerju, 23. 12. 2026:

  | Preizkus | Izid |
  |---|---|
  | ista bremenitev dvakrat, tudi prek drugega protokola | krediti vzeti enkrat |
  | premalo kreditov | dokončna zavrnitev, tudi po dopolnitvi stanja |
  | žeton druge storitve | `PERMISSION_DENIED`, brez ponovitve |
  | ustavitev ene instance med 2456 bremenitvami | ena je videla napako in uspela v drugem poskusu; nobena izgubljena ali podvojena |
  | trading minuto nedosegljiv | prva bremenitev 2,6 s po vrnitvi, vse natanko enkrat |

- payments: `tests/adapters/trading-grpc-client.test.ts` in `tests/adapters/trading-grpc-connection.test.ts`; trading:
  `tests/web/grpc-debits.test.ts`.

## Omejitve in naslednji koraki

- V AKS še ni tekel; preveriti je treba iskanje podov prek DNS gruče.
- Na novo dodan pod dobi prvo bremenitev šele, ko se konča ena od obstoječih povezav (izmerjeno 4 min 22 s).
- Narediti poizvedbo GraphQL v market-data in jo uporabiti na strani trga.
