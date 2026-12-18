# 13. Izolacija in toleranca napak

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 6 | ✓ narejeno |

## Zahteva

Zagotovite izolacijo mikrostoritev in odpornost na napake.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Circuit Breaker in Retry | ✓ | knjižnica cockatiel pri vseh klicih med storitvami in k ponudniku |
| Sistem deluje ob napaki ene storitve | ✓ | tabela spodaj, prikaz z neuspešnim izplačilom |
| Razlaga, kako izolacija zmanjša vpliv napak | ✓ | razdelek Analiza |

## Kaj smo naredili

Vsak sinhroni klic ima časovno omejitev, odklopnik (circuit breaker) in, kjer je klic varen za ponovitev, ponovne
poskuse z naraščajočim čakanjem. Vse ostalo med storitvami gre prek dogodkov, ki počakajo v izhodni tabeli ali v
posredniku, dokler bralec ne pride nazaj. Večkorakne operacije čez več storitev so sage s kompenzacijo.

## Kako deluje

**Klici med storitvami.**

| Klic | Časovna omejitev | Ponovni poskusi | Odklopnik |
|---|---|---|---|
| payments → payment-provider | da | samo s ključem `Idempotency-Key` | da |
| payments → trading (bremenitev) | da | da, bremenitev je idempotentna po id dviga | da |
| markets → trading (financiranje) | da | da, idempotentno po id trga | da |
| market-maker → trading | da, na poskus | samo branja; postavljanje ponudb nikoli | en za vse klice, odpre se po zaporednih napakah |
| tenants → Keycloak | da, `KEYCLOAK_TIMEOUT_MS` (3 s) na poskus | da, do 3 poskusi; klici so idempotentni | da, odpre se po 5 zaporednih napakah, poskus čez 10 s |
| tenants → markets (deljena povezava) | da, `MARKETS_TIMEOUT_MS` (3 s) na poskus | da, do 3 poskusi; klic samo vpraša | da |
| audit-export → audit (prek prehoda) | da, na stran, in rok za celoten izvoz | samo ob napaki omrežja, časovni omejitvi in `502`, `503`, `504`; upošteva `Retry-After` | en za vse izvoze instance |
| prehod Traefik → storitve | povezava 5 s, glave odgovora 30 s; nato `504` | ne | ne |

Ponovni poskusi čakajo vse dlje (eksponentno) z naključnim odmikom (jitter), da se odjemalci ne sinhronizirajo.
Neidempotenten klic se ne ponovi slepo: market-maker po neuspehu znova prebere knjigo, ker so cene morda zastarele.
Omejitev prehoda (30 s) je daljša od proračuna vsake storitve za njene klice, zato počasna odvisnost konča z lastnim
odgovorom storitve, `504` prehoda pa ostane za storitev, ki obvisi ([23](23-api-gateway.md)).

**Dogodki namesto klicev.**
- *Izhodna tabela (outbox):* dogodek se zapiše v isti transakciji kot sprememba, ločen proces ga objavi. Storitev se
  zažene tudi brez posrednika; dogodki počakajo v tabeli.
- *Vhodna tabela (inbox):* bralec zapiše id dogodka v isti transakciji kot učinek in ga potrdi šele po potrditvi
  transakcije. Ponovljena dostava ne spremeni ničesar.
- *Parkirani dogodki:* dogodek, ki dvajsetkrat zapored spodleti, trading shrani v `parked_events` z razlogom in
  nadaljuje z ostalimi; `npm run parked -- --retry` ga kasneje ponovi.

**Sage s kompenzacijo.**
- *Dvig:* bremenitev v trading → izplačilo pri ponudniku. Če izplačilo spodleti, payments objavi `WithdrawalFailed`,
  trading kredite vrne in objavi `WithdrawalRefunded`, dvig postane `refunded`.
- *Odprtje trga:* `draft` → `opening` → financiranje → `open`. Zavrnjeno financiranje vrne trg v `draft`. Pri
  neznanem izidu (časovna omejitev) trg ostane `opening` in delavec klic ponavlja z istim ključem, dokler ne dobi
  dokončnega odgovora.

**Pregrade (bulkheads).** Vsaka storitev ima svojo bazo z omejenim številom povezav in svoj bazen povezav (5 na
pod), NetworkPolicy dovoli le potrebne povezave, vsak zabojnik ima omejitev pomnilnika.

**Repliki prehoda.** V produkciji tečeta Traefik in oauth2-proxy vsak v dveh replikah s PodDisruptionBudget
`minAvailable: 1`. Izpad enega poda ali posodobitev zato ne zapre edine vstopne točke ([23](23-api-gateway.md)).

**Kaj deluje, ko ena storitev ne teče.**

| Ne teče | Kaj še deluje | Kaj ne |
|---|---|---|
| markets | trgovanje na odprtih trgih (trading ima svojo kopijo trga) | novi trgi, zapiranje, razreševanje, pridružitev prek deljene povezave (`503`) |
| market-maker | nakupi proti ponudbam, ki že stojijo | osvežitev cen |
| payments | trgovanje, portfelj | pologi in dvigi |
| trading | seznam trgov, polog pri ponudniku (kredit se pripiše, ko trading spet teče) | nakupi, stanje |
| posrednik NATS | vse zahteve; dogodki čakajo v izhodnih tabelah | odziv drugih storitev na dogodke (zamik) |
| Keycloak | žetoni, ki že obstajajo (do 5 minut); tenants sprejema spremembe in jih uskladi pozneje | nova prijava |
| audit | vse; audit dohiti zamujeno iz toka (30 dni) | branje in izvoz revizijske sledi (izvoz vrne `502` ali `503`, nikoli dela datoteke) |

## Analiza

- **Izolacija meji napako na eno storitev.** Brez časovne omejitve bi počasen trading zasedel vse niti in povezave
  payments, nato še spletni vmesnik, ki čaka na payments. Odklopnik po nekaj napakah neha klicati in takoj vrne
  napako (`503 trading_unavailable`), zato klicatelj ostane odziven in odvisna storitev dobi čas, da si opomore.
- **Ponovni poskus samo, kjer je varen.** Ponovitev neidempotentne operacije (izplačilo, nakup) lahko izplača ali
  kupi dvakrat. Zato imajo vse operacije, ki premikajo kredite, ključ idempotentnosti, in ponovi se le klic s ključem.
- **Asinhronost kot izolacija.** Kar ni treba vedeti takoj, gre z dogodkom: izpad bralca ne ustavi objavitelja.
  Cena je zakasnjena konsistentnost: polog se v stanju pozna nekaj trenutkov po plačilu, zato vmesnik pokaže
  "v obdelavi".
- **Kompenzacija namesto porazdeljene transakcije.** Dvofazna potrditev čez trading, payments in ponudnika ni mogoča
  (ponudnik je zunanji) in bi zaklenila vire. Saga vsak korak potrdi lokalno in ob napaki naredi nasprotni korak.

## Dokazi

- **Prikaz kompenzacije.** Ključ izvajanja `forcePayoutFailure` (spremeni se brez ponovnega zagona,
  [14](14-upravljanje-s-konfiguracijo.md)) naredi, da payments zavrne nova izplačila. Dvig gre skozi `debited` →
  `failed` → `refunded`, krediti se vrnejo. Na dogodek `WithdrawalFailed` v dnevnikih je nastavljeno opozorilo
  ([19](19-centralizirano-belezenje.md)).
- Testi odklopnikov, ponovnih poskusov in časovnih omejitev z lažno uro; integracijski testi ponovljene dostave na
  pravem NATS in PostgreSQL.

## Omejitve in naslednji koraki

- Prikaz izpada storitve v gruči (`kubectl scale --replicas=0`) po prvi namestitvi.
- Dve repliki še za trading in markets, da posodobitev ali izpad enega poda ne prekine prometa. Repliki prehoda sta
  na enem vozlišču, dokler samodejno skaliranje gruče ne doda drugega, zato ne varujeta pred izpadom vozlišča.
