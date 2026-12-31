# 3. Podatkovna baza za vsako mikrostoritev

| Obvezna | Točke | Stanje |
|---|---|---|
| da | 3 | ✓ narejeno |

## Zahteva

Vsaki mikrostoritvi, ki potrebuje trajno shranjevanje podatkov, zagotovite lastno podatkovno bazo.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Relacijska ali NoSQL baza | ✓ | PostgreSQL 18, repozitorij [database](https://github.com/RSO-ekipa10/database) |
| Vsaka storitev s trajnimi podatki ima svojo bazo | ✓ | baze `tenants`, `payments`, `audit`, `markets`, `trading`, `market_data`, `keycloak` |
| Ni neposrednega dostopa do tujih baz | ✓ | vsaka baza ima svojo prijavno vlogo; `CONNECT` je vsem drugim odvzet |
| Storitve pišejo in berejo svoje podatke | ✓ | adapterji PostgreSQL v `src/adapters` vsake storitve |
| Tabele in podatki | ✓ | migracije v mapi `migrations/` vsake storitve; kdo je lastnik česa, je v [prilogi A](priloga-a-podatki-in-tokovi.md#kdo-ima-katere-podatke) |

## Kaj smo naredili

En strežnik PostgreSQL v gruči ima za vsako storitev svojo bazo in svojo prijavno vlogo z najmanjšimi pravicami.
Vloga je lastnica svoje baze, vse pravice na njej, tudi povezava (`CONNECT`), pa so odvzete vsem ostalim. Poverilnice
ene storitve zato ne odprejo niti povezave do baze druge storitve. Storitve brez trajnih podatkov (market-maker,
payment-provider, web, prehod) baze nimajo.

## Kako deluje

- **Postavitev baz.** Chart `database` namesti strežnik (StatefulSet z enim podom in 8 GiB diska) in po vsaki
  namestitvi požene opravilo (Job), ki ustvari manjkajoče vloge in baze, vlogam znova nastavi gesla iz Secreta in
  omejitve povezav ter vsem drugim odvzame pravice. Opravilo nikoli ničesar ne zbriše.
- **Omejitve povezav.** Od skupnih 100 povezav jih sme vloga imeti 10, vloge storitev tenants, payments in audit 13, Keycloak
  pa 20. tenants, payments in audit držijo največ 5 povezav na pod, zato gresta v omejitev stari in novi pod med posodobitvijo
  in še poskusni pod (canary), ki ima bazen dveh. markets, trading in market-data imajo lahko v produkciji dve repliki, a po 4
  povezave, da dve ostaneta za ročne ukaze. Ena storitev, ki pušča
  povezave, ne more zasesti celotnega strežnika (pregrada, angl. bulkhead).
- **Sheme v bazi.** Pet baz ima shemo `shared` za podatke, ki niso od enega najemnika (seznam najemnikov, izhodna
  in vhodna tabela dogodkov), in eno shemo za vsakega najemnika (`tenant_<id>`) z enakimi tabelami. Baza storitve tenants ima
  vse organizacije v shemi `shared`, ločene z varnostjo na nivoju vrstic ([10. Večnajemništvo](10-vecnajemnistvo.md)); bazo
  Keycloaka ureja Keycloak sam.
- **Migracije.** Datoteke SQL v `migrations/shared/` in `migrations/tenant/` so oštevilčene in se ob zagonu izvedejo
  po vrsti, vsaka enkrat. Vsaka shema hrani seznam izvedenih datotek s kontrolno vsoto; datoteka, spremenjena po
  izvedbi, ustavi zagon. Pod hkratnim zaklepom (advisory lock) več podov ne migrira hkrati.
- **Omejitev čakanja na zaklep.** Migracija na zaklep tabele čaka največ 2 sekundi (`lock_timeout`), nato spodleti.
  `ALTER TABLE`, ki čaka na tabelo, namreč zadrži tudi vse poizvedbe za sabo, tudi poizvedbe različice, ki še streže.
  Neuspelo migracijo storitev ob zagonu poskusi znova.
- **Tuji podatki.** Storitev, ki potrebuje podatke druge, jih dobi z dogodki in hrani lastno kopijo. Trading ima
  kopijo vsakega trga iz dogodkov `MarketOpened`, `MarketClosed` in `MarketResolved`. Kopija se spremeni samo ob
  višji različici trga, zato vrstni red in ponovitve dogodkov ne spremenijo izida. Stolpci s tujimi identifikatorji
  (`market_id`, `tenant_id`, uporabnik) nimajo tujih ključev.
- **Varnostne kopije.** Opravilo zapiše cel strežnik v eno stisnjeno datoteko na svojem disku in obdrži zadnjih sedem.
  Požene se pred vsakim izklopom gruče, tudi pred samodejnim nočnim ([8](08-namestitev-v-oblak.md)); če gruča ponoči
  teče, ga vsako noč sproži CronJob. Datoteka dobi končno ime šele, ko je popolna in je v njej vsaka baza, stare pa se brišejo
  šele po uspešni novi. Iz kopije lahko obnovimo cel strežnik, eno bazo poleg žive ali eno samo organizacijo
  ([10. Večnajemništvo](10-vecnajemnistvo.md)).
- **Zamenjava žive baze.** Obnovljena baza najprej stoji poleg žive, da jo lahko pregledamo. Skript
  `replace-database.sh` ju nato zamenja: za približno sekundo ne spusti nikogar v nobeno od njiju, imeni, lastnika in pravice
  pa spremeni v eni transakciji. Če zamenjavo prekine napaka, Ctrl-C ali izgubljena povezava, ima storitev svojo prejšnjo bazo.
  Ta tudi po uspehu ostane pod imenom `<baza>_old` in jo isti skript lahko vrne. Po obnovi je treba znova zagnati pode: Keycloak
  hrani realm v pomnilniku, in dokler se ne zažene znova, se ne more prijaviti nihče. Cel strežnik obnovimo enako, bazo za bazo.
- **Kadar starejšo bazo dobi ena sama storitev,** mora dogodke, ki so prišli po kopiji, prebrati še enkrat. Posrednik jih hrani 30
  dni, a jih šteje za obdelane, zato bi današnji polog ostal plačan v payments in ga v trading ne bi bilo. V tem primeru njene
  bralce pri posredniku izbrišemo. Storitev jih naredi na novo in bere od začetka, kar baza že ima, pa zavrne tabela prejetih
  dogodkov. Ukaz je v README repozitorija database. Bazi storitev trading in market-data obnovimo skupaj, iz iste kopije: trading
  številke poslov po kopiji podeli še enkrat, market-data pa bi nove posle štela za že znane. Če se vrne samo baza tenants, stanje
  organizacij in članstva prepišemo iz prejšnje, ki je ostala kot `tenants_old`: drugi poznajo novejšega in starejšemu ne bi
  verjeli. Po vsaki obnovi je treba znova odstraniti organizacije, ki so odšle po kopiji.
- **Obnova veliko organizacij.** Obnova ene baze naredi tabele vseh organizacij v eni transakciji in vsako zaklene. S privzeto
  nastavitvijo je obnova baze trading s 150 organizacijami uspela, z 320 pa ne, čeprav je bila kopija popolna. Zato ima strežnik
  zdaj štirikrat več prostora za zaklepe (`max_locks_per_transaction`).
- **Omejitev začasnih datotek.** Baze in dnevnik transakcij (WAL) si delijo en disk, strežnik brez prostora za WAL pa se ne
  zažene več. Zato sme ena poizvedba za urejanje porabiti največ 512 MB diska (`temp_file_limit`).
- **Omejitve kot zadnja varovalka.** Pravila kode so ponovljena v bazi: negativno stanje, druga knjižba istega
  poslovnega ključa ali cena izven mreže zavrne tudi baza.

## Analiza

- **En strežnik z bazo na storitev namesto strežnika na storitev.** Sedem strežnikov PostgreSQL bi na enem majhnem
  vozlišču porabilo vsak vsaj nekaj sto MiB pomnilnika. Logična ločitev (baza in vloga na storitev) izpolni bistvo
  vzorca: nobena storitev ne bere tujih tabel in vsaka sama spreminja svojo shemo. Cena: strežnik je skupna točka
  odpovedi in skupni vir (CPU, disk). Omejitve povezav zmanjšajo vpliv ene storitve na druge; kasneje lahko strežnik
  zamenja upravljana storitev v Azure brez spremembe storitev (spremeni se le `DATABASE_URL`).
- **Lastna kopija ali klic.** Trading bi lahko ob vsakem nakupu poklical markets in vprašal, ali je trg odprt. Lastna
  kopija iz dogodkov pomeni, da trading trguje tudi, ko markets ne teče, in da nakup ne čaka na drug klic. Cena:
  kopija je za trenutek starejša od izvirnika, zato se zaprtje trga pozna z zamikom nekaj sekund.
- **Izpis namesto posnetkov diska.** Posnetek diska bi vrnil le cel strežnik, iz izpisa SQL pa dobimo tudi eno bazo ali
  eno organizacijo, in deluje v vsaki gruči. Cena: ob obnovi izgubimo, kar je nastalo po zadnji kopiji (največ en dan
  delovanja), kopije na disku v isti gruči pa ne varujejo pred izgubo gruče.
- **PostgreSQL.** Relacijska baza zaradi transakcij čez več tabel (knjižba, stanje in izhodna tabela v eni
  transakciji), omejitev in shem za ločitev najemnikov, ki jih NoSQL baze nimajo v tej obliki.

## Dokazi

- Preizkus po namestitvi charta `database` se prijavi kot vsaka vloga in preveri, da odpre samo svojo bazo. Prestal ga je
  tudi ob prvi namestitvi v AKS ([8](08-namestitev-v-oblak.md)).
- `scripts/test-setup.sh` v repozitoriju database preveri postavitev vlog in baz na pravem strežniku.
- **Obnova v AKS**, 26. 12. 2026: kopija vseh baz (188 KB) je nastala v 10 s, baza `tenants` je bila iz nje obnovljena poleg
  žive v 0,9 s, število vrstic se je ujemalo v vseh šestih tabelah. Dan pozneje smo jo ponovili z več podatki in z novimi
  časovnimi omejitvami strežnika ([13](13-izolacija-in-toleranca-napak.md#dokazi)): iz kopije s 6,4 MB je trajala 1,3 s, vrstice so
  se spet ujemale.
- **Kaj je v bazi**, na primer `tenants` ob obnovi 27. 12. 2026, vse po naših preizkusih v AKS. Živa in obnovljena baza sta
  imeli enako vrstic:

  | Tabela v shemi `shared` | Vrstic | Kaj je vrstica |
  |---|---|---|
  | `tenants` | 6 | organizacija z imenom, stanjem in različico |
  | `memberships` | 11 | članstvo uporabnika v organizaciji z vlogo |
  | `invite_codes` | 20 | vabilo z rokom in številom uporab |
  | `outbox` | 57 | dogodek, ki je v isti transakciji nastal s spremembo |
  | `identity_sync` | 0 | sprememba, ki še čaka na prenos v Keycloak |
  | `schema_migrations` | 8 | izvedena datoteka SQL s kontrolno vsoto |

- `scripts/test-backup.sh` na strežniku v Dockerju naredi kopijo, jo obnovi v prazen strežnik in primerja podatke,
  lastnike in pravice; neuspešna kopija ne izbriše dobrih. Eno bazo zamenja, medtem ko jo njena storitev ves čas sprašuje,
  zamenjavo štirikrat prekine na najslabšem mestu, nato zamenja še vseh sedem po vrsti. Teče v vsakem pull requestu.
- Integracijski testi storitev tečejo na PostgreSQL 18.
- **Nadgradnja na obstoječih podatkih**, 29. 12. 2026, na enem računalniku. Storitve v različicah, ki so 28. 12. 2026 tekle v
  AKS, so z vsemi poteki (registracije, pologi, posli, izplačila) napolnile baze. Nato smo jih ustavili in nove različice
  zagnali na istih bazah, istem posredniku in istem Keycloaku. Ob zagonu so izvedle deset novih migracij v štirih storitvah.
  Od 70 tabel jih je 58 ostalo vrstico za vrstico enakih, osem jih je seznamov izvedenih migracij, v štirih pa je sled enega
  odprtega pologa: testni ponudnik plačil po ponovnem zagonu ne pozna starih sej, zato je polog potekel. Vsi poteki in vihar
  ([13](13-izolacija-in-toleranca-napak.md#dokazi)) so nato uspeli tudi z novimi različicami.
- Lokalni Kubernetes z Argo CD: opravilo za kopijo, sproženo kot pred izklopom, je zapisalo datoteko; po odstranitvi
  aplikacije `database` sta strežnik in disk s podatki ostala.
- AKS, 25. 12. 2026: [izklop gruče](https://github.com/RSO-ekipa10/deployments/actions/runs/51827889270) je najprej naredil
  kopijo vseh baz (80 KB, 24 s) in šele nato ustavil gručo.

## Omejitve in naslednji koraki

- Kopije so v isti gruči kot podatki; kopije zunaj nje (Blob Storage) še ni.
- V AKS sta preizkušeni obnova ene baze poleg žive in obnova ene organizacije ([10](10-vecnajemnistvo.md#dokazi)); zamenjava
  žive baze in obnova celega strežnika le v Dockerju.
- Neuspela kopija izklopa ne ustavi, ker disk s podatki ostane; zagon se konča rdeče.
- Ena replika strežnika: ob ponovnem zagonu poda so storitve nekaj sekund brez baze (sonde pripravljenosti jih
  medtem umaknejo iz prometa).
