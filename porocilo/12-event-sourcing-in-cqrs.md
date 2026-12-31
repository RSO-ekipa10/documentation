# 12. Event sourcing in CQRS

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 6 | ✓ narejeno |

## Zahteva

Implementirajte vzorca Event Sourcing in CQRS.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Event Sourcing za sledenje sprememb podatkov | ✓ | knjiga (ledger) kreditov in delnic v [trading](https://github.com/RSO-ekipa10/trading) |
| CQRS za ločena modela branja in pisanja | ✓ | v trading ločeni projekciji; samostojna bralna modela v [market-data](https://github.com/RSO-ekipa10/market-data) (trgi in cene) in [audit](https://github.com/RSO-ekipa10/audit) (revizijska sled) |
| Ponovno predvajanje dogodkov za obnovo stanja | ✓ | ukaz `npm run replay` v trading in market-data |

## Kaj smo naredili

Krediti in delnice niso shranjeni kot števila, ki se spreminjajo. Vsak premik je dogodek, dodan v knjigo, ki se ne
spreminja, samo dopolnjuje. Stanje računa in pozicije so projekcija teh dogodkov in se dajo kadarkoli znova izračunati.

Revizijska sled je samostojen bralni model. Storitev audit iz dogodkov vseh storitev, ki objavljajo, gradi dnevnik
vsake organizacije v svoji bazi, skrbnik organizacije pa ga bere prek njenega API-ja, tudi na strani *Audit log*
spletnega vmesnika ([15](15-graficni-vmesnik.md)). Ukazi gredo v storitve, ki dogodke objavijo; audit nima nobene poti
za pisanje in ne kliče nobene storitve.

Drugi samostojni bralni model je market-data: iz dogodkov storitev markets in trading gradi sezname trgov s trenutno ceno
in zgodovino cen za grafikon. Ukazov nima, piše ga samo tok dogodkov.

## Kako deluje

**Tokovi in dogodki.**
- Vsak uporabnik ima tok `account:<uporabnik>`, vsak trg tok svojega bota `bot:<trg>`. Dogodki toka imajo različice
  1, 2, 3 in tako naprej.
- Vrste dogodkov na tokovih uporabnikov: `CreditsGranted`, `DepositCredited`, `WithdrawalDebited`,
  `WithdrawalRefunded`, `MarketFundingPaid`, `SharesBought`, `SharesSold`, `PositionSettled`, `PositionRefunded`,
  `HoldingsReturned`. Na tokovih bota: `BotFunded`, `BotSharesSold`, `BotSettled`, `BotVoided`,
  `BotHoldingsReturned`.
- Ti dogodki ostanejo v storitvi. Drugim storitvam trading objavi ločene, javne dogodke (`TradeExecuted`,
  `MarketSettled`, `WithdrawalRefunded`), da notranja oblika knjige ni del pogodbe.

**Pisanje.**
- Dodajanje navede različico, na kateri pričakuje tok (optimistično zaklepanje). Različica se lahko zasede samo
  enkrat; dodajanje, ki izgubi tekmo, se odloči znova iz novega stanja, po treh poskusih pa vrne `503
  concurrent_update`.
- Dogodek s poslovnim ključem (id pologa, dviga, trga) se lahko zapiše samo enkrat, zato ponovljen dogodek ali klic
  ne knjiži dvakrat.
- Sprožilec (trigger) v bazi zavrne `UPDATE`, `DELETE` in `TRUNCATE` na tabeli knjige.
- Nakup je ena transakcija: `SharesBought` na toku kupca, `BotSharesSold` na toku bota, povečanje zaporedne številke
  posla trga in `TradeExecuted` v izhodni tabeli.

**Prodaja delnic.** Trgovec sme delnice prodati nazaj, dokler je trg odprt: `GET /v1/trading/sale-quote` pokaže,
koliko bi dobil, `POST /v1/trading/sales` proda (vse ali nič, z glavo `Idempotency-Key`).
- Prodaja S delnic ene strani je nakup S delnic druge strani iz botovih ponudb in zamenjava S parov po 1 kredit.
  Izkupiček je torej S kreditov, zmanjšanih za ceno teh delnic.
- Vse je ena transakcija z istimi zaklepi kot nakup: `SharesSold` na toku prodajalca in `BotSharesSold` za drugo
  stran na toku bota. En dogodek pokrije nakup in zamenjavo, zato lahko proda tudi trgovec brez kreditov.
- Z `minProceedsMicro` trgovec zahteva najmanjši izkupiček; če bi dobil manj, se prodaja zavrne in odgovor nosi novo
  ponudbo. Prav tako se zavrne prodaja več delnic, kot jih ima, ali več, kot jih prenesejo ponudbe bota.
- Javni dogodek je isti `TradeExecuted` z `kind: sale`, opisan kot nakup druge strani, ki premakne ceno.

**Branje.** Tabeli `accounts` in `positions` sta projekciji knjige, posodobljeni v isti transakciji kot dodajanje.
Branje stanja (portfelj, denarnica, glava strani) bere samo projekciji, ne knjige.

**Vračilo ob razveljavljenem trgu.** Trg, razrešen z INVALID, se ne izplača po delnicah: vse delnice se razveljavijo,
vsak trgovec dobi nazaj, kar je v trg vplačal, ustvarjalec pa ostanek.
- Vplačano se ne hrani posebej, izračuna se iz knjige: cena nakupov uporabnika na tem trgu, zmanjšana za izkupiček
  njegovih prodaj, in nikoli manj kot nič.
- Pred zapisom se preveri ohranitev: krediti bota in en mikrokredit za vsak par delnic morajo biti enaki financiranju
  in neto vplačilom trgovcev. Če niso, se ne spremeni nič in dogodek se po ponovljenih dostavah odloži med parkirane.
- Kdor je iz trga vzel več, kot je vplačal, dobiček obdrži. Če zato v trgu ni dovolj za vse ostale, se vračila
  sorazmerno zmanjšajo in zaokrožijo navzdol, ustvarjalec pa dobi le, kar ostane od zaokroževanja.
- Vse se zgodi v eni transakciji, v kateri trading obdela `MarketResolved`: dogodki `PositionRefunded` in `BotVoided`,
  projekciji in javni `MarketSettled` v izhodni tabeli. Isti ključi kot pri poravnavi preprečijo, da bi se trg
  obračunal dvakrat.

**Ponovno predvajanje.** `npm run replay` za vsakega najemnika prepogne dogodke vsakega toka in rezultat primerja s
shranjenima projekcijama; `--rebuild` projekciji zamenja s ponovno izračunanima. Testi primerov uporabe po vsakem
scenariju preverijo, da je projekcija enaka ponovnemu predvajanju.

**Bralni model trgov in cen (market-data).**
- Trije trajni potrošniki berejo tokove `TENANTS`, `MARKETS` in `TRADING` ([18](18-event-streaming.md)). Dogodki trgov in
  poslov se najprej zapišejo, kot so prišli, v tabelo `consumed_events` v shemi svoje organizacije, ki se samo dopolnjuje.
  V isti transakciji se posodobi bralni model.
- Bralni model sta tabeli `market_summaries` (povzetek trga) in `price_points` (zgodovina cen), v oštevilčenih različicah.
  Tabela `projection_checkpoints` pove, katera različica se bere.
- Vrstni red in ponovitve ne spremenijo izida: storitve objavljajo neodvisno, zato lahko posel pride pred odprtjem trga.
  Stanje trga sledi najvišji videni različici trga, posli pa se ločijo po trgu in zaporedni številki (`tradeSequence`).
- **Obnova med delovanjem.** `npm run replay` iz shranjenih dogodkov zgradi novo različico bralnega modela ob stari. Novi
  dogodki se medtem zapisujejo v obe. Na koncu različici primerja po trgih in branje preklopi v eni transakciji, zato nihče
  ne vidi napol zgrajenega modela. Tako pride do starih podatkov tudi sprememba pravil projekcije.
- **Starejše od tokov.** Tok hrani dogodke 30 dni. Česar market-data ni prejela, obnova ne vrne; take dogodke naloži
  `npm run backfill` iz datoteke.
- Branje gre prek REST in GraphQL ([17](17-graphql-in-grpc.md)); poti za pisanje v gruči ni.

**Bralni model revizijske sledi (audit).**
- audit bere tokove `TENANTS`, `PAYMENTS`, `MARKETS` in `TRADING`, vsakega s svojim trajnim potrošnikom, in vsak
  dogodek z veljavno ovojnico CloudEvents zapiše kot vnos v dnevnik njegove organizacije, v shemi te organizacije.
  Vnos in id dogodka v vhodni tabeli se potrdita v isti transakciji, zato ponovljena dostava ne naredi drugega vnosa.
- Vnos ima zaporedno številko `seq` (1, 2, 3 ... brez lukenj za vsako organizacijo), vrsto in vir dogodka, glavni id
  (`subject`), izvajalca (`actor`), čas dogodka, `correlationId`, `causationId` in podatke dogodka, kot so prišli.
- **Veriga zgoščenih vrednosti.** `hash` vnosa je SHA-256 nad `hash` prejšnjega vnosa in kanoničnim zapisom ostalih
  polj (urejeni ključi, brez presledkov, UTF-8). Sprememba, odstranitev ali vrinjenje vnosa pretrga verigo od tam
  naprej. Sprožilec zavrne `UPDATE`, `DELETE` in `TRUNCATE`; nič se ne briše.
- **Branje.** `GET /v1/audit` vrne vnose organizacije iz žetona, od najnovejšega, s filtri `type`, `from`, `to`,
  `correlationId`, `actor` in `subject` ter s kazalcem (cursor) za naslednjo stran. `GET /v1/audit/verify` verigo
  izračuna znova, stran za stranjo, in vrne `{valid, entries, brokenAtSeq, next}`. Obe poti zahtevata vlogo `tenant-admin`.
  Dnevnik samo raste, prehod pa na odgovor čaka 30 sekund. Ena zahteva zato preveri največ 100.000 vnosov, `next` pa pove, kje
  nadaljevati: številko zadnjega vnosa in njegov `hash`. Naslednja zahteva se začne pri vnosu, ki mora imeti prav to vrednost,
  in jo zanj izračuna še enkrat, zato deli skupaj dokažejo enako kot eno preverjanje.
  Proces izvaja največ dve preverjanji hkrati in največ eno za organizacijo, zato skrbnik ene organizacije ne zasede
  obeh mest; preverjanje čez katero od mej dobi `503 verify_busy` z glavo `Retry-After`.
- Dogodek organizacije, ki še nima dnevnika, audit negativno potrdi z zakasnitvijo in ga prebere znova, ko je
  zapisan njen `TenantCreated`. API do takrat odgovarja `503 tenant_not_ready`. Premor med poskusi zraste do 30 sekund, po
  dvajsetih poskusih pa do deset minut: posrednik da ponovljene dogodke pred novimi, zato bi več deset tisoč čakajočih dogodkov
  ene organizacije ustavilo zapisovanje za vse. Dogodek, ki ga po eni uri še ni mogoče zapisati, pokliče človeka.
- Če shema z dnevnikom izgine, audit ne naredi nove, tudi če `TenantCreated` pride še enkrat, saj se mora izguba videti. Iz istega
  razloga dnevnik brez vnosov ni veljaven: vsak se začne s svojim prvim vnosom. Napaka v dnevniku storitve pove, katero shemo je
  treba obnoviti, dogodki pa počakajo pri posredniku.
- Uporabniki so v sledi samo kot id, brez imena in naslova. Trajno pa v njej ostanejo tri besedila, ki jih napišejo ljudje:
  vprašanje trga, ime organizacije in razlog ustavitve.

## Analiza

- **Zakaj knjiga dogodkov za denar.** Pri kreditih je zgodovina pomembnejša od trenutnega stanja: vsak premik ima
  vzrok in ključ, ki prepreči dvojno knjiženje. Napako v projekciji popravimo s ponovnim izračunom, brez izgube
  podatkov. To je tudi revizijska sled, ki je ni mogoče tiho spremeniti.
- **Sinhrona projekcija.** Projekciji se posodobita v isti transakciji kot knjiga, zato uporabnik po nakupu takoj vidi
  novo stanje. Asinhrona projekcija bi bila hitrejša pri pisanju, a bi stanje za trenutek zaostajalo, kar pri denarju
  ni sprejemljivo (dvig ne sme preseči stanja).
- **Ločen bralni model za cene (CQRS).** Seznami trgov in zgodovina cen se berejo veliko pogosteje, kot se spreminjajo,
  in v drugačni obliki, kot jo potrebuje pisanje. Zato jih gradi storitev market-data iz dogodkov `MarketOpened`,
  `TradeExecuted` in drugih, s svojo kopijo dogodkov, iz katere bralni model kadarkoli zgradi znova. Cena: podatki
  zaostajajo za poslom, dokler ne pride njegov dogodek, vsak dogodek pa je shranjen še enkrat. Odjemalec, ki je pravkar
  trgoval, zaostanek reši z `afterSequence` ([17](17-graphql-in-grpc.md)).
- **Revizijska sled kot ločen bralni model** namesto branja zgodovine iz storitev samih. Tokovi v posredniku hranijo
  dogodke 30 dni, Loki dnevnike tri dni, vsaka storitev pa bi lahko svoje vrstice spremenila. audit zbere
  dogodke vseh storitev na enem mestu, jih nikoli ne briše in vanj ne piše nobena druga storitev. Branje celotne
  zgodovine, na primer preverjanje verige, obremeni samo audit, ne storitev, ki obdelujejo ukaze.
- **Cena.** Vsak nov pogled na podatke je nova projekcija; spremembe oblike dogodkov morajo ostati združljive s starimi
  dogodki, ker se ti ne spreminjajo. Vnos v revizijski sledi se pojavi šele, ko dogodek pride iz posrednika
  (zakasnjena konsistentnost), dnevnik samo raste, vnosi ene organizacije pa se zaradi zaklepa na organizacijo
  zapisujejo eden za drugim.
- **Meja varovala.** Sprožilec ustavi napake kode in orodij, ne pa nekoga z geslom lastnika tabele, ki bi sprožilec
  lahko odstranil. Ločena vloga za migracije in vloga, ki sme samo `SELECT` in `INSERT`, bi to luknjo zaprla.
- **Zato v audit še veriga zgoščenih vrednosti.** Pokaže spremembo, narejeno mimo kode, tudi z geslom lastnika.
  Ne pokaže pa prepisa, ki znova izračuna vse naslednje vrednosti, in odrezanega konca dnevnika; to odkrije le zadnja
  vrednost `hash`, shranjena drugje. Pravilo zgoščevanja je objavljeno v pogodbi storitve s primerom v Pythonu, zato
  verigo lahko preveri kdorkoli brez naše kode, tudi v izvoženi datoteki ([16](16-serverless-funkcija.md)).

## Dokazi

- Testi primerov uporabe trading s preverjanjem ponovnega predvajanja po vsakem scenariju.
- Integracijski test na pravem PostgreSQL: polog, povračilo ali poravnava, dostavljeni večkrat hkrati, spremenijo
  knjigo enkrat.
- `npm run replay` na bazi lokalnega prikaza, 27. 12. 2026: trading najde in popravi na roko spremenjeno stanje,
  market-data zgradi bralni model znova ([prikaz](#prikaz-ponovnega-predvajanja)).
- Ponovno predvajanje na pravih podatkih v AKS, 28. 12. 2026: trading je s stanji primerjal okoli 1.260 dogodkov in našel
  0 razlik. Po ponovnem zagonu enega od vozlišč jih je bilo spet 0. V market-data ukaz s stikalom `--status` pokaže, da
  se povsod bere različica 1.
- trading: prodaja (`tests/domain/sale.test.ts`, `tests/usecases/sell-shares.test.ts`,
  `tests/usecases/sales-property.test.ts`).
- trading: `tests/domain/refund-settlement.test.ts` (vračila, sorazmerno zmanjšanje in zavrnitev trga, ki se ne
  izide).
- market-data: obnova (`tests/usecases/replay-projections.test.ts`), tudi na pravem PostgreSQL
  (`tests/integration/replay.integration.test.ts`), projekcija in vrstni red dogodkov (`tests/domain/projection.test.ts`,
  `tests/usecases/record-event.test.ts`).
- market-data v AKS, 26. 12. 2026: iz približno 18.000 starejših dogodkov je zgradila enako stanje vseh 22 trgov kot v
  markets ([8](08-namestitev-v-oblak.md#dokazi)).
- audit: testi verige in mej preverjanja (`tests/domain/hash-chain.test.ts`, `tests/usecases/verify-chain.test.ts`),
  test, da nobena datoteka kode ne spreminja ali briše vnosov (`tests/adapters/append-only.test.ts`), testi poti in
  tokov proti pogodbama (`tests/contracts/contracts.test.ts`). Integracijski testi na pravem PostgreSQL in NATS
  preverijo sprožilec, verigo, ki pokaže vrstico, spremenjeno z izklopljenim sprožilcem
  (`tests/integration/migrations.integration.test.ts`, `tests/integration/store.integration.test.ts`), in štiri
  potrošnike (`tests/integration/broker.integration.test.ts`).
- `npm run e2e:local` v audit proti zagnani storitvi: pošlje dogodke dveh organizacij, preveri filtre, kazalec, ločitev
  organizacij in vloge, nato spremeni vrstico v bazi in preveri, da `verify` vrne spremenjeni vnos v `brokenAtSeq`.

### Prikaz ponovnega predvajanja

Lokalni prikaz, 27. 12. 2026, po celotnem poteku organizacije: pologi, trgovanje, izplačilo in poravnava trga. Izpisi so
iz ukazov, izpuščena je le druga organizacija, ki je brez dogodkov.

trading primerja shranjena stanja s ponovnim predvajanjem knjige. Najprej se ujemajo:

```text
$ npm run replay
tenant 01a2b92c-25ca-75f0-8436-1e62737fe18f: 16 events, 3 streams, 0 differences
```

Nato smo v bazi na roko povečali eno stanje za 100 enot (`UPDATE … SET balance_micro = balance_micro + 100000000`).
Ukaz pove, kateri tok je napačen, koliko bi moralo biti (`expected`) in koliko piše (`actual`), ter konča s kodo 1:

```text
$ npm run replay
tenant 01a2b92c-25ca-75f0-8436-1e62737fe18f: 16 events, 3 streams, 1 differences
  {"streamId":"account:8e4d8512-0c83-4ec4-86ac-45f5575c8a19","what":"balance","expected":1522692459,"actual":1622692459}
```

Z `--rebuild` stanje zapiše znova iz dogodkov, naslednji zagon ne najde razlik:

```text
$ npm run replay -- --rebuild
tenant 01a2b92c-25ca-75f0-8436-1e62737fe18f: 16 events, 3 streams, 1 differences (projections rebuilt)
  {"streamId":"account:8e4d8512-0c83-4ec4-86ac-45f5575c8a19","what":"balance","expected":1522692459,"actual":1622692459}
$ npm run replay
tenant 01a2b92c-25ca-75f0-8436-1e62737fe18f: 16 events, 3 streams, 0 differences
```

market-data ob delujoči storitvi zgradi novo različico bralnega modela, jo primerja s staro in preklopi nanjo
(`switched`) brez razlik:

```text
$ npm run replay
{"tenantId":"01a2b92c-25ca-75f0-8436-1e62737fe18f","outcome":"switched","start":"started","version":2,"applied":5,"notProjected":5,"unreadable":0,"differences":[],"rows":{"summaries":1,"points":3},"removedRows":4}
```

## Omejitve in naslednji koraki

- Dogodkov, starejših od 30 dni, v toku ni več. Če market-data pozneje gradimo znova, jih je treba uvoziti iz datoteke.
- Revizijske sledi ni mogoče zgraditi znova: tok hrani dogodke 30 dni, dnevnik pa vse od začetka. Izguba baze audit
  je zato izguba sledi, varnostne kopije ([3](03-podatkovna-baza-za-vsako-mikrostoritev.md)) so zanjo nujne.
- audit se v bazo prijavi kot lastnik svojih tabel. Ločena prijava samo za migracije bi zožila, kdo lahko obide
  sprožilec.
