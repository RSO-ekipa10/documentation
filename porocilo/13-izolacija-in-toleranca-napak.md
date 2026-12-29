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
zahtev, vse storitve z bazo čas čakanja nanjo, tenants in payments pa še število hkratnih klicev k vsaki odvisnosti in
skupni čas klica s ponovitvami. Vse ostalo med storitvami gre prek dogodkov, ki počakajo v izhodni tabeli ali v
posredniku, dokler bralec ne pride nazaj. Večkorakne operacije čez več storitev so sage s kompenzacijo.

## Kako deluje

**Klici med storitvami.**

| Klic | Časovna omejitev | Ponovni poskusi | Odklopnik |
|---|---|---|---|
| payments → payment-provider | da, `PROVIDER_TIMEOUT_MS` (3 s) na poskus | do 3 poskusi, vsak z istim ključem `Idempotency-Key` | da |
| payments → trading (bremenitev, gRPC) | da, `TRADING_TIMEOUT_MS` (3 s) na poskus; žeton storitve pred njim pod `KEYCLOAK_TIMEOUT_MS` | do 3 poskusi, bremenitev je idempotentna po id dviga | da, ločen za trading in za žeton pri Keycloaku |
| payments → ExchangeRate-API (v ozadju) | da, `EXCHANGE_RATE_TIMEOUT_MS` (3 s) na poskus | do 3 poskusi, nato premor od 10 minut do pol dneva; vmes veljajo zadnji tečaji | da |
| payment-provider → payments (webhook) | da, 5 s | do 8 poskusov z naraščajočim premorom; hkrati največ 5 | ne; dogodek počaka na svoj naslednji poskus |
| markets → trading (financiranje) | da | da, idempotentno po id trga | da |
| market-maker → trading | da, na poskus | samo branja; postavljanje ponudb nikoli | en za vse klice, odpre se po zaporednih napakah |
| tenants → Keycloak | da, `KEYCLOAK_TIMEOUT_MS` (3 s) na poskus | da, do 3 poskusi; klici so idempotentni | da |
| tenants → markets (deljena povezava) | da, `MARKETS_TIMEOUT_MS` (3 s) na poskus samo za vprašanje; žeton storitve pred njim pod `KEYCLOAK_TIMEOUT_MS` | da, do 3 poskusi; klic samo vpraša | da, ločen za markets in za žeton pri Keycloaku |
| audit-export → audit (prek prehoda) | da, na stran, in rok za celoten izvoz | samo ob napaki omrežja, časovni omejitvi in `502`, `503`, `504`; upošteva `Retry-After`; `503 tenant_not_ready` ene organizacije nikoli | en za vse izvoze instance; šteje samo izpade storitve audit |
| prehod Traefik → storitve | povezava 0,5 s, glave odgovora 30 s; nato `504` | do 5 poskusov, samo kadar se povezava ni vzpostavila | ne |

Ponovni poskusi čakajo vse dlje (eksponentno) z naključnim odmikom (jitter), da se odjemalci ne sinhronizirajo.

**Vrstni red zaščit pri odhodnem klicu** (tenants, payments; od zunaj navznoter):

| Zaščita | Privzeto | Ko se sproži |
|---|---|---|
| pregrada (bulkhead) | v tenants 10, v payments 20 hkratnih klicev na odvisnost, brez vrste; v payments ena organizacija največ polovico | naslednji klic je takoj zavrnjen; ne ponovi se in ne šteje za odklopnik |
| ponovni poskusi s proračunom | največ 3, premor od 250 ms do 2 s z naključnim odmikom, nikoli prej kot `Retry-After`; po 6 s se ne začne nov | samo ob napaki omrežja, časovni omejitvi, `429` in `5xx` |
| odklopnik | odpre se, ko spodleti več kot polovica zadnjih 20 poskusov (od petega naprej); po 10 s odločita dva poskusna klica. Odgovor `tenant_not_ready` govori samo o eni organizaciji, zato ne šteje | klic takoj konča kot nedosegljiva odvisnost |
| časovna omejitev poskusa | 3 s | poskus šteje kot neuspešen |

Pregrada je zunaj odklopnika: knjižnica zavrnitev znotraj njega v polodprtem stanju šteje kot uspeh in bi ga zaprla.
Števila so nastavitve (`OUTGOING_*`), ne konstante v kodi.

**Vhod v storitev.** Vsaka od storitev tenants, payments, audit in payment-provider obdeluje največ 100 zahtev hkrati;
naslednjo takoj zavrne s `503 overloaded` in `Retry-After`, prav tako kadar zanka dogodkov zaostaja za več kot 500 ms. V
tenants, payments in audit sme ena organizacija zasesti največ polovico teh mest, naslednja njena zahteva dobi `429`
([10](10-vecnajemnistvo.md)). Zahteva zasede mesto šele, ko je prispela v celoti, zato ga napol poslana ne drži.
Preverjanji zdravja nista nikoli zavrnjeni.

**Omejitve na dan.** Vsaka sprememba zapiše dogodek, ki v toku ostane 30 dni, tok pa je skupen vsem organizacijam. Omejitev zahtev
na prehodu ga ne varuje: kdor bi ves dan trgoval z najmanjšimi zneski, bi tok napolnil sam. Zato v drsečih 24 urah velja: v trading
300 poslov na uporabnika in 1000 na organizacijo, v markets 50 novih trgov na organizacijo in 50 povezav za deljenje na osebo.
Naslednja zahteva dobi `429` in `Retry-After`, ponovitev z znanim ključem pa svoj prvi odgovor. Poravnave, vračila in ponudbe bota
omejitve nimajo.

**Baza.** Poizvedba ima 5 s, neaktivna transakcija najmanj 10 s. PostgreSQL to omejitev uveljavlja sam, zato zamrznjena
baza ne uveljavi ničesar: gonilnik po dodatni sekundi obupa in povezavo zapre. Nedosegljiva ali zasedena baza je v vseh
šestih storitvah z bazo `503 database_unavailable` z `Retry-After`, ne `500` (v GraphQL ista koda v napaki, v gRPC
`UNAVAILABLE`). Tak odgovor lahko pride tudi po tem, ko je bila sprememba že potrjena, zato odjemalec nakup ali prodajo
ponovi z istim `Idempotency-Key` in dobi shranjeni izid.

**Baza in delo v ozadju.** Migracije in ponovno branje dogodkov smejo trajati dlje kot zahteva, vsako s svojo
omejitvijo. Dogodek, ki v trading ali market-data spodleti samo zato, ker baze ni ali je zasedena, se nikoli ne parkira,
ampak čaka na naslednjo dostavo. Če migracija ene organizacije spodleti, to ne ustavi drugih: vseh pet storitev s
shemami organizacij jih pregleda znova 30 sekund, 2 minuti in 10 minut po zagonu.

**Zadnja znana vrednost.** Podpisne ključe ponudnika identitet storitev osvežuje v ozadju in jih ob izpadu uporablja še
največ eno uro. Žeton z znanim ključem zato ne čaka in ni zavrnjen, dokler velja.

**Spletni vmesnik.** Zahteva ima 35 s (nekaj več kot prehod), zahteva k ponudniku identitet 10 s. Podaljšanje seje se
začne minuto pred iztekom žetona in se ob izpadu ponovi do petkrat; sejo konča samo zavrnitev. Stran, ki se pri izrisu
pokvari, zamenja sporočilo, meni in druge strani delajo naprej. Kadar se odgovor na nakup ali prodajo izgubi, stran
pove, da izid ni znan, in ponudi isto zahtevo z istim ključem ([15](15-graficni-vmesnik.md)). Neidempotenten klic se ne
ponovi slepo: market-maker po neuspehu znova prebere knjigo, ker so cene morda zastarele. Omejitev prehoda (30 s) je
daljša od proračuna vsake storitve za njene klice, zato počasna odvisnost konča z lastnim odgovorom storitve, `504`
prehoda pa ostane za storitev, ki obvisi ([23](23-api-gateway.md)).

**Dogodki namesto klicev.**
- *Izhodna tabela (outbox):* dogodek se zapiše v isti transakciji kot sprememba, ločen proces ga objavi. Storitev se
  zažene tudi brez posrednika; dogodki počakajo v tabeli.
- *Vhodna tabela (inbox):* bralec zapiše id dogodka v isti transakciji kot učinek in ga potrdi šele po potrditvi
  transakcije. Ponovljena dostava ne spremeni ničesar.
- *Izgubljen tok:* posrednik, ki ostane brez diska, nima več tokov. tenants in payments po vsaki neuspeli objavi preverita, ali
  njun tok še obstaja, in ga po potrebi naredita znova. Dogodki, ki so čakali v izhodni tabeli, nato odidejo brez ponovnega
  zagona; tisti, ki so bili že objavljeni, v posredniku manjkajo.
- *Parkirani dogodki:* dogodek, ki dvajsetkrat zapored spodleti zaradi svoje vsebine, trading shrani v `parked_events` z
  razlogom in nadaljuje z ostalimi; `npm run parked -- --retry` ga kasneje ponovi. Enako dela market-data; sporočilo, ki
  ga nobena dostava ne bi mogla shraniti, parkira takoj.

**Sage s kompenzacijo.**
- *Dvig:* bremenitev v trading → izplačilo pri ponudniku. Če izplačilo spodleti, payments objavi `WithdrawalFailed`,
  trading kredite vrne in objavi `WithdrawalRefunded`, dvig postane `refunded`. Napako, ki je payments ne more popraviti sam
  (na primer izplačilo, ki je morda šlo dvakrat, bremenitev, ki ne dobi izida, polog, ki ga eno uro ne more preveriti, ali
  dvig, ki mu trading kreditov ni vrnil), označi v dnevniku z `needsPerson: true`.
- *Odprtje trga:* `draft` → `opening` → financiranje → `open`. Zavrnjeno financiranje vrne trg v `draft`. Pri
  neznanem izidu (časovna omejitev) trg ostane `opening` in delavec klic ponavlja z istim ključem, dokler ne dobi
  dokončnega odgovora.

**Pregrade (bulkheads).** Vsaka storitev ima svojo bazo z omejenim številom povezav in svoj bazen povezav (5 na pod, v
markets, trading in market-data 4), NetworkPolicy dovoli le potrebne povezave (v AKS jo uveljavlja Cilium, [10](10-vecnajemnistvo.md)), vsak
zabojnik ima omejitev pomnilnika. Kjer si organizacije delijo omejen vir, ga ena ne more zasesti sama:
- Klicev iz payments k ponudniku in v trading sme ena organizacija imeti hkrati največ polovico. Neplačanih pologov sme imeti
  200, vseh pologov in vseh dvigov pa začeti po 500 na dan ([9](09-zunanji-api.md)).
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

**Izgubljena shema.** Če organizaciji v bazi manjka shema, ji payments, audit, markets, trading in market-data ob zagonu ne
naredijo nove, prazne: ta bi izgubo skrila. Dnevnik pokliče človeka, ki shemo obnovi iz varnostne kopije, druge
organizacije pa delajo naprej.

**Stanje v Keycloaku.** tenants vsako spremembo članstva prenese v Keycloak prek svoje čakalne vrste. Enkrat na dan primerja še
vse organizacije s člani in vse člane, tudi če se ni nič spremenilo. Kar bi kdo v Keycloaku spremenil ročno ali bi vrnila obnova
njegove baze, se tako popravi samo. Organizacija brez članov je odšla in je pregled ne naredi znova. Pregled
počaka za vsemi pravimi spremembami in je razporejen čez šest ur. Organizacija, ki je v Keycloaku ni mogoče spremeniti (kdo jo je
na primer preimenoval), ne ustavi sprememb v drugih organizacijah istega člana, za njo pa dnevnik pokliče človeka.

**Dve repliki.** V produkciji tečejo Traefik, oauth2-proxy, markets in trading vsak v dveh replikah s
PodDisruptionBudget `minAvailable: 1`. Izpad enega poda ali posodobitev zato ne zapre edine vstopne točke
([23](23-api-gateway.md)) in ne ustavi trgov, nakupov in portfelja. Posodobitev zamenja pod za podom brez dodatnega
(`maxSurge: 0`, `maxUnavailable: 1`). Pri markets in trading tretji pod ne bi dobil povezav: vloga v bazi jih ima deset,
pod jih sme odpreti štiri, da dve ostaneta za ročne ukaze. Njuna charta zato več kot dveh replik
ne sprejmeta.

**Kaj pri dveh replikah teče enkrat.** Zahteve in dogodke si poda razdelita, kar sme biti narejeno samo enkrat, pa
odloči baza:

| Delo | Kako teče enkrat |
|---|---|
| objava iz izhodne tabele | objavlja pod, ki drži zaklep (advisory lock), zato vrstni red ostane |
| samodejno zapiranje trgov | vsak pod vzame drug trg (`FOR UPDATE SKIP LOCKED`) |
| ponovitev financiranja ob odprtju trga | pod si trg rezervira za 60 sekund; ključ idempotentnosti je vedno isti |
| branje dogodkov | poda si delita enega trajnega potrošnika, ponovitev zavrže vhodna tabela |
| migracije | pod zaklepom; drugi pod počaka |

Ključe izvajanja bere vsak pod zase, zato imata po spremembi do ene minute lahko različni vrednosti, na primer pri
`ORDERS_ENABLED`. market-maker ostane en sam pod: dva bi si ponudbe prepisovala. Pri posodobitvi se zato stari najprej
ustavi (`Recreate`), ponudbe na trgih medtem stojijo.

**Odjemalec baze, ki izgine.** Ko odpove vozlišče, povezav njegovih podov nihče ne zapre. PostgreSQL bi jih po privzetih
časih Linuxa držal do dve uri, z njimi pa njihove zaklepe, tudi zaklep za objavo iz izhodne tabele. Zato strežnik tihega
odjemalca po 30 sekundah začne preverjati (`tcp_keepalives_idle`, `tcp_keepalives_interval`), na potrditev poslanega odgovora
pa čaka največ 60 sekund (`tcp_user_timeout`). Zaklep je prost po približno minuti in delo prevzame drugi pod.
Cena: strežnik prekine tudi odjemalca, ki je dosegljiv, a minuto ne bere podatkov. Skripte za varnostne kopije in obnovo to
med veliko obnovo počnejo, zato to omejitev zase izklopijo.

**Napaka v novi različici.** Stari podi strežejo, dokler novi niso pripravljeni, zato različica, ki se ne postavi,
uporabnika ne doseže. web, tenants, payments in audit začnejo posodobitev z enim poskusnim podom, ki minuto dobiva le del
zahtev.
Če različica spodleti, se samodejno vrne prejšnja; v AKS smo to prikazali z namenoma pokvarjeno različico
([6](06-cevovod-ci-cd.md#dokazi)).

**Zagon vsega hkrati.** Gruča se ponoči ugasne ([8](08-namestitev-v-oblak.md)), zato se ob vklopu vse storitve
zaženejo naenkrat, tudi pred bazo, posrednikom in Keycloakom. Storitev na odvisnost počaka ali se še enkrat zažene;
vrstnega reda ne določa nihče.

**Kaj deluje, ko ena storitev ne teče.**

| Ne teče | Kaj še deluje | Kaj ne |
|---|---|---|
| markets | seznam trgov s cenami (iz market-data), trgovanje prek API-ja (trading ima svojo kopijo trga) | stran posameznega trga, novi trgi, zapiranje (tudi samodejno; po času zaprtja trading nakupov vseeno ne sprejme), razreševanje, pridružitev prek deljene povezave (`503`) |
| market-maker | nakupi proti ponudbam, ki že stojijo | osvežitev cen |
| market-data | vse drugo; po vrnitvi dohiti iz tokov (30 dni) | cene, grafikon in pregled trgov; seznam trgov pride iz markets, brez cen ([15](15-graficni-vmesnik.md)) |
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
- **Vihar na enem računalniku**, 28. 12. 2026. Preizkus
  [`run.sh storm`](https://github.com/RSO-ekipa10/infrastructure/tree/main/local/e2e#the-storm) požene vseh sedem storitev, payments,
  markets in trading po dvakrat. Šest ljudi hkrati polaga, dviguje, kupuje in prodaja, vsaka četrta zahteva gre na pot dvakrat,
  medtem pa vsako sekundo ali dve ubije eno od storitev, enkrat tudi posrednik in bazo, ponudnik plačil pa vsakih nekaj sekund
  zavrača izplačila. Preizkus si zapiše, kaj so ljudje plačali in kaj jim je bilo povedano. S tem nato primerja baze, ponudnika pa
  vpraša za vsako izplačilo. V 40 sekundah je bilo 19 izpadov in 116 izgubljenih odgovorov, na koncu pa:

  | Kaj | Izid |
  |---|---|
  | 471 plačanih pologov | vsak pripisan natanko enkrat, pravemu človeku in v celoti |
  | 262 izplačil | vsako bremenjeno enkrat in pri ponudniku plačano enkrat |
  | 80 zavrnjenih izplačil | krediti vrnjeni enkrat, pri ponudniku ni plačano nobeno |
  | 690 poslov | v knjigi natanko tisti, za katere so ljudje dobili odgovor; ponovni izračun knjige da ista stanja |
  | krediti | na računih in v delnicah natanko toliko, kolikor je bilo vplačano manj izplačano |
  | 1769 dogodkov | v revizijski sledi vsak enkrat, veriga drži; za vsak polog, dvig, posel, trg in člana je tam njegov dogodek |

  Nobena zahteva ni dobila `500` in nobena dveh različnih odgovorov. Preizkus pade tudi, če se je v viharju zgodilo premalo. Ali
  izgube zares opazi, smo preverili z namerno pokvarjenimi podatki: izgubljenim plačilom, pologom, pripisanim nekomu drugemu, in
  dvakrat izplačanim dvigom.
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
- **Ponovni zagon baze v AKS**, 25. 12. 2026. Posodobitev je znova zagnala PostgreSQL, medtem ko je program od zunaj
  dvakrat na sekundo odprl stran in vprašal markets za deljeni trg, kar potrebuje bazo. Baze ni bilo približno 10 s. Od
  264 vprašanj jih je 12 dobilo `500`, druga pravi odgovor, najpočasnejša po čakanju; stran je odgovorila na vseh 264.
  Storitev se je z bazo povezala sama. Teh dvanajst odgovorov bi moralo biti `503` z `Retry-After`, kot so to takrat že
  delali tenants, payments in audit.
- **Namerni izpad v AKS**, 26. 12. 2026. Izbrisali smo pod baze, medtem ko je obiskovalec dvakrat na sekundo iskal deljeni trg:

  | Ura | Dogodek |
  |---|---|
  | 12.41.31 | pod PostgreSQL izbrisan |
  | 12.41.34 | obiskovalec prvič dobi `500` |
  | 12.41.45 | nov pod teče na istem disku |
  | 12.41.48 | spet pravilni odgovori, prvi po čakanju 2,2 s |

  Obiskovalec je napake videl 14 s. Ukrepati ni bilo treba: Kubernetes je pod postavil znova, storitve so se povezale
  same in vse so ostale pripravljene. Napačen je bil le odgovor: markets je javila `500`, kot da je pokvarjena sama.
  Zdaj markets ([markets #22](https://github.com/RSO-ekipa10/markets/pull/22)), trading in market-data odgovorijo s
  `503` in `Retry-After`.
- **Isti izpad po popravku**, AKS, 27. 12. 2026. Pod baze je bil izbrisan ob 17.30.27, novi je bil pripravljen ob 17.30.40. V teh
  13 sekundah je obiskovalec dobil samo `503`, nobenega `500`; prvi pravilni odgovor je prišel po čakanju 1,2 s. Nobena storitev
  se ni znova zagnala, test celotne aplikacije pa je takoj zatem prestal vseh 44 preverjanj.
- **Izguba enega od dveh podov**, AKS, 27. 12. 2026. Trgovec je v brskalniku vsakih nekaj sekund kupil ali prodal delnice, skripta pa
  je obe storitvi vprašala štirikrat na sekundo:

  | Storitev | Pod izbrisan | Nov pod pripravljen |
  |---|---|---|
  | markets | 17.08.42 | 17.08.45 |
  | trading | 17.08.46 | 17.08.49 |

  Od 17.03.30 do 17.10.27 je uspelo vseh 118 poslov. Na vseh 2876 vprašanj skripte sta storitvi odgovorili, najpočasneje v 1,0 s,
  prehod pa ni vrnil nobenega `5xx`. Pod je bil izbrisan redno, zato je imel čas, da začeto delo konča.
- **Ponovni zagon enega od dveh vozlišč**, AKS, 28. 12. 2026. Na njem so tekli po en pod trading, markets, Traefika in oauth2-proxy, edini
  podi payments, payment-provider, market-data in spletnega vmesnika ter Grafana, baza in posrednik pa na drugem. Trije uporabniki so
  aplikacijo medtem uporabljali naprej:

  | Dejanje | Neuspelih od 389 | Najdlje brez uspeha |
  |---|---|---|
  | člani organizacije, revizijska sled (storitvi na drugem vozlišču) | 0 | 0 s |
  | seznam trgov, portfelj, nakup (po en pod na vsakem) | 5, 5 in 5 | 5 s, 16 s in 20 s |
  | stran, cene, polog, dvig (edini pod na tem vozlišču) | 16 do 18 | od 84 do 90 s |

  Prve napake so bile ob 10.39.46, ob 10.41.11 so bili vsi podi spet pripravljeni, brez posega. Od 371 dvigov jih je bilo 370 izplačanih,
  eden pa povrnjen. Stanja vseh organizacij so enaka ponovnemu predvajanju knjige, veriga revizijske sledi je cela. Takoj zatem je test
  celotne aplikacije prestal vseh 44 preverjanj.

  Poskus je pokazal tudi slabost: druga replika prvo minuto ne pomaga dovolj. Kubernetes vozlišča v tem času še ni označil kot
  nedosegljivega, zato je prehod del zahtev še pošiljal mrtvemu podu in po petih sekundah vrnil `504`. Naslednja zahteva je uspela.
  Zato prehod zdaj na povezavo čaka le pol sekunde in poskusi znova ([23](23-api-gateway.md)). To smo preizkusili v Dockerju, v AKS
  poskusa še nismo ponovili.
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

  Odpove natanko tisto, kar storitev sama dela, vse drugo teče enako hitro kot prej, zavrnitev pa pride v 0,1 s. Dvig
  brez tradinga pokaže odklopnik: prvi zahtevi sta čakali do 3,6 s in bili sprejeti, za naslednjih šest je payments
  vedel, da je trading nedosegljiv, in jih je takoj zavrnil. Sprejeta dviga sta se po vrnitvi izplačala, veriga dnevnika
  pa je bila sekundo po vrnitvi audita cela. Seznam trgov je takrat prihajal iz markets, zdaj pride iz market-data.
  Stran brez tradinga pokaže trg in namesto stanja »Balance unavailable«:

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
- **Izgubljen odjemalec baze**, 27. 12. 2026, strežnik iz našega charta v Dockerju. Dva odjemalca z odprto transakcijo in
  zaklepom smo odrezali od omrežja in merili, kdaj je zaklep prost:

  | Odjemalec | Brez nastavitev | Samo preverjanje tihih povezav | Tudi `tcp_user_timeout` |
  |---|---|---|---|
  | čaka brez dela | po 77 s še zaklenjeno | 60 s | 61 s |
  | odgovor je na poti | po 77 s še zaklenjeno | po 101 s še zaklenjeno | 68 s |

  Samo preverjanje ne zadošča, ker ga Linux ne pošilja, dokler čaka na potrditev odgovora. Tretji odjemalec, enako tih, a
  dosegljiv, je zaklep obdržal. Meritev je test `scripts/test-lost-client.sh` v repozitoriju
  [database](https://github.com/RSO-ekipa10/database) in teče v cevovodu.
- **Baza, ki ne odgovarja, v testih.** V markets, trading in market-data `tests/adapters/database-unavailable.test.ts`
  preveri, katere napake baze pomenijo `503`, v markets in market-data `tests/web/database-away.test.ts` odgovor. V
  markets se test `tests/adapters/silent-database.test.ts` poveže na strežnik, ki sprejme povezavo in nato molči.
  `tests/adapters/schema-recheck.test.ts` v vseh treh preveri ponovni pregled shem.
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

- Charti prehoda, markets, trading in market-data prosijo, naj bosta poda na različnih vozliščih (`topologySpreadConstraints`), vendar
  tega ne zahtevajo, zato se na enem samem vozlišču še vedno zaženeta oba. 28. 12. 2026 so bili v AKS poda trading in poda markets
  narazen že ob vklopu, vsi štirje podi prehoda pa šele po tem, ko smo prošnjo dodali tudi tam.
- Preizkušen je ponovni zagon vozlišča brez baze. Izpad vozlišča z bazo ustavi vse, dokler se baza ne zažene drugje. Če vozlišče izgine za
  vedno, drugi pod zaklep za objavo prevzame šele po približno minuti; toliko dogodki zamujajo, izgubijo pa se ne.
- tenants, payments, audit in payment-provider tečejo v eni repliki. Hkratne zahteve omejijo samo ti, markets, trading
  in market-data pa še ne.
