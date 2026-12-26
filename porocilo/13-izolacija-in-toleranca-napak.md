# 13. Izolacija in toleranca napak

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 6 | ✓ narejeno |

## Zahteva

Zagotovite izolacijo mikrostoritev in odpornost na napake.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Circuit Breaker in Retry | ✓ | knjižnica cockatiel pri vseh klicih med storitvami in k ponudniku |
| Sistem deluje ob napaki ene storitve | ✓ | [prikaz v AKS](#dokazi): štiri storitve, vsaka pol minute brez podov |
| Razlaga, kako izolacija zmanjša vpliv napak | ✓ | razdelek Analiza |

## Kaj smo naredili

Vsak sinhroni klic ima časovno omejitev, odklopnik (circuit breaker) in, kjer je klic varen za ponovitev, ponovne
poskuse z naraščajočim čakanjem. Storitve tenants, audit, payments in ponudnik plačil omejijo tudi število hkratnih
zahtev, prve tri čas čakanja na bazo, tenants in payments pa še število hkratnih klicev k vsaki odvisnosti in skupni
čas klica s ponovitvami. Vse ostalo med storitvami gre prek dogodkov, ki počakajo v izhodni tabeli ali v
posredniku, dokler bralec ne pride nazaj. Večkorakne operacije čez več storitev so sage s kompenzacijo.

## Kako deluje

**Klici med storitvami.**

| Klic | Časovna omejitev | Ponovni poskusi | Odklopnik |
|---|---|---|---|
| payments → payment-provider | da, `PROVIDER_TIMEOUT_MS` (3 s) na poskus | do 3 poskusi, vsak z istim ključem `Idempotency-Key` | da |
| payments → trading (bremenitev, gRPC) | da, `TRADING_TIMEOUT_MS` (3 s) na poskus; žeton storitve pred njim pod `KEYCLOAK_TIMEOUT_MS` | do 3 poskusi, bremenitev je idempotentna po id dviga | da, ločen za trading in za žeton pri Keycloaku |
| payment-provider → payments (webhook) | da, 5 s | do 8 poskusov z naraščajočim premorom; hkrati največ 5 | ne; dogodek počaka na svoj naslednji poskus |
| markets → trading (financiranje) | da | da, idempotentno po id trga | da |
| market-maker → trading | da, na poskus | samo branja; postavljanje ponudb nikoli | en za vse klice, odpre se po zaporednih napakah |
| tenants → Keycloak | da, `KEYCLOAK_TIMEOUT_MS` (3 s) na poskus | da, do 3 poskusi; klici so idempotentni | da |
| tenants → markets (deljena povezava) | da, `MARKETS_TIMEOUT_MS` (3 s) na poskus samo za vprašanje; žeton storitve pred njim pod `KEYCLOAK_TIMEOUT_MS` | da, do 3 poskusi; klic samo vpraša | da, ločen za markets in za žeton pri Keycloaku |
| audit-export → audit (prek prehoda) | da, na stran, in rok za celoten izvoz | samo ob napaki omrežja, časovni omejitvi in `502`, `503`, `504`; upošteva `Retry-After`; `503 tenant_not_ready` ene organizacije nikoli | en za vse izvoze instance; šteje samo izpade storitve audit |
| prehod Traefik → storitve | povezava 5 s, glave odgovora 30 s; nato `504` | ne | ne |

Ponovni poskusi čakajo vse dlje (eksponentno) z naključnim odmikom (jitter), da se odjemalci ne sinhronizirajo.

**Vrstni red zaščit pri odhodnem klicu** (tenants, payments; od zunaj navznoter):

| Zaščita | Privzeto | Ko se sproži |
|---|---|---|
| pregrada (bulkhead) | 10 hkratnih klicev na odvisnost, brez vrste | naslednji klic je takoj zavrnjen; ne ponovi se in ne šteje za odklopnik |
| ponovni poskusi s proračunom | največ 3, premor od 250 ms do 2 s z naključnim odmikom, nikoli prej kot `Retry-After`; po 6 s se ne začne nov | samo ob napaki omrežja, časovni omejitvi, `429` in `5xx` |
| odklopnik | odpre se, ko spodleti več kot polovica zadnjih 20 poskusov (od petega naprej); po 10 s odločita dva poskusna klica | klic takoj konča kot nedosegljiva odvisnost |
| časovna omejitev poskusa | 3 s | poskus šteje kot neuspešen |

Pregrada je zunaj odklopnika: knjižnica zavrnitev znotraj njega v polodprtem stanju šteje kot uspeh in bi ga zaprla.
Števila so nastavitve (`OUTGOING_*`), ne konstante v kodi.

**Vhod v storitev.** Storitev obdeluje največ 100 zahtev hkrati; naslednjo takoj zavrne s `503 overloaded` in
`Retry-After`, prav tako kadar zanka dogodkov zaostaja za več kot 500 ms. V tenants, payments in audit sme ena
organizacija zasesti največ polovico teh mest, naslednja njena zahteva dobi `429` ([10](10-vecnajemnistvo.md)).
Zahteva zasede mesto šele, ko je prispela v celoti, zato ga napol poslana ne drži. Preverjanji zdravja nista nikoli
zavrnjeni.

**Baza.** Poizvedba ima 5 s, neaktivna transakcija najmanj 10 s. PostgreSQL to omejitev uveljavlja sam, zato
zamrznjena baza ne uveljavi ničesar: gonilnik po dodatni sekundi obupa in povezavo zapre. Nedosegljiva ali zasedena baza
je `503 database_unavailable` z `Retry-After`, ne `500`.

**Zadnja znana vrednost.** Podpisne ključe ponudnika identitet storitev osvežuje v ozadju in jih ob izpadu uporablja še
največ eno uro. Žeton z znanim ključem zato ne čaka in ni zavrnjen, dokler velja.

**Spletni vmesnik.** Zahteva ima 35 s (nekaj več kot prehod), zahteva k ponudniku identitet 10 s. Podaljšanje seje se
začne minuto pred iztekom žetona in se ob izpadu ponovi do petkrat; sejo konča samo zavrnitev. Stran, ki se pri izrisu
pokvari, zamenja sporočilo, meni in druge strani delajo naprej.
Neidempotenten klic se ne ponovi slepo: market-maker po neuspehu znova prebere knjigo, ker so cene morda zastarele.
Omejitev prehoda (30 s) je daljša od proračuna vsake storitve za njene klice, zato počasna odvisnost konča z lastnim
odgovorom storitve, `504` prehoda pa ostane za storitev, ki obvisi ([23](23-api-gateway.md)).

**Dogodki namesto klicev.**
- *Izhodna tabela (outbox):* dogodek se zapiše v isti transakciji kot sprememba, ločen proces ga objavi. Storitev se
  zažene tudi brez posrednika; dogodki počakajo v tabeli.
- *Vhodna tabela (inbox):* bralec zapiše id dogodka v isti transakciji kot učinek in ga potrdi šele po potrditvi
  transakcije. Ponovljena dostava ne spremeni ničesar.
- *Parkirani dogodki:* dogodek, ki dvajsetkrat zapored spodleti, trading shrani v `parked_events` z razlogom in
  nadaljuje z ostalimi; `npm run parked -- --retry` ga kasneje ponovi. Enako dela market-data; sporočilo, ki ga nobena
  dostava ne bi mogla shraniti, parkira takoj.

**Sage s kompenzacijo.**
- *Dvig:* bremenitev v trading → izplačilo pri ponudniku. Če izplačilo spodleti, payments objavi `WithdrawalFailed`,
  trading kredite vrne in objavi `WithdrawalRefunded`, dvig postane `refunded`.
- *Odprtje trga:* `draft` → `opening` → financiranje → `open`. Zavrnjeno financiranje vrne trg v `draft`. Pri
  neznanem izidu (časovna omejitev) trg ostane `opening` in delavec klic ponavlja z istim ključem, dokler ne dobi
  dokončnega odgovora.

**Pregrade (bulkheads).** Vsaka storitev ima svojo bazo z omejenim številom povezav in svoj bazen povezav (5 na pod),
NetworkPolicy dovoli le potrebne povezave (v AKS jo uveljavlja Cilium, [10](10-vecnajemnistvo.md)), vsak zabojnik ima
omejitev pomnilnika. Kjer si organizacije delijo omejen vir, ga ena ne
more zasesti sama:
- audit preveri največ dve verigi hkrati na proces in največ eno na organizacijo; preverjanje čez katero od mej dobi
  `503 verify_busy` z `Retry-After` ([12](12-event-sourcing-in-cqrs.md)).
- Odklopnik izvoza je skupen izvozom vseh organizacij, zato ga odpre samo izpad storitve audit. Odgovor o eni
  organizaciji (`503 tenant_not_ready`, njen dnevnik še ne obstaja) se ne ponovi in ne šteje: izvoz takoj vrne
  `503 upstream_unavailable` z `Retry-After`, izvozi drugih organizacij pa tečejo naprej
  ([16](16-serverless-funkcija.md)).

**Delo v ozadju v več replikah.** markets ob času zaprtja trg zapre sam, s spremembo in dogodkom `MarketClosed` kot
pri skrbnikovem zapiranju. Delavec teče v vsaki repliki, privzeto vsakih 15 sekund. Zapadli trg si vzame s
`SELECT ... FOR UPDATE SKIP LOCKED` in ga zapre v svoji transakciji, zato hkratne replike vzamejo različne trge,
nobeden ni zaprt dvakrat, po sesutju pa je trg zaprt z dogodkom ali še odprt. Trg, ki se ne zapre, poskusi ob
naslednjem prehodu in ne ustavi drugih. Ključ `AUTO_CLOSE_ENABLED` zapiranje ustavi med delovanjem
([14](14-upravljanje-s-konfiguracijo.md)).

**Repliki prehoda.** V produkciji tečeta Traefik in oauth2-proxy vsak v dveh replikah s PodDisruptionBudget
`minAvailable: 1`. Izpad enega poda ali posodobitev zato ne zapre edine vstopne točke ([23](23-api-gateway.md)).

**Napaka v novi različici.** Stari podi strežejo, dokler novi niso pripravljeni, zato različica, ki se ne postavi,
uporabnika ne doseže. web, tenants in audit začnejo posodobitev z enim poskusnim podom, ki minuto dobiva le del zahtev.
Če različica spodleti, se samodejno vrne prejšnja; v AKS smo to prikazali z namenoma pokvarjeno različico
([6](06-cevovod-ci-cd.md#dokazi)).

**Zagon vsega hkrati.** Gruča se ponoči ugasne ([8](08-namestitev-v-oblak.md)), zato se ob vklopu vse storitve
zaženejo naenkrat, tudi pred bazo, posrednikom in Keycloakom. Storitev na odvisnost počaka ali se še enkrat zažene;
vrstnega reda ne določa nihče.

**Kaj deluje, ko ena storitev ne teče.**

| Ne teče | Kaj še deluje | Kaj ne |
|---|---|---|
| markets | trgovanje na odprtih trgih (trading ima svojo kopijo trga) | novi trgi, zapiranje (tudi samodejno; po času zaprtja trading nakupov vseeno ne sprejme), razreševanje, pridružitev prek deljene povezave (`503`) |
| market-maker | nakupi proti ponudbam, ki že stojijo | osvežitev cen |
| market-data | vse drugo; po vrnitvi dohiti iz tokov (30 dni) | seznami trgov s cenami in zgodovina cen prek market-data |
| payments | trgovanje, portfelj | pologi in dvigi |
| trading | seznam trgov, polog pri ponudniku (kredit se pripiše, ko trading spet teče) | nakupi, stanje |
| posrednik NATS | vse zahteve; dogodki čakajo v izhodnih tabelah | odziv drugih storitev na dogodke (zamik) |
| Keycloak | žetoni, ki že obstajajo (do 5 minut), tudi ko bi bilo treba ključe osvežiti; tenants sprejema spremembe in jih uskladi pozneje | nova prijava; pridružitev prek deljene povezave, ko tenants nima veljavnega žetona za markets (`503 identity_provider_unavailable`) |
| audit | vse; audit dohiti zamujeno iz toka (30 dni) | branje in izvoz revizijske sledi (izvoz vrne `502` ali `503`, nikoli dela datoteke) |

### Spusti ali zavrne, ko ne more odločiti

Kadar preverjanje samo ne dobi odgovora, mora biti vnaprej jasno, ali zahtevo spusti naprej ali jo zavrne. Pravice in denar
vedno zavrnejo; kar je le spremljanje ali obveščanje, delovanja ne ustavi.

| Preverjanje | Brez podatka | Zakaj |
|---|---|---|
| podpis žetona | velja zadnji znani ključ, največ eno uro; brez njega `503` | kratek izpad ne odjavi nikogar, neznan žeton pa nikoli ne velja |
| prijava na prehodu (oauth2-proxy) | zavrne | zahteva brez preverjenega žetona ne sme do storitve |
| pridružitev prek deljene povezave (vpraša markets) | zavrne s `503` | članstvo je pravica |
| bremenitev pri tradingu brez odgovora | izplačila ni; dvig čaka in opravilo vpraša znova | denar gre ven šele po potrjeni bremenitvi |
| število novih organizacij na uporabnika | zavrne s `503`, ker brez baze nove organizacije ni | omejitev in zapis sta v isti transakciji |
| `ORDERS_ENABLED` z neveljavno vrednostjo | obdrži prejšnjo; ob zagonu ustavi naročila | tipkarska napaka ne sme sprostiti ustavljenega trgovanja |
| datoteka zastavic, ki manjka ali je neveljavna | velja zadnja veljavna; ob zagonu privzete vrednosti (pologi in izplačila dovoljeni) | pokvarjena datoteka ne sme ustaviti plačil, ki delujejo |
| `AUTO_CLOSE_ENABLED` z neveljavno ali prazno vrednostjo | samodejno zapiranje izklopi in zapiše napako; ob zagonu se storitev z neveljavno vrednostjo v okolju ne zažene | kdor spreminja stikalo, ga praviloma želi ustaviti |
| vračila trga INVALID, ki se s knjigo ne izidejo | ne spremeni ničesar, dogodek se odloži med parkirane | vračilo ne sme ustvariti ali uničiti kreditov |
| objava dogodka, revizijska sled, metrike, dnevniki | spusti; dogodek počaka v izhodni tabeli | uporabnik zaradi njih ne sme čakati |

## Analiza

- **Izolacija meji napako na eno storitev.** Brez časovne omejitve bi počasen trading zasedel vse niti in povezave
  payments, nato še spletni vmesnik, ki čaka na payments. Odklopnik po nekaj napakah neha klicati in takoj vrne
  napako (`503 trading_unavailable`), zato klicatelj ostane odziven in odvisna storitev dobi čas, da si opomore.
- **Odklopnik za vsako odvisnost, ne za vsak klic.** Pridružitev prek deljene povezave potrebuje Keycloak za žeton
  storitve in markets za odgovor. Če bi zahteva za žeton tekla pod časovno omejitvijo in odklopnikom za markets, bi
  počasen Keycloak odprl odklopnik zdrave storitve markets. Zato ima vsaka odvisnost svoj odklopnik in svojo časovno
  omejitev, odgovor pa pove, katera ni dosegljiva (`market_service_unavailable` ali `identity_provider_unavailable`).
- **Skupen vir, ločene organizacije.** Odklopnik izvoza in mesti za preverjanje verige si delijo vse organizacije.
  Odklopnik, ki bi štel tudi odgovore o eni organizaciji, bi ustavil izvoz vsem; skrbnik, ki bi zasedel obe mesti, bi
  ustavil preverjanje vsem. Cena: koda mora ločiti odgovore o eni organizaciji od izpada storitve, drugo preverjanje
  iste organizacije pa mora počakati.
- **Zavrnjen klic še ni zavrnjen dvig.** Dvig se zavrne samo, če tradingu ni bilo poslano nič (odprt odklopnik ali polna
  pregrada pred prvim poskusom). Po poskusu brez odgovora bi bila bremenitev lahko že narejena, zato dvig ostane
  `requested` in opravilo v ozadju vpraša znova z istim ključem.
- **Hiter `503` namesto počasnega odgovora za vse.** Omejitev hkratnih zahtev nekaj klicateljev zavrne takoj, da so
  ostali postreženi v običajnem času. Cena: odjemalec mora `Retry-After` upoštevati, meja pa mora biti pravilno
  izbrana, zato je nastavitev.
- **Ponovni poskus samo, kjer je varen.** Ponovitev neidempotentne operacije (izplačilo, nakup) lahko izplača ali
  kupi dvakrat. Zato imajo vse operacije, ki premikajo kredite, ključ idempotentnosti, in ponovi se le klic s ključem.
- **Asinhronost kot izolacija.** Kar ni treba vedeti takoj, gre z dogodkom: izpad bralca ne ustavi objavitelja.
  Cena je zakasnjena konsistentnost: polog se v stanju pozna nekaj trenutkov po plačilu, zato vmesnik pokaže
  "v obdelavi".
- **Kompenzacija namesto porazdeljene transakcije.** Dvofazna potrditev čez trading, payments in ponudnika ni mogoča
  (ponudnik je zunanji) in bi zaklenila vire. Saga vsak korak potrdi lokalno in ob napaki naredi nasprotni korak.

## Dokazi

- **Prikaz kompenzacije v AKS**, 26. 12. 2026. Ključ izvajanja `FORCE_PAYOUT_FAILURE` (spremeni se brez ponovnega zagona,
  [14](14-upravljanje-s-konfiguracijo.md#dokazi)) naredi, da payments zavrne nova izplačila. Trgovec je 21 minut približno
  štirikrat na minuto dvignil en kredit. Na koncu je bilo njegovo stanje do kredita točno:

  | Izplačila | Pot dviga | Dvigov | Stanje po dvigu |
  |---|---|---|---|
  | delujejo | `debited` → `paid_out` (prvi v 3,4 s) | 10 | en kredit manj |
  | zavrnjena | `debited` → `failed` → `refunded` (prvi v 1,7 s) | 66 | enako kot prej |

  Denarnica ob tem napiše, da izplačilo ni uspelo in da so krediti spet na računu. Opozorilo na dogodek `WithdrawalFailed` se
  je sprožilo 9 sekund po prvem zavrnjenem izplačilu ([19](19-centralizirano-belezenje.md#dokazi)).
- **Poskus z izpadi.** Prejšnja in nova različica storitve tenants sta na enem računalniku hkrati dobivali iste zahteve,
  medtem ko smo jima jemali odvisnosti:

  | Izpad | Prej | Zdaj |
  |---|---|---|
  | Keycloak ugasnjen, ključi potrebni osvežitve (50 zahtev) | 50 × `503` | 50 × `200` |
  | Keycloak zamrznjen, ključi potrebni osvežitve (50 zahtev) | 50 × `503` po 3 s | 50 × `200`, najpočasnejša po 0,1 s |
  | baza zamrznjena (200 zahtev) | 196 × `500`, 4 brez odgovora v 20 s | 200 × `503` z `Retry-After`, najpočasnejša po 6,1 s |
  | baza pravkar znova zagnana (20 zahtev) | proces se je končal | 20 × `503`, čez 3 s spet `200` |

- **Test celotne storitve med izpadi** (`tests/outages.test.ts` v tenants, audit, payments in payment-provider): zažene
  storitev s sosedi, ki molčijo, zavračajo ali jih ni, brez Dockerja, zato teče v cevovodu. Opazi omejitev, ki je
  napisana, a nikjer vklopljena.
- **Zagon vsega hkrati** v lokalnem Kubernetesu: vsi podi ustavljeni in zagnani v istem trenutku, vse zdravo po 57 s,
  z enim ponovnim zagonom na storitev. Različica s sliko, ki ne obstaja, ni ustavila starega poda
  ([6](06-cevovod-ci-cd.md#dokazi)).
- **Prva namestitev v AKS**, 25. 12. 2026: storitve so se zagnale pred bazo, payments se je znova zagnal trikrat, trading in
  Keycloak po enkrat, nato je bilo vse zdravo brez ročnega posega ([11](11-preverjanje-zdravja.md#dokazi)).
- **Ponovni zagon baze v AKS**, 25. 12. 2026. Posodobitev je znova zagnala PostgreSQL, medtem ko je program od zunaj dvakrat na
  sekundo odprl stran in vprašal markets za deljeni trg, kar potrebuje bazo. Baze ni bilo približno 10 s. Od 264 vprašanj jih je
  12 dobilo `500`, druga pravi odgovor, najpočasnejša po čakanju; stran je odgovorila na vseh 264. Storitev se je z bazo povezala
  sama. Teh dvanajst odgovorov bi moralo biti `503` z `Retry-After`, kot to delajo tenants, payments in audit.
- **Namerni izpad v AKS**, 26. 12. 2026. Izbrisali smo pod baze, medtem ko je obiskovalec dvakrat na sekundo iskal deljeni trg:

  | Ura | Dogodek |
  |---|---|
  | 12.41.31 | pod PostgreSQL izbrisan |
  | 12.41.34 | obiskovalec prvič dobi `500` |
  | 12.41.45 | nov pod teče na istem disku |
  | 12.41.48 | spet pravilni odgovori, prvi po čakanju 2,2 s |

  Obiskovalec je napake videl 14 s. Ukrepati ni bilo treba: Kubernetes je pod postavil znova, storitve so se povezale same in
  vse so ostale pripravljene. Kar moramo popraviti, je odgovor: markets javi `500`, kot da je pokvarjena sama, pravilen pa je
  `503` z `Retry-After`.
- **Štiri storitve, ena za drugo brez podov**, AKS, 26. 12. 2026. Vsako smo za pol minute ustavili, medtem ko sta skrbnica in
  trgovec vsake tri sekunde naredila osem stvari:

  | Dejanje | brez payments | brez trading | brez markets | brez audit |
  |---|---|---|---|---|
  | odpre stran | ✓ | ✓ | ✓ | ✓ |
  | člani organizacije | ✓ | ✓ | ✓ | ✓ |
  | seznam trgov | ✓ | ✓ | `503` | ✓ |
  | nakup delnic | ✓ | `503` | ✓ | ✓ |
  | portfelj in stanje | ✓ | `503` | ✓ | ✓ |
  | začetek pologa | `503` | ✓ | ✓ | ✓ |
  | zahteva za dvig | `503` | `202`, nato `503` | ✓ | ✓ |
  | revizijska sled | ✓ | ✓ | ✓ | `503` |
  | vse spet deluje po zagonu | 5 s | 13 s | 8 s | 3 s |

  Odpove natanko tisto, kar storitev sama dela, vse drugo teče enako hitro kot prej, zavrnitev pa pride v 0,1 s. Dvig brez tradinga pokaže
  odklopnik: prvi zahtevi sta čakali do 3,6 s in bili sprejeti, za naslednjih šest je payments vedel, da je trading nedosegljiv, in jih je takoj
  zavrnil. Sprejeta dviga sta se po vrnitvi izplačala, veriga dnevnika pa je bila sekundo po vrnitvi audita cela. Stran brez tradinga pokaže trg in namesto stanja »Balance unavailable«:

  ![Stran trga, medtem ko trading ne teče](slike/brez-tradinga.png)
- **Dve različici spletne strani hkrati.** Med posodobitvijo strežeta stari in novi pod. Dokument našteje datoteke svoje
  različice (`/assets/index-<hash>.js`), naslednja zahteva brskalnika pa lahko pride do poda druge različice, ki je nima. Stran je
  takrat ostala prazna, brskalnik pa si je odgovor `404` zapomnil. Zdaj pod datoteko, ki je nima, poišče pri sosedih, odgovora o
  manjkajoči datoteki pa brskalnik ne shrani ([web #21](https://github.com/RSO-ekipa10/web/pull/21)). Med naslednjo posodobitvijo v
  AKS, 26. 12. 2026, je bilo od 1000 odprtih strani praznih dvoje, obe z odgovorom prehoda (`502` in `504`) v trenutku, ko se je
  stari pod ustavil; `404` ni bilo več. Stari pod je torej ugasnil prehitro. Zdaj pred ustavitvijo počaka pet sekund
  ([web #24](https://github.com/RSO-ekipa10/web/pull/24)), in med naslednjo posodobitvijo ob 17.11 od 659 odprtih strani ni bila
  prazna nobena.
- **Napaka, ki je sonde niso opazile**, AKS, 26. 12. 2026. Nova različica storitve audit je odgovarjala na zahteve, dogodkov pa ni
  brala: obstoječim porabnikom v NATS je hotela dati novo nastavitev z ukazom, ki obstoječega porabnika zavrne. Odkril jo je naš
  test celotne aplikacije, ker v dnevniku ni našel dogodka, ki ga je ravno povzročil.

  | Ura | Dogodek |
  |---|---|
  | 13.04 | nova različica teče, bralci dogodkov dobivajo zavrnitve |
  | 14.14 | test celotne aplikacije: 40 od 41 preverjanj, v dnevniku manjka dogodek |
  | 14.25 | popravek združen ([audit #18](https://github.com/RSO-ekipa10/audit/pull/18)) |
  | 14.28.21 | popravljena različica zapiše vseh 19 zamujenih dogodkov v 0,2 s |
  | 14.29 | 41 od 41 preverjanj, veriga dnevnika veljavna (213 vnosov) |

  Izgubljen ni noben dogodek: tok jih hrani 30 dni, porabnik pa nadaljuje tam, kjer je ostal. Testi napake prej niso opazili, ker
  se je vsak začel s praznim posrednikom; novi se začne s porabniki, ki jih je naredila prejšnja različica.
- Testi odklopnikov, ponovnih poskusov in časovnih omejitev z lažno uro; integracijski testi ponovljene dostave na
  pravem NATS in PostgreSQL.
- tenants (`tests/adapters/markets-client.test.ts`): žeton, počasnejši od časovne omejitve za markets, ne prekine
  vprašanja; napake Keycloaka pustijo odklopnik za markets zaprt in odprejo svojega.
- markets (`tests/usecases/close-due.test.ts`, `tests/adapters/auto-close-worker.test.ts`); integracijski test na
  pravem PostgreSQL preveri, da hkratni delavci istega trga ne prevzamejo dvakrat.
- audit (`tests/usecases/verify-chain.test.ts`, `tests/web/audit-api.test.ts`): drugo preverjanje iste organizacije
  dobi `verify_busy`, preverjanje druge organizacije teče.
- audit-export (`tests/upstream.test.ts`): po izvozih organizacije brez dnevnika odklopnik ostane zaprt za ostale.

## Omejitve in naslednji koraki

- Dve repliki še za trading in markets, da posodobitev ali izpad enega poda ne prekine prometa. Repliki prehoda sta lahko
  na istem vozlišču, ker chart tega ne prepove; izpad vozlišča bi takrat ustavil obe.
