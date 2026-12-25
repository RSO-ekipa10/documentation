# 17. GraphQL in gRPC

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 5 | ◐ gRPC strežnik v trading; odjemalec v payments in GraphQL še ne |

## Zahteva

Uporabite GraphQL in gRPC za komunikacijo med storitvami.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| GraphQL za poizvedovanje po podatkih v eni mikrostoritvi | ○ | market-data |
| gRPC za komunikacijo med dvema storitvama | ◐ | strežnik v [trading](https://github.com/RSO-ekipa10/trading); payments bremenitev še kliče prek REST |
| Prikaz obeh v aplikaciji | ○ | stran trga (GraphQL), dvig v denarnici (gRPC) |

## Kaj smo naredili

trading ponuja bremenitev ob dvigu tudi prek gRPC: storitev `chance.trading.v1.Debits`, klic `DebitCredits` na vratih
8082, znotraj gruče prek HTTP/2 brez TLS. Namenjen je storitvi payments, ki pa odjemalca še nima.

## Kako deluje

- **Pogodba.** [`contracts/trading-debit.proto`](https://github.com/RSO-ekipa10/trading/blob/main/contracts/trading-debit.proto)
  opisuje sporočila in kode napak; strežnik datoteko naloži ob zagonu. Ob pull requestu jo preveri `buf`
  ([6](06-cevovod-ci-cd.md)).
- **Ista bremenitev kot REST.** Klic izvede isti primer uporabe kot `POST /v1/internal/debits`, z isto
  idempotentnostjo po id dviga. Klic brez odgovora po eni poti se sme ponoviti po drugi in ne bremeni dvakrat.
- **Dostop.** Klicatelj pošlje žeton storitve v metapodatku `authorization`; sprejet je samo odjemalec `payments`.
  Prehod teh vrat ne usmerja, NetworkPolicy (v produkciji še izklopljena) pa jih dovoli le podom payments.
- **Razporeditev po replikah.** Ena dolga povezava HTTP/2 prek navadnega Service bi vse klice pripela na en pod. Zato
  ima chart Service brez lastnega naslova (headless) `trading-grpc`, katerega ime vrne vse pripravljene pode, odjemalec
  pa naj klice deli z `round_robin`. Strežnik povezavo po približno petih minutah konča, da odjemalec najde nove pode.
- **Preverjanje zdravja.** Strežnik ima standardno storitev `grpc.health.v1.Health`; `Check` vrne `SERVING`, med
  zaustavljanjem pa `NOT_SERVING`.

## Načrt za ostalo

- **Odjemalec v payments** s časovno omejitvijo klica (deadline), ponovnimi poskusi in odklopnikom, kot jih ima klic
  REST. Dokler ga ni, gRPC ne povezuje dveh storitev.
- **GraphQL v market-data.** Stran trga potrebuje naenkrat podatke trga, zadnjo ceno, zgodovino cen za grafikon in
  obseg trgovanja. Z eno poizvedbo GraphQL odjemalec izbere natanko polja, ki jih potrebuje, namesto več klicev REST.
  market-data je bralni model, zato GraphQL uporablja le za branje (brez mutacij).

## Analiza

- **gRPC za bremenitev.** Klic ob dvigu je notranji in ima strogo pogodbo. gRPC da pogodbo v Protocol Buffers, binarni
  prenos prek HTTP/2 in časovne omejitve kot del klica. Cena: še ena vrata in Service, porazdelitev obremenitve mora
  urediti odjemalec, za razhroščevanje pa potrebujemo orodje, kot je grpcurl.
- **REST ostane.** Obe poti si delita primer uporabe in shrambo idempotentnosti, zato se payments lahko preklopi brez
  hkratne spremembe obeh storitev. Cena: dve pogodbi za isto operacijo, ki ju je treba ohranjati usklajeni.
- **GraphQL samo za branje** v eni storitvi, ker ne potrebujemo združevanja več storitev (to bi bil federacijski
  prehod). Cena: predpomnjenje na ravni HTTP je težje kot pri REST, poizvedbe pa je treba omejiti po globini in
  velikosti.

## Dokazi

- trading: `tests/web/grpc-debits.test.ts` (pravi odjemalec in strežnik prek HTTP/2), `tests/web/grpc-health.test.ts`
  in `tests/contracts/grpc-contract.test.ts`.
- V gruči še ni preizkušeno.
