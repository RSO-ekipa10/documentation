# 16. Serverless funkcija

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 6 | ✓ funkcija teče v Azure od 26. 12. 2026 in je prestala dva preizkusa z obremenitvijo; med njima je platforma sama dodala drugo instanco |

## Zahteva

Razvijte in namestite serverless funkcijo za del aplikacije.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Azure Functions, AWS Lambda ali Google Cloud Functions | ✓ | Azure Functions (Flex Consumption, programski model v4 za Node.js), repozitorij [audit-export](https://github.com/RSO-ekipa10/audit-export); teče kot aplikacija `chance-audit-export` |
| Funkcija, ki se proži ob dogodku (npr. zahtevek HTTP) | ✓ | sprožilec HTTP `GET /api/audit-export`, preizkušen v Azure |
| Opazovanje delovanja in prilagajanje zmogljivosti glede na obremenitev | ✓ | pravilo skaliranja (8 izvozov na instanco, največ 5 instanc), po katerem je platforma med obremenitvijo sama dodala drugo instanco in jo pozneje opustila; dve meritvi v Azure in dve prilagoditvi med njima ([dokazi](#dokazi)) |

## Kaj smo naredili

Izvoz revizijske sledi: skrbnik organizacije prenese revizijsko sled svoje organizacije
([12](12-event-sourcing-in-cqrs.md)) kot eno datoteko CSV ali JSON Lines. Funkcija s skrbnikovim žetonom bere API
storitve audit stran za stranjo in sestavi datoteko. Sama ne hrani ničesar in ne odloča o dostopu.

```text
brskalnik  --GET /api/audit-export?format=csv&...  Authorization: Bearer <žeton>-->  funkcija
funkcija   --GET /v1/audit?...&limit=500&cursor=...  isti žeton, X-Correlation-Id-->  prehod --> audit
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
- **Čakanje na vrsto.** Prehod z enega naslova v vsaki od dveh replik sprejme 50 zahtev na sekundo, izvozi iste instance pa imajo
  skupen naslov. Stran, ki jo prehod zavrne s `429`, počaka (najprej do četrt sekunde, nato največ dve, vsakič naključno
  krajši čas, da se izvozi ne vrnejo hkrati) in poskusi znova, dokler rok izvoza dopušča. To ni izpad, zato ne šteje za odklopnik.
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
- **Datoteka.** CSV po RFC 4180 (z zaščito pred formulami v preglednicah, tudi v tistih, ki celice ločijo s podpičjem) ali JSON Lines, z vsemi polji vnosa, tudi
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
- **Namestitev.** Aplikacijo funkcij, shrambo, identiteto in dnevnike z dnevno omejitvijo naredi Terraform
  ([22](22-terraform.md)), v svoji skupini virov. Kateri commit teče, je zapisano v repozitoriju
  [deployments](https://github.com/RSO-ekipa10/deployments) (`functions/audit-export.yaml`). Ob spremembi workflow `function`
  commit zgradi, ga namesti in funkcijo vpraša od zunaj: zahteva brez žetona mora dobiti `401`, spletna stran pa jo sme klicati.
  Če to ne drži, namesti prejšnji commit. Gradnja in namestitev sta ločeni opravili: npm požene kodo nekaj sto tujih paketov, zato
  opravilo, ki gradi, nima prijave v Azure, opravilo s prijavo pa iz paketa ne požene ničesar.
- **Zmogljivost.** Instanca ima 2 GB pomnilnika in sprejme 8 izvozov hkrati, instanc je lahko največ 5. Osem je manj kot
  deset, kolikor jih dovoli funkcija sama, zato platforma doda instanco, preden bi funkcija izvoz zavrnila.
- **Lokalni zagon.** `npm run local` zažene majhen strežnik Node, ki zahtevo preda istemu upravljalniku kot gostitelj
  Functions, s pravima objektoma `HttpRequest` in `InvocationContext` iz knjižnice `@azure/functions`. `npm run load`
  (autocannon) pošilja hkratne izvoze in izpiše odgovore po statusu ter zakasnitve (p50, p97,5, p99); cilj zunaj
  lokalnega računalnika zavrne, ker vsak izvoz v Azure stane.
- **Paket.** Objavi se samo, kar funkcija potrebuje: prevedena koda, `host.json`, `package.json` in produkcijske odvisnosti v
  zaklenjenih različicah. `scripts/package.sh` jih zloži v prazno mapo in odvisnosti namesti brez njihovih namestitvenih
  skript, zato izvorna koda, testi in lokalne nastavitve v paket ne morejo priti. `scripts/try-package.sh` nato iz paketa
  res naloži funkcijo, še preden gre v Azure.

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
- **Izvoz v Azure**, 26. 12. 2026. Skrbnica je izvozila celoten dnevnik organizacije: 18.782 vnosov, v datoteki so bili vsi, z
  zgoščenimi vrednostmi vred. Trgovec je dobil `403`, zahteva brez žetona ali z izmišljenim žetonom `401`, neznan parameter `400`,
  druga organizacija pa samo svojih 47 vnosov. Isti izvoz uspe tudi s spletne strani. Po treh minutah brez zahtev je prvi
  odgovor trajal 1,5 s, naslednji okoli 50 ms.
- **Dve obremenitvi v Azure**, isti dan ob 19.42 in 20.49: osem izvozov hkrati, dvakrat po 30 s, `scripts/load.mjs`.

  | Izvoz | Meritev | Celih datotek | Zavrnjenih s `503` | p50 | p99 |
  |---|---|---|---|---|---|
  | 26 vnosov | prej | 2245 | 1140 | 67 ms | 113 ms |
  | 26 vnosov | potem | 1950 | 0 | 75 ms | 1309 ms |
  | 2000 vnosov | prej | 0 | 2914 | ni celih | ni celih |
  | 2000 vnosov | potem | 124 | 0 | 1624 ms | 4981 ms |

  Pri 26 vnosih p50 in p99 prve meritve vključujeta tudi zavrnjene. Pri prvi meritvi ozko grlo ni bila funkcija, ampak omejitev prehoda: zavrnil je 4062 zahtev, že prva zavrnjena stran pa je
  končala ves izvoz. Več instanc ali pomnilnika zato ne bi pomagalo. Funkcijo smo prilagodili dvakrat: zavrnjena stran
  [počaka na vrsto](https://github.com/RSO-ekipa10/audit-export/pull/8), stran pa ima
  [500 vnosov namesto 100](https://github.com/RSO-ekipa10/audit-export/pull/9). Pri drugi meritvi je prehod zavrnil le 65 zahtev in
  vse so po čakanju uspele. Cena je daljši najpočasnejši odgovor. Čas večjih datotek je pri drugi meritvi omejevala tudi
  povezava računalnika, ki je meril: v 30 sekundah je prejel 161 MB.
- **Število instanc med obremenitvijo**, iz Application Insights (tabela `AppRequests`):

  | Minuta | Kaj se je dogajalo | Zahtev | Instanc |
  |---|---|---|---|
  | 19.41 | posamezni izvozi | 9 | 1 |
  | 19.42 | prva obremenitev | 4674 | 2 |
  | 19.43 | njen konec | 1644 | 2 |
  | 19.46 | posamezni izvozi | 7 | 1 |
  | 20.48 | posamezni izvozi | 3 | 1 |
  | 20.49 | druga obremenitev | 1983 | 2 |
  | 20.50 | njen konec | 117 | 2 |

  Drugo instanco je platforma dodala sama, že v prvi minuti, in jo po obremenitvi spet opustila. Meje petih instanc osem
  hkratnih izvozov ni doseglo.

## Omejitve in naslednji koraki

1. Datoteka gre do brskalnika nestisnjena: celoten dnevnik z 18.927 vnosi ima 14,8 MB. Pri počasni povezavi je prenos daljši od
   branja vseh strani.
2. Ko je gruča ustavljena, funkcija odgovarja, izvoz pa se konča z `502 upstream_unreachable`, ker storitve audit ni.
