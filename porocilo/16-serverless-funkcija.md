# 16. Serverless funkcija

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 6 | ◐ funkcija narejena in preizkušena lokalno, v Azure še ni nameščena |

## Zahteva

Razvijte in namestite serverless funkcijo za del aplikacije.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Azure Functions, AWS Lambda ali Google Cloud Functions | ◐ | Azure Functions (Flex Consumption, programski model v4 za Node.js), repozitorij [audit-export](https://github.com/RSO-ekipa10/audit-export); v Azure še ni nameščena |
| Funkcija, ki se proži ob dogodku (npr. zahtevek HTTP) | ✓ | sprožilec HTTP `GET /api/audit-export`, preizkušen lokalno |
| Opazovanje delovanja in prilagajanje zmogljivosti glede na obremenitev | ◐ | Application Insights v `host.json`, vrstica dnevnika za vsak izvoz, skript za obremenitev; meritev v Azure še ni |

## Kaj smo naredili

Izvoz revizijske sledi: skrbnik organizacije prenese revizijsko sled svoje organizacije
([12](12-event-sourcing-in-cqrs.md)) kot eno datoteko CSV ali JSON Lines. Funkcija s skrbnikovim žetonom bere API
storitve audit stran za stranjo in sestavi datoteko. Sama ne hrani ničesar in ne odloča o dostopu.

```text
brskalnik  --GET /api/audit-export?format=csv&...  Authorization: Bearer <žeton>-->  funkcija
funkcija   --GET /v1/audit?...&limit=100&cursor=...  isti žeton, X-Correlation-Id-->  prehod --> audit
```

## Kako deluje

- **Registracija.** `src/functions/auditExport.ts` z `app.http` prijavi eno funkcijo: metoda `GET`, pot
  `audit-export` (gostitelj doda predpono `api`), `authLevel: anonymous`. Celoten potek je v `src/export.ts`, ki ne
  pozna gostitelja Functions, zato teče v testih enot.
- **Poizvedba.** Parametri so filtri `GET /v1/audit` z enakimi mejami (`type`, `from`, `to`, `correlationId`, `actor`,
  `subject`) in `format` (`csv` ali `jsonl`). Vsak drug parameter, tudi `limit` in `cursor`, je `400`: tipkarska napaka
  ne sme postati izvoz napačnih vrstic. Napaka je problem RFC 9457, ki našteje vsa napačna polja.
- **Branje po straneh.** Funkcija sledi kazalcu do konca dnevnika ali do zgornje meje vrstic (`EXPORT_MAX_ROWS`,
  privzeto 50 000). Vsaka stran ima časovno omejitev, ponovni poskus z naraščajočim čakanjem samo ob napaki omrežja,
  časovni omejitvi in odgovorih `502`, `503`, `504`, spoštuje `Retry-After` in gre skozi odklopnik, skupen vsem
  izvozom instance. Preusmeritev ne sledi, ker bi žeton nesla na drug naslov.
- **Največ 10 izvozov hkrati na instanco** (`EXPORT_CONCURRENCY`). Izvoz drži vso datoteko v pomnilniku, zato je
  naslednji takoj zavrnjen s `503 overloaded` in `Retry-After`, preden se vpraša audit. Zavrnitev ne šteje za odklopnik.
- **Odgovor o eni organizaciji.** `503 tenant_not_ready` pomeni, da dnevnik organizacije še ne obstaja, ne da audit
  ne deluje. Izvoz ga ne ponovi in ga ne šteje v odklopnik, ampak takoj vrne `503 upstream_unavailable` z
  `Retry-After` storitve audit, namesto da bi instanco držal med čakanjem. `503` storitve same
  (`identity_provider_unavailable` ali odgovor prehoda brez problema) je izpad in šteje.
- **Vsak vnos proti pogodbi.** Vsak vnos vsake strani mora imeti polja, ki jih pogodba storitve audit zahteva, v
  pravih vrstah (`seq` celo število od 1, časi v obliki date-time, zgoščeni vrednosti 64 šestnajstiških znakov, `actor`,
  `correlationId` in `causationId` besedilo ali null, `payload` prisoten). En pokvarjen vnos konča izvoz z
  `502 upstream_bad_response`, namesto da bi postal vrstica praznih celic v datoteki z odgovorom `200`.
- **Datoteka.** CSV po RFC 4180 (z zaščito pred formulami v preglednicah) ali JSON Lines, z vsemi polji vnosa, tudi
  `prevHash` in `hash`. Ime je `audit-<organizacija>-<datum>.<format>`; organizacija se iz žetona prebere šele, ko ga
  je audit sprejel, in samo za ime datoteke.
- **Datoteka ni nikoli videti cela, če ni.** Funkcija prebere vse strani, preden pošlje prvi bajt. Napaka na katerikoli
  strani ali pretečen rok (`EXPORT_DEADLINE_MS`, privzeto 180 s) da problem, nikoli dela datoteke. Datoteko lahko
  skrajša le zgornja meja, kar povedo glave `X-Export-Truncated` in `X-Export-Rows` ter ime, ki se konča s
  `-truncated`.
- **Rok.** Rok izvoza (180 s) je pod časovno omejitvijo funkcije v `host.json` (225 s), ta pa pod 230 s, po katerih
  platforma prekine vsako zahtevo HTTP.
- **Opazovanje.** `host.json` pošilja dnevnike in telemetrijo zahtev v Application Insights; vzorčenje nikoli ne
  izpusti zahtev in izjem. Vsak izvoz zapiše eno vrstico: število vrstic in strani, ali je skrajšan, trajanje, imena
  filtrov in id korelacije, nikoli žetona ali vrednosti filtrov. Po istem id korelacije se izvoz najde tudi v
  dnevnikih storitve audit ([19](19-centralizirano-belezenje.md)).
- **Lokalni zagon.** `npm run local` zažene majhen strežnik Node, ki zahtevo preda istemu upravljalniku kot gostitelj
  Functions, s pravima objektoma `HttpRequest` in `InvocationContext` iz knjižnice `@azure/functions`. `npm run load`
  (autocannon) pošilja hkratne izvoze in izpiše odgovore po statusu ter zakasnitve (p50, p97,5, p99); cilj zunaj
  lokalnega računalnika zavrne, ker vsak izvoz v Azure stane.
- **Paket.** Za objavo ostanejo le prevedena koda, `host.json`, `package.json` z zaklenjenimi različicami in
  produkcijske odvisnosti: pred objavo `npm prune --omit=dev`, `.funcignore` pa izpusti izvorno kodo, teste, pogodbe in
  lokalne nastavitve. Vzorci v `.funcignore` se začnejo s `/`, da se ne ujemajo z datotekami v `node_modules`.

## Analiza

- **Zakaj ta funkcija.** Izvoz samo bere, zato napaka funkcije ne more pokvariti podatkov. Ni na kritični poti:
  trgovanje in plačila nikoli ne čakajo nanj. Obremenitev se spreminja (izvoz je redek, a lahko hkrati izvaža več
  skrbnikov in dolga datoteka traja nekaj sekund), kar je primer, kjer se samodejno skaliranje od nič navzgor izplača.
- **Funkcija ali še ena storitev v gruči.** Storitev v gruči bi stalno zasedala pomnilnik vozlišča za opravilo, ki
  teče redko. Funkcija teče zunaj gruče in na Flex Consumption ne stane nič, ko nihče ne izvaža (obračuna se čas
  izvajanja, z mesečno brezplačno kvoto). Cena je hladni zagon in omejen čas zahteve, zato ima izvoz zgornjo mejo
  vrstic in rok.
- **Klic prek prehoda, z žetonom klicatelja.** Funkcija kliče javni API storitve audit kot brskalnik, zato zanjo
  veljajo ista pravila prehoda in storitve (žeton, vloga, najemnik). Ne potrebuje dostopa do omrežja gruče ne baze, in
  nima nobene skrivnosti. Ključ funkcije (`authLevel: function`) bi bil druga poverilnica, ki je spletna stran ne more
  skriti, zato je funkcija anonimna, žeton pa je edino dovoljenje.
- **Celotna datoteka v pomnilniku namesto pretakanja.** Pretakan odgovor bi že poslal `200`, ko spodleti stran 40, in
  datoteka, odrezana na meji vrstice, bi bila videti cela. Cena je pomnilnik: 50 000 vrstic je nekaj deset MB, kar
  instanca s 512 MB ali več zmore, in prav za to je zgornja meja.
- **Odklopnik skupen vsem izvozom instance.** Ko audit ne odgovarja, novi izvozi takoj dobijo `503` z `Retry-After`,
  namesto da bi vsak čakal na ponovne poskuse. Napake klicatelja (napačen filter, manjkajoča vloga), `503` o eni
  organizaciji in pretečen rok izvoza ga ne odprejo, ker ni kriv audit, odklopnik pa je skupen izvozom drugih
  organizacij.
- **Preverjanje vnosov med delovanjem**, ne le v testih: pogodba storitve audit se lahko spremeni ločeno od funkcije.
  Datoteka z vrsticami praznih celic bi bila videti cela in pravilna. Cena: pregled vsakega vnosa pri vsakem izvozu
  in pravila, ki jih je treba ob spremembi pogodbe storitve audit popraviti skupaj s kopijo pogodbe.

## Dokazi

- Testi v `tests/` repozitorija audit-export: poizvedba, branje po straneh, ponovni poskusi in odklopnik, pisanje CSV
  in JSON Lines, ime datoteke, celoten izvoz in prilagoditev za gostitelja (`tests/handler.test.ts`). Lažna storitev
  audit vsako zahtevo funkcije in vsak svoj odgovor preveri proti kopiji pogodbe storitve audit, `tests/contract.test.ts`
  pa odgovore funkcije proti njeni pogodbi `contracts/openapi.yaml`. `tests/upstream.test.ts` preveri, da se
  `503 tenant_not_ready` vpraša enkrat in odklopnika ne odpre za druge organizacije, ter da se preveri vsak vnos
  strani, ne le prvi.
- Skozi lokalnega gostitelja: `401` brez žetona (navzgor ne gre nič), `400` za `limit=5`, `502 upstream_unreachable`
  po ponovnih poskusih, ko audit ni dosegljiv.
- `npm run load` proti lokalnemu gostitelju in nadomestni storitvi audit: pokaže le, da skript deluje, ne zmogljivosti
  v Azure.

## Omejitve in naslednji koraki

1. Namestitev v Azure: aplikacija funkcij na Flex Consumption, nastavitev `AUDIT_API_BASE_URL`, CORS za izvor
   spletnega vmesnika. Ukazi so pripravljeni v README repozitorija, a še niso bili izvedeni, ker ustvarijo plačljive
   vire.
2. Preizkus z obremenitvijo v Azure: začetek z nizko zgornjo mejo instanc, nato opazovanje trajanja, napak, števila
   instanc in odgovorov `503` v Application Insights, prilagoditev najvišjega števila instanc, pomnilnika instance ali
   hkratnih zahtev na instanco in ponovna meritev pod enako obremenitvijo.
3. Ali sloj CORS platforme prepusti glave, ki jih funkcija izpostavi (`Content-Disposition`, `X-Export-Truncated`),
   se vidi šele na nameščeni aplikaciji.
4. Izvoz od konca do konca proti zagnani storitvi audit še ni bil narejen; z orodjem Azure Functions Core Tools
   funkcija še ni tekla.
5. Gumb za izvoz na strani revizijske sledi spletnega vmesnika ([15](15-graficni-vmesnik.md)) je narejen in pokliče
   funkcijo, ko je njen naslov nastavljen; skupaj z nameščeno funkcijo še ni bil preizkušen.
