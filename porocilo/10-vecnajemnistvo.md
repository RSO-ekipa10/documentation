# 10. Večnajemništvo (multitenancy)

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 6 | ✓ narejeno na vseh treh nivojih in preizkušeno v AKS |

## Zahteva

Implementirajte večnajemniško arhitekturo.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Večnajemništvo na nivoju mikrostoritev | ✓ | najemnik iz žetona, preverjanje v vsaki storitvi |
| Večnajemništvo na nivoju podatkovne baze | ✓ | shema za vsakega najemnika, v skupnih tabelah (tenants, deljene povezave v markets) tudi politika vrstic (RLS) |
| Večnajemništvo na nivoju Kubernetes | ✓ | skupne namestitve, NetworkPolicy in kvota imenskega prostora `prod`; v AKS veljajo od 25. 12. 2026, nedovoljena povezava je zavrnjena |
| Delovanje z več najemniki | ✓ | več organizacij v AKS in v lokalnem prikazu, ločeni trgi in krediti |

## Kaj smo naredili

Vse organizacije si delijo eno namestitev (en Deployment vsake storitve), njihovi podatki pa so ločeni v vsaki
storitvi in v vsaki bazi. Najemnik vedno pride iz preverjenega žetona, nikoli iz poti ali telesa zahteve.

## Kako deluje

**Nivo storitev.**
- Po geslu uporabnik izbere organizacijo. Keycloak v žeton zapiše natanko eno organizacijo in vlogo v njej
  ([24. IAM](24-iam-oauth2-oidc.md)). Izbirnik pokaže organizacije z imeni, ustavljene pa označi.
- Vsaka storitev žeton preveri sama, iz njega vzame najemnika in vlogo ter preveri vlogo za vsako končno točko.
- Vloga v žetonu je stara toliko kot žeton (do 5 minut). Zato tenants na skrbniških poteh organizacije (vabila,
  seznam članov, sprememba vloge) preveri še trenutno članstvo klicatelja v bazi. Skrbnik, ki so mu vlogo pravkar
  odvzeli, s starim žetonom ne more ustvariti vabila ali razveljaviti odvzema (`403`). Vabilo in sprememba vloge
  zakleneta vrstico organizacije, zato vidita odvzem ali ustavitev, potrjeno pred njima.
- Skrbnik vidi odprta vabila organizacije in jih lahko prekliče; kode vabila mu seznam ne pokaže. Ko nekdo izgubi vlogo
  skrbnika, se prekličejo tudi njegova še neporabljena vabila za skrbnike, sicer bi se lahko z lastno kodo vrnil.
- Organizacija sme v 24 urah spremeniti največ sto vlog (`429 role_change_busy`), ker je vsaka sprememba dogodek, ki ga posrednik
  hrani 30 dni, revizijska sled pa za vedno. Najprej smo omejili eno uro, a bi en uporabnik s tremi organizacijami tudi s sto
  spremembami na uro v treh tednih napolnil tok vseh organizacij. Odvzem vloge ni nikoli zavrnjen.
- V eni uri lahko organizacija naredi največ sto vabil (`429 invite_creation_busy`). Odvzem vloge namreč izbriše odprta vabila
  tega skrbnika; kdor bi si jih prej naredil dva milijona, mu vloge ne bi mogli več vzeti, ker bi brisanje vsakič preseglo
  časovno omejitev baze.
- Vir drugega najemnika storitev obravnava kot neobstoječ (`404`), zato nihče ne izve, ali obstaja.
- Organizacija, ki pošilja veliko zahtev, ne more izriniti drugih. Storitev obdeluje največ 100 zahtev hkrati, ena
  organizacija pa jih sme imeti v teku največ polovico. Naslednja dobi `429 tenant_busy` in `Retry-After`, ostale
  organizacije delajo naprej (tenants, payments, audit).
- Najemnik je v vsakem dogodku (ovojnica in ime subjekta, `chance.<storitev>.<Dogodek>.<id najemnika>`), v vsaki
  vrstici dnevnika (`tenantId`) in v oznaki metrik.
- Skrbnik platforme lahko organizacijo začasno ustavi. V ustavljeni organizaciji ni mogoče kupovati delnic ali
  ustvarjati, odpirati, zapirati in razreševati trgov, tenants pa ne sprejme novih članov (vabilo, deljena povezava)
  in ne spremeni vlog (`403 tenant_suspended`). Tudi samodejno zapiranje njenih trgov počaka na ponovno aktivacijo.
  Branje, pologi in dvigi delujejo, da člani lahko kredite dvignejo.
  Storitve stanje izvejo iz dogodkov `TenantSuspended` in `TenantReactivated`. Spletni vmesnik gumbe za zavrnjena
  dejanja v ustavljeni organizaciji izklopi z opombo, pologa pa ne ponudi, ker pasica ustavljene organizacije obljubi
  le branje in dvig ([15](15-graficni-vmesnik.md)).
- Ustavljena organizacija v Keycloaku ostane omogočena. Keycloak v žeton zapiše samo omogočene organizacije, vsak API
  pa potrebuje najemnika v žetonu, zato bi onemogočena organizacija članom zaprla tudi branje in dvige. Ustavitev
  uveljavljajo storitve; tenants v Keycloak zapiše le atributa `displayName` (ime organizacije) in `status` (`active`
  ali `suspended`), ime in alias organizacije pa ostaneta id najemnika. Oba atributa bere izbirnik organizacij na
  prijavni strani.

**Nivo baze.** Baze storitev payments, audit, markets, trading in market-data imajo shemo `shared` in eno shemo za vsakega
najemnika, `tenant_<32 šestnajstiških znakov>`.
- Shema najemnika nastane, ko storitev prebere `TenantCreated`: v eni transakciji ustvari shemo, tabele in vrstico v
  registru. Ponovljen dogodek ne naredi ničesar.
- Vsaka transakcija teče v shemi najemnika iz žetona ali iz dogodka. Samo ena pot v kodi izbere shemo, in ta je
  testirana.
- Poizvedba, ki pozabi filtrirati po najemniku, zato ne more prebrati vrstic drugega najemnika: teh tabel v njeni
  shemi ni.
- Migracije tečejo za `shared` in nato za vsako shemo najemnika, zato se sheme ne razidejo.
- Storitev tenants ima članstva in vabila vseh organizacij v skupnih tabelah. Tam najemnika preveri tudi baza, s
  politiko vrstic (row-level security): vsaka poizvedba teče v transakciji, ki pove, za katero organizacijo,
  uporabnika ali kodo vabila gre. Brez tega ne vidi ničesar. Politika velja tudi za lastnika tabel (`FORCE`), vloga
  storitve pa nima pravice, da bi jo obšla.
- Enako v markets: trgi so v shemi najemnika, deljene povezave vseh organizacij pa v eni tabeli, ker povezavo odpre tudi
  nekdo, ki organizacije še nima. Poizvedba pove, ali gre za povezave ene organizacije ali za eno povezavo po
  zgoščeni vrednosti njenega žetona. V bazi ni žetona, le njegova vrednost SHA-256; povezava, ki je potekla ali je bila
  preklicana, se z e-poštnimi naslovi vred izbriše po 30 dneh.
- Eno organizacijo lahko obnovimo iz nočne kopije ali odstranimo iz vseh storitev, ne da bi se dotaknili drugih. Za
  odhod je v repozitoriju database opisan postopek: izvoz revizijske sledi, ustavitev, izbris shem in vrstic v vsaki
  storitvi z izpisom, kaj je bilo izbrisano, in izbris organizacije v Keycloaku. Izbris se začne šele, ko za ustavitev vedo vse
  storitve, sicer bi katera shemo naredila znova. Dogodki in kopije potečejo sami.

**Nivo Kubernetes.** Tu smo izbrali model skupnih namestitev: vse organizacije uporabljajo iste pode. Imenski prostori
(`prod`, `gateway`, `monitoring`) zato ločijo okolje in dele platforme, organizacij pa namenoma ne; razlogi so v
[analizi](#analiza). Kubernetes skrbi, da skupni podi dosežejo samo tisto, kar potrebujejo, in da jim ne zmanjka mesta.
NetworkPolicy dovoli le potrebne povezave (prehod do
storitev, storitve do svoje baze, posrednika in identitete, payments, markets in market-maker do notranjih vrat
trading). V vrednostih prod so politike vklopljene v vseh štirinajstih chartih, v AKS pa jih uveljavlja Cilium.
Pravila veljajo v obe smeri: pod storitve se lahko poveže samo tja, kar je v njegovem chartu našteto. Kdor bi prevzel pod
storitve audit, podatkov organizacij zato ne bi imel kam poslati, ne na internet ne na naslov z metapodatki vozlišča. Izmed podov
v `prod` smeta na internet samo payments, zaradi menjalnih tečajev, in Keycloak, zaradi Googla in pošte. Strežnik PostgreSQL se sam
ne povezuje nikamor.
ResourceQuota omeji, koliko procesorja, pomnilnika, podov in diskov sme zasesti `prod` (manj, kot ponuja eno
vozlišče), in prepove javne naslove; LimitRange da zabojniku brez nastavitev majhne privzete vrednosti. Oboje uveljavi
Argo CD iz repozitorija
[infrastructure](https://github.com/RSO-ekipa10/infrastructure/blob/main/cluster/prod-limits.yaml), kjer so tudi
številke in izračun.

## Analiza

Za vsak nivo smo primerjali tri modele:

| Nivo | Skupno (pool) | Most (bridge) | Ločeno (silo) |
|---|---|---|---|
| Baza | skupne tabele s stolpcem `tenant_id` in politiko vrstic | **shema na najemnika** | baza na najemnika |
| Kubernetes | **skupne namestitve** | ena organizacija v svojem imenskem prostoru | vse storitve na najemnika |

- **Shema na najemnika** je močnejša od skupnih tabel: pozabljen filter ne seže do tujih podatkov, eno organizacijo
  pa lahko izvozimo ali izbrišemo z eno shemo. Cena: vsaka migracija teče enkrat na shemo, nov najemnik pa pomeni
  nove sheme v več bazah. Baza na najemnika bi bila za naš proračun predraga (sedem baz za vsako organizacijo).
- **Skupne namestitve** so na majhni gruči edina razumna izbira: imenski prostor na najemnika bi vsako organizacijo
  podražil za vse storitve. Ločitev je zato v storitvah in bazah, ne v podih. Če bi bilo treba, lahko eno organizacijo
  premaknemo v svoj imenski prostor (most), ker najemnik že potuje v vsakem dogodku in vsakem žetonu.
- **Dve ključavnici, kjer so tabele skupne.** Pogoj v poizvedbi lahko kdo pozabi, zato ga v tenants in pri deljenih povezavah
  preveri še baza. Iz petih poizvedb v tenants in dveh v markets smo pogoj namenoma odstranili, po enega naenkrat, in
  tuja vrstica se ni pokazala. Drugod ima
  vsaka organizacija svojo shemo, zato bi politika vrstic branila isto. Cena: branje zunaj večje transakcije naredi
  tri kratke poti do baze več.
- **Delež mest namesto omejitve na minuto.** Omejitev na minuto na prehodu bi štela zahteve, ne bremena, prehod pa
  organizacije iz žetona ne zna prebrati. Delež hkratnih zahtev meri prav to, kar zmanjka: mesta in povezave do
  baze. Cena: delež se šteje v vsakem podu posebej.
- **Odhod organizacije ročno, s skripto.** Dogodek za izbris, na katerega bi se odzvale vse storitve, bi ob eni sami
  napaki izbrisal podatke v šestih storitvah. Skripta zavrne organizacijo, ki ni ustavljena, in naredi vsako bazo v
  eni transakciji.
- **Najemnik samo iz žetona.** Najemnik iz poti ali telesa zahteve bi pomenil, da napadalec zamenja številko in dobi
  tuje podatke. Izjeme imajo vsaka svoj zanesljiv vir: sprejem vabila (najemnik iz kode vabila), webhook ponudnika
  (iz metapodatkov seje po preverjenem podpisu), klici med storitvami (iz zapisa klicatelja).
- **Trenutno članstvo poleg vloge v žetonu.** Krajši žeton bi okno le zmanjšal, preklic žetonov pa bi vsako zahtevo
  vezal na Keycloak. Branje ene vrstice v lastni bazi okno zapre tam, kjer je star žeton najbolj nevaren: odstavljen
  skrbnik ne more vrniti vloge sebi ali drugim in ne deliti vabil. Cena: ena poizvedba več na skrbniških poteh.
- **Ustavitev v storitvah, ne v Keycloaku.** Onemogočena organizacija v Keycloaku bi bila ena sama nastavitev, a bi
  članom vzela tudi dvig kreditov. Cena: vsaka storitev ustavitev uveljavi sama, iz dogodka.

## Dokazi

- Testi dostopa: žeton organizacije A in vir organizacije B dasta `404`.
- `tests/integration/tenant-isolation.integration.test.ts` v tenants, payments in audit vzame seznam končnih točk iz
  pogodbe OpenAPI in vsako preizkusi kot druga organizacija, s pravimi žetoni in na pravem PostgreSQL; nova končna
  točka brez primera test podre. Teče v cevovodu. Ločitev smo namenoma pokvarili na 14 načinov (vsi v eni shemi,
  shema ostane na povezavi, najemnika določi glava ali pot, poizvedba brez najemnika) in test je opazil vse.
- database: `scripts/test-backup.sh` obnovi eno organizacijo iz kopije, medtem ko druga obdrži, kar je zapisala po
  njej, in eno odstrani iz vseh baz.
- tenants: skrbnik, ki mu je bila vloga odvzeta po izdaji žetona, dobi `403`, skrbnik, ki jo je odvzel, nadaljuje
  (`tests/web/api.test.ts`); na pravem PostgreSQL vabilo počaka na odvzem, ki drži vrstico organizacije, in je nato
  zavrnjeno (`tests/integration/postgres.integration.test.ts`); na pravem Keycloaku organizacija ustavljenega
  najemnika ostane omogočena z atributom `status` `suspended` (`tests/integration/keycloak.integration.test.ts`).
- identity: na pravem Keycloaku izbirnik organizacij pokaže ime iz `displayName`, ustavljeno organizacijo označi in
  člana vanjo vseeno prijavi (`tests/integration/keycloak.integration.test.ts`).
- Lokalni prikaz z dvema organizacijama (Acme in Globex Labs): vsaka vidi le svoje trge, kredite in člane.
- V bazi: sheme `tenant_...` z enakimi tabelami in ločenimi podatki.
- Lokalni Kubernetes (k3s), ki politike uveljavlja: storitve so z vklopljenimi NetworkPolicy in kvoto `prod` prestale
  svoje preizkuse. Pokazal je tudi, da je prva povezava novega poda zavrnjena, dokler njegova pravila ne začnejo
  veljati, zato preizkus po namestitvi prvo zahtevo ponovi.
- Odhodne povezave v istem lokalnem Kubernetesu, 28. 12. 2026: iz podov tenants, payments, audit in payment-provider smo se
  poskusili povezati na vse druge storitve, naslov z metapodatki vozlišča, Argo CD, Kubernetes API in internet.

  | Pod | Odprto | Zaprto |
  |---|---|---|
  | tenants | baza, posrednik, Keycloak, markets | 12 drugih naslovov |
  | payments | baza, posrednik, Keycloak, ponudnik plačil, trading, internet na vratih 443 | 9 drugih naslovov |
  | audit | baza, posrednik, Keycloak | 13 drugih naslovov |
  | payment-provider | payments | 15 drugih naslovov |
  | Keycloak | baza, internet na vratih 443 in 587 | vseh 6 preizkušenih |
  | web | nič | vseh 9 preizkušenih |

- AKS, 25. 12. 2026: s politikami, ki jih uveljavlja Cilium, in s kvoto `prod` je vseh 17 aplikacij postalo zdravih
  ([8](08-namestitev-v-oblak.md#dokazi)). Preizkus pokliče sondo storitve prek njenega Service, sonda pa vpraša bazo, zato
  vemo, da politike ti povezavi prepustijo.
- **Nedovoljena povezava v AKS**, 26. 12. 2026. Iz poda storitve market-maker smo poklicali dve storitvi:

  | Klic | Pravilo | Izid |
  |---|---|---|
  | market-maker → trading | dovoljen, prek trading daje ponudbe | trading odgovori |
  | market-maker → audit | ni dovoljen | brez odgovora, povezava poteče po 4 s |

- **Dve organizaciji v AKS**, 26. 12. 2026: članica ene organizacije za trg, ponudbo in člane druge dobi `404`, v revizijski
  sledi pa vidi samo svoje dogodke ([8](08-namestitev-v-oblak.md#dokazi)).
- **Ustavljena organizacija v AKS**, 27. 12. 2026. Skrbnik platforme je v spletnem vmesniku ustavil preizkusno organizacijo z
  odprtim trgom. Program je vsako sekundo spraševal tenants, markets in trading: vse tri so ustavitev uveljavile v isti
  sekundi, pozneje tudi ponovno aktivacijo.

  | Dejanje, medtem ko je organizacija ustavljena | Izid |
  |---|---|
  | nakup delnic, novo vabilo, zaprtje trga | `403 tenant_suspended` |
  | seznam trgov, portfelj, revizijska sled | deluje |
  | dvig kreditov | sprejet |
  | nakup v drugi organizaciji | deluje |

  Odprti trg je ostal, kakršen je bil. Po ponovni aktivaciji sta vabilo in nakup spet uspela. Prijavni izbirnik je
  organizacijo označil s `(suspended)`, stran trga pa članici pove, kaj še lahko naredi:

  ![Stran trga v ustavljeni organizaciji](slike/ustavljena-organizacija.png)
- **Ena organizacija obnovljena in odstranjena v AKS**, 28. 12. 2026. Za to smo naredili novo organizacijo s pologom 500 kreditov in
  dvigom 100. Najprej smo v živi bazi izbrisali njena plačila, kot bi se nekdo zmotil:

  | Ura | Dogodek | Kaj vidi članica |
  |---|---|---|
  | 10.15.26 | polog in dvig izbrisana | `404 deposit_not_found` in `404 withdrawal_not_found` |
  | 10.15.42 | začetek obnove iz kopije, narejene pred brisanjem | |
  | 10.15.45 | obnova končana v 2,2 s | polog in dvig sta spet tam |

  Obnovljene vrstice so do zadnjega znaka enake prejšnjim, v 152 tabelah drugih organizacij pa se število vrstic ni spremenilo.
  Nato je skrbnik platforme organizacijo ustavil in `tenant.sh remove` jo je v eni sekundi odstranil iz vseh šestih storitev (19
  tabel in 7 vrstic skupnih tabel). V nobeni bazi ni ostala njena shema, nazadnje je bila izbrisana še v Keycloaku. Članica je na seznamu
  svojih organizacij ne vidi več in se vanjo ne more prijaviti. Druge organizacije so medtem trgovale naprej, veriga revizijske sledi
  ene od njih s 19.328 vnosi je ostala cela.

## Omejitve in naslednji koraki

- Podov Traefika ne izbere nobena politika: do njih pride vsak pod v gruči ([20](20-zbiranje-metrik.md)). Kamor koli se smejo
  povezati še Prometheus, Fluent Bit in cert-manager, ki certifikat dobi z interneta.
- Pri market-data in observability preizkus po namestitvi pokaže le, da politike prepustijo pot do njunih vrat in
  povezavo market-data z bazo. Da market-data v AKS bere iz posrednika in da Prometheus zajema metrike storitev, smo
  videli posebej ([8](08-namestitev-v-oblak.md#dokazi), [20](20-zbiranje-metrik.md#dokazi)).
- Delež hkratnih zahtev na organizacijo imajo tenants, payments in audit; trading, markets in market-data ga še nimajo.
- Nadzorne plošče Grafane že filtrirajo dnevnike in število zahtev po najemniku; s podatki dveh organizacij iz AKS jih še
  nismo pokazali ([19](19-centralizirano-belezenje.md), [20](20-zbiranje-metrik.md)).
