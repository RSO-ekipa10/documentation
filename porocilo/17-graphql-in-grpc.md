# 17. GraphQL in gRPC

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 5 | ○ načrtovano |

## Zahteva

Uporabite GraphQL in gRPC za komunikacijo med storitvami.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| GraphQL za poizvedovanje po podatkih v eni mikrostoritvi | ○ | market-data |
| gRPC za komunikacijo med dvema storitvama | ○ | payments → trading (bremenitev ob dvigu) |
| Prikaz obeh v aplikaciji | ○ | stran trga (GraphQL), dvig v denarnici (gRPC) |

## Načrt

- **GraphQL v market-data.** Stran trga potrebuje naenkrat podatke trga, zadnjo ceno, zgodovino cen za grafikon in
  obseg trgovanja. Z eno poizvedbo GraphQL odjemalec izbere natanko polja, ki jih potrebuje, namesto več klicev REST.
  market-data je bralni model, zato GraphQL uporablja le za branje (brez mutacij).
- **gRPC za bremenitev.** Klic payments → trading ob dvigu je notranji, pogost in ima strogo pogodbo. gRPC da pogodbo
  v Protocol Buffers, binarni prenos prek HTTP/2 in časovne omejitve (deadline) kot del klica. Obstoječi notranji REST
  klic ostane, dokler gRPC ne deluje enako zanesljivo (idempotentnost po id dviga, odklopnik).

## Analiza (pričakovana)

- **GraphQL samo za branje** v eni storitvi, ker ne potrebujemo združevanja več storitev (to bi bil federacijski
  prehod). Cena: predpomnjenje na ravni HTTP je težje kot pri REST, poizvedbe pa je treba omejiti po globini in
  velikosti.
- **gRPC samo za notranji klic**, ker ga brskalnik ne kliče neposredno. Cena: prehod in NetworkPolicy morata poznati še
  ena vrata, za razhroščevanje pa potrebujemo orodje, kot je grpcurl.
