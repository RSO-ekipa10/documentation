# 17. GraphQL in gRPC

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 5 | ✓ narejeno |

## Zahteva

Uporabite GraphQL in gRPC za komunikacijo med storitvami.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| GraphQL za poizvedovanje po podatkih v eni mikrostoritvi | ✓ | [market-data](https://github.com/RSO-ekipa10/market-data), `POST /v1/market-data/graphql` |
| gRPC za komunikacijo med dvema storitvama | ✓ | [payments](https://github.com/RSO-ekipa10/payments) → [trading](https://github.com/RSO-ekipa10/trading), bremenitev ob dvigu |
| Prikaz obeh v aplikaciji | ✓ | dvig v denarnici (gRPC), pregled trgov na strani `/market-data` (GraphQL) |

## Kaj smo naredili

Ko uporabnik dvigne denar, mora payments pred izplačilom vzeti kredite pri tradingu. Ta klic gre prek gRPC:
`chance.trading.v1.Debits/DebitCredits` na vratih 8082, znotraj gruče prek HTTP/2 brez TLS.

market-data na svoje tri poizvedbe (seznam trgov, en trg, zgodovina cen) odgovarja prek REST in prek GraphQL. Spletni
vmesnik prek GraphQL bere pregled trgov, drugod pa REST.

## Kako deluje

### gRPC: bremenitev ob dvigu

- **Pogodba.** [`trading-debit.proto`](https://github.com/RSO-ekipa10/trading/blob/main/contracts/trading-debit.proto)
  našteje sporočila in vse statuse ter pove, kateri so dokončni; trading datoteko naloži ob zagonu. payments ima njeno
  natančno kopijo, test pa primerja kontrolno vsoto. V cevovodu tradinga `buf breaking` zavrne spremembo, ki bi podrla
  starejšega odjemalca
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

### REST in GraphQL: branje v market-data

- **REST.** `GET /v1/market-data/markets` vrne stran trgov (ali tiste iz `ids`), `.../markets/{marketId}` en trg,
  `.../markets/{marketId}/history` pa zgodovino cen v razredih po 1, 5 ali 15 minut, 1 ali 4 ure ali 1 dan.
- **`afterSequence`.** Odjemalec, ki je pravkar trgoval, navede številko svojega posla pri trgu ali zgodovini. Dokler
  posel ni vključen, dobi `409 updating` in vpraša znova. Po nekaj sekundah bere brez številke, saj market-data ne ve,
  ali bo posel sploh še prišel.
- **Shema GraphQL** je v
  [`schema.graphql`](https://github.com/RSO-ekipa10/market-data/blob/main/contracts/graphql/schema.graphql).
  Poizvedbe `markets`, `market` in `history` uporabljajo iste primere uporabe, žetone in pravila najemnikov kot REST. Napaka
  nosi v `extensions` isto kodo in status kot problem REST.
- **Samo branje.** market-data je bralni model ([12](12-event-sourcing-in-cqrs.md)), zato mutacij ni.
- **Brez poizvedbe za vsak trg.** Trg ima tudi polje `history`. Zgodovine cen za celo stran trgov prebere ena poizvedba v
  bazi, če imajo iste argumente.
- **Pregled trgov v aplikaciji.** Stran `/market-data` za vsakih deset trgov pošlje dve stalni poizvedbi: najprej trge s
  ceno, nato zgodovine vseh desetih, vsako pod svojim vzdevkom (`h0` do `h9`). Iz njih nariše potek in izračuna
  spremembo cene v 24 urah ali 7 dneh. Zgodovina, ki spodleti, pusti trg s ceno na seznamu, stran pa pove razlog in
  znova prebere samo manjkajoče. Knjižnice za GraphQL v aplikaciji ni: poizvedbi sta zapisani v
  `src/api/market-data-graphql.ts`.
- **Omejitve.** Poizvedbo storitev zavrne, še preden jo izvede, če je:
  - globlja od 5 ravni (`GRAPHQL_MAX_DEPTH`),
  - dražja od 5000 točk (`GRAPHQL_MAX_COMPLEXITY`): vsako polje stane 1, poizvedba korena in zgodovina trga še 20,
    polja pod seznamom pa se štejejo za vsako zahtevano vrstico,
  - z več kot 20 branji (poizvedbe korena in zgodovine, vsak vzdevek posebej),
  - z več kot 200 polji in razširitvami fragmentov ali daljša od 10 000 znakov.

  Introspekcija je zunaj lokalnega zagona izklopljena.

## Analiza

- **gRPC samo za notranji klic.** Pogodba je stroga, rok klica je del protokola, sporočilo je majhno in binarno. Brskalnik
  ga ne more klicati neposredno, zato zunanji API ostaja REST. Cena: ena vrata in en Service več, porazdelitev klicev mora
  urediti odjemalec, za razhroščevanje pa potrebujemo orodje, kot je grpcurl.
- **REST smo obdržali.** Storitvi sta se zato lahko preklopili ena za drugo, preklop pa ostane varovalka, dokler gRPC ne
  preživi prvih tednov. Cena: dve pogodbi za isto operacijo, ki ju je treba ohranjati usklajeni.
- **Privzete nastavitve gRPC niso dovolj.** Po daljšem izpadu bi knjižnica pred novo povezavo čakala do dve minuti. Zato po
  klicu brez povezave naslednji takoj vzpostavi novo.
- **GraphQL v eni storitvi.** Pregled potrebuje deset trgov in deset zgodovin cen; z dvema poizvedbama izbere natanko ta
  polja, prek REST bi potreboval enajst klicev. Strani, ki bere en sam trg, REST zadošča. Združevanja več storitev
  (federacijski prehod) ne potrebujemo. Cena: predpomnjenje na ravni HTTP je težje kot pri REST, ena zahteva pa lahko
  zahteva veliko več dela, zato so potrebne omejitve.

## Dokazi

- Preizkus payments s pravo storitvijo trading (dve instanci, PostgreSQL) v Dockerju, 23. 12. 2026:

  | Preizkus | Izid |
  |---|---|
  | ista bremenitev dvakrat, tudi prek drugega protokola | krediti vzeti enkrat |
  | premalo kreditov | dokončna zavrnitev, tudi po dopolnitvi stanja |
  | žeton druge storitve | `PERMISSION_DENIED`, brez ponovitve |
  | ustavitev ene instance med 2456 bremenitvami | ena je videla napako in uspela v drugem poskusu; nobena izgubljena ali podvojena |
  | trading minuto nedosegljiv | prva bremenitev 2,6 s po vrnitvi, vse natanko enkrat |

- AKS, 26. 12. 2026: dvig je bil del prehoda celotne aplikacije v brskalniku ([8](08-namestitev-v-oblak.md#dokazi)). Chart
  storitve payments za bremenitev privzeto uporablja gRPC.
- **Bremenitve na obeh podih**, AKS, 28. 12. 2026: od 20 dvigov prek gRPC je vsak od dveh podov storitve trading dobil
  10 bremenitev. Porazdelitev `round_robin` v gruči torej deluje.
- market-data v AKS, 26. 12. 2026: cena in zgodovina sta bili prek REST in GraphQL enaki
  ([8](08-namestitev-v-oblak.md#dokazi)).
- Pregled trgov v AKS, 26. 12. 2026: stran `/market-data` je v brskalniku poslala dve poizvedbi GraphQL, obe z odgovorom
  `200`, narisala potek cene DA od 0,60 do 0,63 in pokazala isto ceno 0,63 kot REST.
- web: `tests/market-data-graphql.test.ts` in `tests/market-data-page.test.tsx` poizvedbi izvedeta nad kopijo sheme, z
  istimi omejitvami kot storitev.
- payments: `tests/adapters/trading-grpc-client.test.ts` in `tests/adapters/trading-grpc-connection.test.ts`.
- trading: `tests/web/grpc-debits.test.ts` (pravi odjemalec in strežnik prek HTTP/2), `tests/web/grpc-health.test.ts` in
  `tests/contracts/grpc-contract.test.ts`.
- market-data: `tests/web/graphql.test.ts`, `tests/web/graphql-limits.test.ts` in `tests/contracts/graphql.test.ts`.

## Omejitve in naslednji koraki

- Na novo dodan pod dobi prvo bremenitev šele, ko se konča ena od obstoječih povezav (izmerjeno 4 min 22 s).
