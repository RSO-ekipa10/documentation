# 24. IAM, OAuth2, OIDC

| Obvezna | Točke | Stanje |
|---|---|---|
| dodatno | 4 | ✓ narejeno |

## Zahteva

Uporabite sistem za upravljanje identitet in dostopa (IAM).

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Rešitev IAM za upravljanje dostopov | ✓ | Keycloak 26, repozitorij [identity](https://github.com/RSO-ekipa10/identity) |
| OAuth2 za avtorizacijo dostopa do API-jev | ✓ | žetoni dostopa, preverjeni na prehodu in v vsaki storitvi |
| OpenID Connect za prijavo in podatke o uporabniku | ✓ | tok avtorizacijske kode s PKCE v spletnem vmesniku; prijava z Googlom prek Keycloaka |
| Prijava uporabnika in dodelitev pravic | ✓ | vloge v organizaciji, ki jih določa tenants |

## Kaj smo naredili

Keycloak z realmom `chance`, ki se ob prvem zagonu uvozi iz datoteke `realm/chance-realm.json`. Slika temelji na
uradni sliki Keycloaka 26.8.4, pripeti na povzetek, in ima realm vgrajen, skrivnosti pa so v datoteki le označbe
`${...}`, ki jih ob zagonu napolni okolje.

Uporabnik se prijavi z geslom ali z Googlom, se registrira sam s potrditvijo naslova in si geslo ponastavi po pošti.
Prijava vpraša za geslo, preden pokaže katerokoli organizacijo, prijavna stran pa organizacije pokaže z njihovimi
imeni. Realm zapre poti, po katerih bi lahko kdo prevzel tuj račun, vsako pravilo pa varuje preverjanje realma s testi.

## Kako deluje

**Odjemalci.**

| Odjemalec | Vrsta | Tok | Za kaj |
|---|---|---|---|
| `web` | javni | avtorizacijska koda s PKCE (S256) | prijava uporabnikov v spletni vmesnik |
| `tenants` | zaupni | client credentials | edini sme upravljati organizacije in uporabnike (Admin API), z dvema skrbniškima vlogama |
| `payments`, `markets`, `market-maker` | zaupni | client credentials | klici notranjega API-ja trading; brez skrbniških pravic |
| `tenants-markets` | zaupni | client credentials | klic tenants → markets ob pridružitvi prek deljene povezave |

**Organizacije in vloge.**
- Vsaka organizacija Chance je organizacija v Keycloaku (ime in alias sta id najemnika) s skupinama `tenant-admin` in
  `trader` ter atributoma `displayName` in `status`. Uporabnik je lahko član več organizacij.
- Ustavljena organizacija ostane omogočena, sicer je Keycloak ne bi več zapisal v žeton; ustavitev uveljavljajo
  storitve ([10](10-vecnajemnistvo.md)).
- V žetonu je največ ena organizacija in njena skupina. Odjemalec zahteva obseg `chance-organization` (Keycloak
  vpraša, katero) ali `chance-organization:<alias>` (natanko to, brez strani). `platform-admin` je vloga realma.
- O članstvih odloča baza storitve tenants; tenants Keycloak uskladi z ozadnim delavcem, zato nobena uporabnikova
  zahteva ne čaka na Keycloak.

**Prijava v brskalniku.** Realm ima svoj tok prijave `chance browser`: piškotek seje, ponudnik (Google) ali uporabniško
ime in geslo na eni strani, nato enkratna koda uporabnika, ki jo ima.
- Keycloakov privzeti tok z vklopljenimi organizacijami najprej vpraša samo za uporabniško ime. Naslednja stran
  pokaže organizacije tega uporabnika, povezavo za registracijo pa le pri imenu, ki ga nihče nima. Kdorkoli bi tako
  brez gesla izvedel, ali račun obstaja in v katerih organizacijah je.
- V `chance browser` dobi vsako ime enake strani, dokler geslo ni pravilno. Izbira organizacije teče samo v seji, ki je
  že prijavljena: pogoj je vloga realma `default-roles-chance`, ki jo Keycloak da vsakemu uporabniku, ki ga ustvari,
  uvoženemu skrbniku platforme pa datoteka realma.
- Keycloak 26.8 organizacije ne zna vprašati v isti prijavi kot gesla. Član ene organizacije jo dobi že v prvem
  žetonu, prvi žeton člana več organizacij pa nima nobene. Spletni vmesnik se zato v isti seji prijavi še enkrat in
  Keycloak pokaže izbirnik organizacij brez gesla.

**Tema prijavne strani.** Tema `chance` je Keycloakova `keycloak.v2` z eno lastno predlogo, izbirnikom organizacij.
- Organizacijo pokaže z atributom `displayName`, ki ga zapiše tenants, brez njega pa z id najemnika. Ime in alias
  organizacije v Keycloaku ostaneta id najemnika, ker po njem iščejo storitve in ga nosi žeton.
- Organizacijo z atributom `status` `suspended` označi z *(suspended)*. Ostane izbirna, ker člani v njej še berejo in
  dvigujejo kredite ([10](10-vecnajemnistvo.md)).
- Ime organizacije je vnos uporabnika, zato ga predloga izpiše ubežano (escaped).
- Tema je v sliki. Stisnjene kopije njenih slogov Keycloak med delom zapiše v svojo mapo tmp, ki je v zabojniku z
  datotečnim sistemom samo za branje zapisljiv začasen nosilec (tmpfs v Docker Compose, `emptyDir` v chartu).

**Registracija in potrditev naslova.**
- Kdorkoli se lahko registrira na Keycloakovi strani; odjemalec jo odpre neposredno s parametrom `prompt=create`,
  spletni vmesnik z gumbom *Create account* na svoji strani za prijavo ([15](15-graficni-vmesnik.md)).
- Realm zahteva potrditev e-naslova (`verifyEmail`): obrazec za registracijo nima polja za geslo, Keycloak pošlje
  povezavo na vpisani naslov in šele po njej uporabnik izbere geslo. `email_verified` v žetonu je `true` šele od
  takrat, storitev tenants pa dovoli ustvariti organizacijo samo uporabniku s potrjenim naslovom.
- Poštni strežnik je nastavitev: gostitelj, vrata, pošiljatelj, šifriranje in prijava pridejo iz okolja
  (`SMTP_...`), v datoteki realma so le označbe. Preverjanje realma zavrne zapisanega gostitelja ali prijavo in vsak
  dodaten ključ (na primer razhroščevalni izpis, ki bi v dnevnik zapisal povezave iz pošte). V produkciji je to
  Gmail (`smtp.gmail.com`); naslov pošiljatelja in prijava sta v organizacijski skrivnosti `IDENTITY_ENV`.
- Zagonski skript zavrne nastavitve, ki bi jih Keycloak ob zagonu sprejel in bi odpovedale šele pri prvem sporočilu:
  stikalo, ki ni natanko `true` ali `false` (napaka pri tipkanju bi tiho izklopila TLS), neveljavna vrata,
  pošiljatelj, ki ni goli naslov, prijava brez TLS.
- Lokalno pošto prestreže Mailpit, zato registracija na razvojnem računalniku ne pošlje ničesar ven.
- Potrditveno sporočilo ima besedilo realma: pove, da povezava nastavi tudi geslo, in osebi, ki se ni registrirala,
  naroči, naj povezave ne odpre.

**Ponastavitev gesla.** *Forgot Password?* na prijavni strani zažene Keycloakov tok `reset credentials`, ki prek
istega poštnega strežnika pošlje povezavo na naslov računa; geslo, izbrano tam, zamenja staro. Preverjanje realma
zahteva ponastavitev, dokler je registracija odprta, in zavrne vsak drug tok za ponastavitev.

**Val prijav.** Keycloak bi sam odprl do 100 povezav do baze, njegova vloga pa jih sme imeti 20, zato bi ob mnogih hkratnih
prijavah del zahtev spodletel. Zdaj ima največ 15 povezav in obdela 10 zahtev naenkrat, ker vsaka drži povezavo, medtem ko računa
zgoščeno vrednost gesla. Druge počakajo. Pošto pošlje kar med zahtevo, zato na poštni strežnik čaka največ 3 sekunde namesto
običajnih 10. Sicer bi deset registracij ob strežniku, ki ne odgovarja, zasedlo vseh deset mest in nihče se ne bi mogel
prijaviti.

**Prvi skrbnik platforme.** Uvozi se z realmom: uporabniško ime `PLATFORM_ADMIN_USERNAME`, naslov
`PLATFORM_ADMIN_EMAIL` (uvožen kot potrjen), ime in začasno geslo. Prva prijava zahteva samo novo geslo, zato deluje
tudi brez poštnega strežnika. Naslov je osebni podatek, zato je v organizacijski skrivnosti `IDENTITY_ENV`, ne v
vrednostih charta. Ker ga nobena pošta ne preveri, ga preveri zagonski skript, preverjanje realma pa zavrne manjkajoč
ali zapisan naslov, nepotrjen naslov in prazno ime. Uporabniško ime ne sme vsebovati `@`: profil uporabnika to
prepove vsem imenom, uvoz pa profila ne uporabi, zato isto pravilo preverita zagonski skript in shema vrednosti
charta. Prijava sprejme tudi naslov, zato bi naslov kot ime skrbnika veljal za zaseden in lastniku tega naslova bi
Keycloak registracijo zavrnil.

**Realm, ki že obstaja.** Datoteka realma se uvozi samo ob prvem zagonu, z njo pa tudi skrivnosti odjemalcev,
nastavitve pošte in Googla ter gesla skrbnikov. Kasnejša sprememba teh vrednosti v `IDENTITY_ENV` zato ne zadošča:
najprej jih je treba zamenjati v Keycloaku ([14](14-upravljanje-s-konfiguracijo.md)). Za realm, uvožen pred novimi
nastavitvami, README repozitorija našteje ročne korake v skrbniški konzoli in ukaze skrbniškega orodja: tok
`chance browser`, tema `chance`, vrstni red zahtevanih dejanj (`VERIFY_EMAIL` s prioriteto 50 pred `UPDATE_PASSWORD` s
57, da brskalnik, ki se je registriral, ne izbere gesla pred povezavo iz pošte), življenjske dobe in ena sekunda
povezave za spremembo naslova.

**Prijava z Googlom (identity brokering).**
- Ponudnik identitete `google` (Keycloakov ponudnik za Google) doda na prijavno stran povezavo *Google*. Odjemalec pri
  Googlu pride iz nastavitev: `GOOGLE_CLIENT_ID` in `GOOGLE_CLIENT_SECRET`, v produkciji oba iz `IDENTITY_ENV`. Obsegi
  `openid email profile`; Googlovi žetoni se ne hranijo.
- `trustEmail` je vklopljen: naslov, ki ga je potrdil Google, šteje za potrjen. Profil se od Googla vzame samo ob prvi
  prijavi (`syncMode` `IMPORT`).
- Nov naslov: prva prijava ustvari račun z uporabniškim imenom `google.<Googlov id računa>`, nikoli po imenu osebe.
- Naslov obstoječega računa: realmov tok prve prijave `chance first broker login` ne ustvari drugega računa in ne
  poveže sam. Pokaže *Account already exists* in Google poveže šele po geslu tega računa in, če ga račun ima, po
  enkratni kodi. Kdor gesla ne pozna, uporabi *Forgot Password?*: povezava gre na naslov računa.
- Storitve ne vedo, kako se je kdo prijavil: žeton vedno izda Keycloak, z isto organizacijo in vlogo.

**Zaščita pred prevzemom računa.** Vsaka pot do tujega računa in kako je zaprta:

| Pot | Keycloak sam | Pri nas |
|---|---|---|
| Registracija s tujim naslovom, ki ga lastnik pozneje uporabi pri prijavi z Googlom | poveže Google z računom po povezavi iz pošte; kdor se je registriral, obdrži geslo | povezava šele po geslu računa; registracija geslo nastavi šele po povezavi iz pošte, zato ga tisti, ki se je registriral, nikoli nima |
| Lastnik naslova odpre potrditveno povezavo računa, ki ga je ustvaril nekdo drug | povezava potrdi naslov; z geslom na obrazcu za registracijo ima tisti, ki se je registriral, geslo potrjenega računa | gesla na obrazcu ni; izbere ga, kdor odpre povezavo |
| Prijava z lastnim Googlom ustvari račun s tujim naslovom | prvi tok prijave ima stran za pregled profila z naslovom, ki se da spremeniti | tok brez pregleda profila |
| Prijavljen uporabnik si naslov spremeni v tujega | brez zahtevanega dejanja `UPDATE_EMAIL` sprememba brez pošte; z njim povezava v katerem koli brskalniku prestavi račun na nov naslov kot potrjen | uporabniki naslova ne spreminjajo; obrazci ga kažejo samo za branje, sporočilo o spremembi nima povezave, povezava pa bi veljala eno sekundo |
| Registracija pod imenom, ki bi ga dobila prva prijava z Googlom, ali z naslovom kot imenom | prijava z Googlom najde ta račun in se ustavi pri tujem računu | ime `google.<id>`; uporabniško ime ne sme vsebovati `@` |

Kratke življenjske dobe: prijavna stran velja 15 minut (Keycloakova privzeta vrednost je 30), stran zahtevanega
dejanja 5 minut, povezava iz pošte 5 minut. Preverjanje realma zavrne daljše.

**Varnostne nastavitve.** TLS za zunanje zahteve, zaščita pred ugibanjem gesel (brute force), gesla vsaj 12 znakov,
žeton dostopa velja 5 minut, žeton za osvežitev se lahko uporabi enkrat in največ enkrat ponovi. Ponovitev
je za obnovo, katere odgovor se je izgubil na poti; brez nje bi se seja končala v vseh zavihkih. Žetona offline ne dobi nihče:
velja mesec dni in preživi ponastavitev gesla, zato bi z njim profil računa bral tudi tisti, ki pozna samo staro geslo. V vrednostih prod
NetworkPolicy do Keycloaka spusti samo prehod, preverjanje žetonov na prehodu in pode v `prod`, do vrat za upravljanje
pa samo opazovanje (v AKS jo uveljavlja Cilium, [10](10-vecnajemnistvo.md)).

**Preverjanje realma.** `src/realm-check.ts` ob vsakem testu preveri datoteko realma: dovoljeni so le znani odjemalci,
vsak z natanko določenimi tokovi, obsegi in preslikovalniki (mappers). Preslikovalnik, ki bi v žeton lahko zapisal
`platform-admin` ali organizacijo, gradnjo ustavi. Enako jo ustavijo daljše seje, šibkejša zaščita pred ugibanjem gesel ali
skrbnik platforme, ki bi smel upravljati tudi Keycloak.

## Analiza

- **Keycloak namesto Azure AD (Entra ID).** Keycloak teče v gruči, je odprtokoden in podpira organizacije (več
  najemnikov z ločenimi člani in vlogami), kar je jedro naše zasnove. Z Entra ID bi bili vezani na imenik univerze in
  bi organizacije modelirali sami. Cena: Keycloak vzdržujemo in ga varnostno posodabljamo sami.
- **Ena organizacija v žetonu.** Žeton z vsemi organizacijami bi storitve prisilil, da izberejo pravo iz zahteve, kar
  je lahko ponarediti. Z eno organizacijo v žetonu je najemnik vedno tisti, za katerega se je uporabnik prijavil;
  preklop pomeni novo prijavo.
- **Vloge v skupinah organizacije, ne v vlogah realma.** Vloga realma bi veljala v vseh organizacijah uporabnika;
  skrbnik ene organizacije bi bil skrbnik vseh.
- **Kratek žeton dostopa** (5 minut) omeji škodo ukradenega žetona; obnova z enkratnim žetonom za osvežitev pokaže
  ponovno uporabo ukradenega žetona. Cena dovoljene ponovitve: kdor bi žeton ukradel, ga lahko uporabi enkrat, preden naslednja
  uporaba konča vse, kar je aplikacija dobila iz seje.
- **Google prek Keycloaka** namesto prijave z Googlom v spletnem vmesniku: Keycloak ostane edini izdajatelj žetonov,
  zato storitve, prehod in vloge ostanejo enaki. Cena: odjemalca pri Googlu je treba ustvariti in vzdrževati, prijava
  z drugim ponudnikom pa odpre nove poti do tujih računov, zato potrebuje svoja pravila.
- **Povezava z obstoječim računom po njegovem geslu** namesto po povezavi iz pošte (Keycloakov privzeti tok) ali
  samodejno po naslovu (`idp-auto-link`). Povezava iz pošte dokaže le naslov in ne spremeni gesla, zato bi kdo, ki je
  račun ustvaril s tujim naslovom, ohranil vstop. Cena: lastnik, ki gesla ne pozna, gre skozi ponastavitev.
- **Brez samopostrežne spremembe naslova.** Naslov je identiteta: po njem Keycloak poveže Google, tenants po potrditvi
  naslova dovoli ustvariti organizacijo. Keycloakova sprememba naslova prestavi račun na nov naslov za kogarkoli, ki
  odpre povezavo. Cena: naslov spremeni skrbnik na prošnjo.
- **Geslo pred organizacijo.** Keycloakov privzeti tok bi vsakomur, ki vpiše tuje uporabniško ime, pokazal, ali račun
  obstaja in v katerih organizacijah je. Lasten tok to skrije, stane pa en obisk Keycloaka več: član več organizacij
  ob prijavi organizacijo izbere v drugem koraku, ki gesla ne zahteva.
- **Ena lastna predloga namesto cele teme.** Tema podeduje vse ostale strani Keycloaka, zato jih posodobitev Keycloaka
  popravi brez nas. Berljivega imena nismo zapisali v ime organizacije v Keycloaku, ker storitve organizacijo iščejo po
  id najemnika. Cena: predlogo je treba ob novi različici Keycloaka primerjati z izvirno.
- **Ime iz Googlovega id**, ne iz imena ali naslova osebe: ime, ki ga je mogoče uganiti, bi lahko kdo zasedel vnaprej
  in prvo prijavo z Googlom preusmeril k svojemu računu.
- **Pravila v preverjanju realma, ne samo v datoteki.** Vsaka nastavitev zaščite je pravilo s testom, ki brez nje
  pade. Kasnejša sprememba realma, ki bi zaščito tiho izklopila, tako ustavi gradnjo.

## Dokazi

- Testi preverjanja realma v identity (`tests/realm.test.ts`): datoteko realma spreminjajo po eno nastavitev naenkrat
  in pričakujejo, da preverjanje imenuje napako (izklopljena ponastavitev, drug ponudnik, tok prve prijave s pregledom
  profila, brez gesla ali enkratne kode, izklopljen `UPDATE_EMAIL`, daljša življenjska doba, `@` v uporabniškem imenu,
  potrditveno sporočilo brez opozorila, prijava, ki vpraša samo za uporabniško ime ali za organizacijo uporabnika, ki
  ga še ne pozna ...). Zagonski skript zavrne `@` v imenu skrbnika platforme, poseben test pa drži vzorec skripta in
  sheme charta enak vzorcu profila uporabnika.
- Integracijski testi prijave v brskalniku na pravem Keycloaku: prijavna stran ima uporabniško ime, geslo, Google,
  registracijo in ponastavitev gesla; član dveh organizacij in ime, ki ga nihče nima, dobita enake strani, dokler geslo
  ni pravilno; prvi žeton člana ene organizacije jo vsebuje, člana več organizacij nobene, njegova seja pa nato dobi
  izbirnik brez gesla, žeton izbrane organizacije, isto organizacijo po osvežitvi in drugo organizacijo po imenu brez
  strani; uporabnika z enkratno kodo vpraša zanjo po geslu.
- Izbirnik teme, prebran tak, kot ga Keycloak streže: ime z `&` in `<` je ubežano, ustavljena organizacija je
  označena in člana vseeno prijavi, organizacija brez atributov pokaže id najemnika.
- Integracijski test registracije: prek Keycloakovega obrazca registrira novo osebo, v Mailpitu prebere potrditveno
  sporočilo s povezavo v realm in preveri, da račun do povezave nima ne potrjenega naslova ne gesla; povezava, odprta
  v drugem brskalniku, da geslo temu brskalniku.
- Integracijski testi prijave prek ponudnika (`tests/integration/keycloak.integration.test.ts`). Googla test ne more
  upravljati, zato ga nadomesti drug realm istega Keycloaka kot ponudnik OpenID Connect. Prijava z novim naslovom
  ustvari potrjen račun z imenom po id ponudnika. Prijava z naslovom obstoječega računa se ustavi pri *Account already
  exists*, zavrne napačno geslo, od računa z enkratno kodo zahteva kodo in poveže šele nato. Zahteva za drug naslov ne
  spremeni ničesar.
- Prijava, registracija, preklop organizacije in strani po vlogah v spletnem vmesniku ([15](15-graficni-vmesnik.md)).
- AKS, 25. 12. 2026: realm odgovarja na javnem naslovu, prijavna stran ponudi registracijo, ponastavitev gesla in Google.
  API brez žetona vrne 401, `/admin` in `/realms/master` sta od zunaj zaprta (403).
- AKS, 27. 12. 2026: na javnem naslovu sta uspeli prijava s pravim računom Google in prijava skrbnika platforme, ki je nato
  ustavil in spet aktiviral organizacijo ([10](10-vecnajemnistvo.md#dokazi)). Potrditvena pošta prek Gmaila deluje od prejšnjega
  dne ([8](08-namestitev-v-oblak.md#dokazi)).

## Omejitve in naslednji koraki

- Odjemalca pri Googlu je treba ustvariti ročno. Brez `GOOGLE_CLIENT_ID` in `GOOGLE_CLIENT_SECRET` v `IDENTITY_ENV` ter brez
  naslova pošiljatelja in prijave za pošto se Keycloak ne zažene. Lokalno povezava *Google* ne deluje, ker Google
  nadomestnega odjemalca ne pozna.
- Kar ostane odprto: kdor pozna geslo računa ali bere njegov poštni predal (ponastavitev), ima račun, pri skrbniku
  platforme tudi povezavo z Googlom. Na strani za geslo obstoječega računa lahko oseba vpiše drugo uporabniško ime in
  tako Google poveže z drugim računom, katerega geslo pozna. Prijavljen uporabnik lahko v konzoli računa poveže in
  odstrani ponudnike.
- Začasno geslo skrbnika platforme je skrivnost namestitve do prve prijave.
- Realm, uvožen pred temi nastavitvami, jih dobi samo z ročnimi koraki iz README; preverjanje realma bere le
  datoteko, ne realma v Keycloaku.
