# 15. Grafični vmesnik

| Obvezna | Točke | Stanje |
|---|---|---|
| da | 5 | ✓ narejeno |

## Zahteva

Razvijte grafični uporabniški vmesnik za aplikacijo.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Ogrodje (React, Angular, Vue.js) | ✓ | React z Vite in TypeScriptom, repozitorij [web](https://github.com/RSO-ekipa10/web) |
| Vsaj dve podstrani | ✓ | štirinajst strani, spodaj |
| Komunikacija z mikrostoritvami prek REST | ✓ | REST prek API prehoda, na istem izvoru kot aplikacija; pregled trgov prek GraphQL ([17](17-graphql-in-grpc.md)) |

## Kaj smo naredili

Spletna aplikacija na eni strani (SPA). Uporabnik se prijavi ali registrira pri Keycloaku, aplikacija nato kliče REST
API-je storitev skozi prehod. Meni in strani so odvisni od vloge v trenutni organizaciji.

Na širokem zaslonu je meni stranska vrstica z izbiro organizacije, stanjem kreditov in vnosi po skupinah (trgovanje,
organizacija, platforma, račun); na ozkem zaslonu se skrije za gumb. Denarnica in portfelj pokažeta številke kot
ploščice, stran trga ima ceni DA in NE, grafikon cene ter ploščo za nakup in prodajo. Slogi so v dveh datotekah CSS, za
svetlo in temno temo in od širine telefona naprej, brez slogov v vrsticah.

| Stran | Pot | Vloga | Kaj dela |
|---|---|---|---|
| Profil | `/profile` | vsi | uporabnik, trenutna organizacija in vloga, vse organizacije s preklopom |
| Nova organizacija | `/organizations/new` | vsi | ustvari organizacijo; ustvarjalec postane skrbnik |
| Pridruži se | `/join` | vsi | sprejme kodo vabila |
| Organizacije | `/platform/tenants` | skrbnik platforme | seznam organizacij, ustavitev in ponovna aktivacija |
| Vabila | `/organization/invites` | skrbnik organizacije | koda vabila z vlogo, številom uporab in rokom; seznam odprtih vabil in preklic |
| Člani | `/organization/members` | skrbnik organizacije | člani in sprememba vloge |
| Revizijska sled | `/audit` | skrbnik organizacije | vnosi od najnovejšega, filter, podrobnosti vnosa, preverjanje verige, izvoz v datoteko |
| Denarnica | `/wallet` | člani | stanje, njegova okvirna vrednost v drugih valutah, polog, dvig |
| Vrnitev s plačila | `/deposits/success`, `/deposits/cancelled` | člani | spremlja polog do končnega stanja |
| Trgi | `/markets` | člani | seznam trgov s ceno DA in prometom, filter po stanju; skrbnik ustvari osnutek in določi, kdo sme trg deliti |
| Trg | `/markets/:id` | člani | cena in njena zgodovina, nakup in prodaja delnic, povezave za deljenje; skrbnik odpre, zapre, razreši z DA, NE ali INVALID |
| Pregled trgov | `/market-data` | člani | cena, njena sprememba in potek v 24 urah ali 7 dneh, po deset trgov |
| Deljeni trg | `/share`, `/share/ready` | vsi, tudi brez prijave | kaj povezava pokaže o trgu, pridružitev organizaciji in pot do trga |
| Portfelj | `/portfolio` | člani | stanje, pozicije s trenutno ceno in ocenjeno vrednostjo, zadnji posli, izplačila, financirani trgi |

## Kako deluje

- **Prijava.** Tok avtorizacijske kode s PKCE (S256) pri realmu `chance`, javni odjemalec `web`, knjižnica
  oidc-client-ts. Žetoni so v `sessionStorage`, nikoli v `localStorage`; žeton dostopa velja 5 minut in se obnovi z
  žetonom za osvežitev. Sejo konča samo zavrnjena obnova. Če Keycloak ne odgovori, se obnova ponovi (do petkrat v
  zadnji minuti žetona, premori z naključnim odmikom), stran, naložena med izpadom, pa sejo ohrani za naslednji poskus.
- **Registracija.** Na strani za prijavo je ob gumbu *Sign in* še *Create account*: ista zahteva s parametrom
  `prompt=create`, za katerega Keycloak namesto prijave odpre svoj obrazec za registracijo, zato aplikacija nima
  svoje strani za registracijo. Povezavo iz pošte program za pošto navadno odpre v novem zavihku. Keycloak tam potrdi
  naslov, vpraša za geslo in pošlje zavihek nazaj v aplikacijo, a stanje prijave hrani `sessionStorage` zavihka, ki je
  prijavo začel, zato ga novi zavihek nima. Takrat aplikacija enkrat na zavihek začne navadno prijavo, ki jo Keycloak
  zaradi obstoječe seje takoj odobri: novi zavihek se prijavi sam in odpre začetno stran, prvega lahko uporabnik zapre.
  Druge napake ob vrnitvi pokažejo stran z napako.
- **Organizacija seje.** Prva prijava zahteva obseg `chance-organization`. Če prvi žeton nima organizacije (član več
  organizacij), se aplikacija v isti seji prijavi še enkrat in Keycloak pokaže izbirnik brez gesla; to naredi enkrat na
  uporabnika in zavihek, zato se vrnitev brez izbire ne ponavlja. Preklop je nova prijava z obsegom
  `chance-organization:<alias>` brez obrazca; aplikacija ostane na isti strani ali gre na seznam, če druga
  organizacija te strani nima (en trg, vrnitev s plačila). Preklop v organizacijo, katere član uporabnik ni (več),
  Keycloak 26.8 ne zavrne z napako: znova vpraša za geslo in vrne žeton brez organizacije (za neznano organizacijo
  vrne `invalid_scope`). Aplikacija to prepozna, obnovi prejšnjo sejo in na strani, kamor se vrne, pove "Could not
  switch to <ime>: you are not a member of it any more."; ime nese stanje prijave. Tiho se prejšnja seja obdrži le
  po tipki Nazaj, v novem zavihku in za izbirnik, ki mu je potekel čas; druge napake ob vrnitvi pokažejo stran z
  napako.
- **Žeton vedno za eno organizacijo.** Navadni prijavi takoj sledi še ena, brez obrazca, ki organizacijo imenuje. Seja
  navadnega obsega bi namreč ob prvi obnovi izgubila vlogo, ko bi se uporabnik pridružil še drugi organizaciji.
- **Dva zavihka, dve organizaciji.** Keycloak ima za vse zavihke brskalnika eno sejo in v obnovljeni žeton zapiše organizacijo
  zadnje prijave, tudi če je bila v drugem zavihku. Zavihek si zato zapomni svojo organizacijo in z žetonom za drugo ne pošlje
  ničesar. Namesto strani pove, da je drug zavihek šel naprej, in ponudi vrnitev.
- **Tipka Nazaj po preklopu ali odjavi.** Brskalnik lahko prejšnjo stran vrne iz pomnilnika takšno, kot je bila: z imenom in
  stanjem prejšnje organizacije, medtem ko bi njeni obrazci delovali že v novi. Aplikacija ob vrnitvi primerja prikazano sejo z
  zdajšnjo, stran izprazni in jo naloži znova. nginx poleg tega `index.html` pošlje z `no-store`, zato je Firefox sploh ne hrani.
- **Zavrnjena obnova.** Seja pri Keycloaku pogosto še živi, tudi ko žetona za osvežitev ne sprejme več, na primer v podvojenem
  zavihku. Aplikacija zato enkrat poskusi prijavo brez obrazca in šele nato pokaže stran za prijavo. Če se je v brskalniku
  medtem prijavil kdo drug, zavihek pove, da je seja potekla; sam od sebe nikoli ne postane zavihek drugega uporabnika.
- **Nova organizacija ali pridružitev.** Ko seznam članstev novo organizacijo vsebuje in Keycloak jo že pozna, seja sama
  preide vanjo in to pove. V ustavljeno organizacijo nikoli ne preide sama, ponudi le preklop. Medtem izbirnik
  organizacije ne začne svoje prijave, zato se prehod in izbirnik ne prehitevata.
- **Ustavljena organizacija.** Gumbi za dejanja, ki jih storitve zavrnejo (nakup, prodaja, nov trg, dejanja na trgu,
  nove povezave za deljenje, vabila, sprememba vloge), so izklopljeni z opombo, polog prav tako, ker pasica ustavljene
  organizacije obljubi le branje in dvig. Branje, dvig, ponudba za nakup ali prodajo in preklic povezav delujejo.
- **Isti izvor.** Prehod streže aplikacijo na `/` in API-je na `/v1/...`, zato brskalnik ne potrebuje CORS, piškotki
  in žetoni pa ne gredo na drug izvor.
- **Klici API.** En odjemalec doda žeton, prebere napake RFC 9457 in jih pokaže z razlogom in nasvetom (premalo
  kreditov s povezavo na denarnico, ustavljena organizacija, ...). Obrazci preverijo meje iz pogodb, preden pošljejo.
- **Nič ne čaka v nedogled.** Klic API ima 35 s (prehod odgovori po 30 s), izvoz 240 s, zahteva k ponudniku identitet in
  branje `config.json` 10 s; nato stran pove, kaj ni odgovorilo, in ponudi nov poskus. Stran, ki se pri izrisu pokvari,
  zamenja sporočilo, meni in druge strani delajo naprej.
- **Denar.** Zneski pridejo v mikroenotah (1 kredit = 1 000 000) in se izpišejo s celoštevilsko aritmetiko, nikoli prek
  števil s plavajočo vejico, z dvema decimalkama in zaokroženi navzdol, da nikoli ne kažejo več, kot je na računu. Dvig
  teče eden naenkrat in vsak ostane na seznamu.
- **Nakup in prodaja.** Oboje ima dva koraka: ponudba in potrditev. Trgovec kupi za cele kredite ali proda delnice, tudi
  vse naenkrat. Zahteva nosi ključ idempotentnosti in mejo: nakup najvišjo povprečno ceno (ponudba + 1 %), prodaja
  najmanjši izkupiček (ponudba - 1 %). Če so se ponudbe vmes spremenile, trading zato zavrne, stran pa pokaže novo
  ponudbo. Kadar bot nima dovolj ponudb, obrazec pove, koliko je mogoče.
- **Neznan izid.** Odgovor na nakup se lahko izgubi: povezava se prekine, prehod vrne `504` ali pa storitvi med
  potrditvijo izgine baza (`503 database_unavailable`). Stran takrat ne trdi, da ni bilo kupljeno nič, ampak da izid še
  ni znan. Znova prebere stanje in delnice ter ponudi isto zahtevo z istim ključem, ki se nikoli ne izvede dvakrat; šele
  odgovor nanjo pove, ali je prva uspela. Nov trg ključa nima, zato skrbnik tam najprej pogleda osnutke, ki jih stran
  znova prebere ([web #30](https://github.com/RSO-ekipa10/web/pull/30)).
- **Osvežitev strani** ključa ne izgubi: shrani se v `sessionStorage` zavihka, še preden gre zahteva na pot, ločeno po
  uporabniku, organizaciji in obrazcu, največ pet zahtev za en dan. Trgovec po osvežitvi dobi ponujeno isto naročilo z
  isto mejo cene, da ga pošlje znova ali pozabi; v denarnici isti znesek konča prvi polog ali dvig. Vsebina se pred
  uporabo preveri, brez delujoče shrambe pa ključ ostane v pomnilniku strani.
- **Cene.** Seznam trgov, stran trga in portfelj berejo cene iz market-data prek REST. Grafikon je lasten SVG s črto od
  0 do 1 kredita; bralnik zaslona dobi stavek, gumb pa odpre tabelo s številkami. Po poslu stran bere z njegovo številko
  (`afterSequence`), zato starega stanja nikoli ne pokaže kot novega. Če posla po petih branjih še ni, prebere
  najnovejšo ceno brez njega in pove, da je posel sklenjen, graf pa se še osvežuje.
- **Pregled trgov.** Vsakih deset trgov pride z dvema poizvedbama GraphQL: najprej trgi, nato vse njihove zgodovine
  ([17](17-graphql-in-grpc.md)).
- **Ko market-data ne odgovori,** trgovanje deluje naprej. Seznam po 5 sekundah pride iz markets, brez cen, in to pove.
  Portfelj pokaže vse razen cen, na strani trga pa napako dobi samo plošča s ceno. V pregledu trgov zgodovina, ki
  spodleti, ne skrije trga in njegove cene; znova se preberejo le manjkajoče.
- **Portfelj.** Vrednost delnic je število delnic po trenutni ceni in se imenuje ocena, ker prodaja vzame ponudbe, ki so
  takrat na voljo. Vsota je prikazana le, če je znana cena vsakega trga.
- **Vodenje trga.** Skrbnik odpre, zapre in razreši trg, vsak korak po potrditvi. Pri INVALID potrditev razloži, da se
  trg razveljavi in da vsak dobi vrnjeno, kar je vplačal, zmanjšano za izkupiček prodaj
  ([12](12-event-sourcing-in-cqrs.md)).
- **Deljenje trga.** Povezavo naredi, komur to dovoli pravilo trga: za člane, za izbrane e-poštne naslove ali za vse,
  privzeto za en teden. Prikazana je enkrat, preklicati jo je mogoče kadarkoli. Žeton je v naslovu za znakom `#`
  (`/share#<žeton>`), ki ga brskalnik strežniku nikoli ne pošlje. Aplikacija ga takoj odstrani iz naslova, pošilja samo
  v telesu zahtev in ga med prijavo hrani v `sessionStorage` zavihka. Kdor še ni član, se lahko pridruži z enim gumbom,
  nato mu stran odpre trg.
- **Konec trgovanja.** Po času zaprtja trading ne sprejme nakupov in prodaj, čeprav je trg v markets še za kratek čas
  odprt, dokler ga storitev ne zapre ([13](13-izolacija-in-toleranca-napak.md)). Seznam, stran trga in portfelj zato
  pokažejo *Trading ended*, stran trga skrije obrazca za nakup in prodajo ter pove, da se trg zapre sam, razreši pa ga
  skrbnik.
- **Revizijska sled.** Filter (vrste dogodkov, od, do, glavni id, izvajalec, id korelacije) se preveri, preden se
  pošlje, in pošlje šele ob *Apply*. Podrobnosti vnosa pokažejo id-je, obe zgoščeni vrednosti in podatke dogodka.
  Preverjanje verige (`GET /v1/audit/verify`) teče samo na zahtevo, ker audit zanj prebere ves dnevnik; odgovor
  `503 verify_busy` pokaže, koliko počakati. Dolg dnevnik audit prebere po delih: stran zahteva enega za drugim in pove, koliko
  vnosov je že v redu, preverjanje pa se da ustaviti in nadaljevati.
- **Izgubljen odgovor pri novi organizaciji.** Zahteva nima ključa idempotentnosti, zato stran po izgubljenem odgovoru prebere
  seznam organizacij. Če je nova že na njem, gre naprej, sicer ponudi isto zahtevo z istim kratkim imenom, ki obstaja le enkrat.
- **Izvoz revizijske sledi.** Ko `config.json` navede naslov funkcije za izvoz (`auditExportUrl`), stran ponudi
  izvoz v CSV ali JSON Lines ([16](16-serverless-funkcija.md)). Zahteva nese uporabnikov žeton in uporabljeni filter,
  ne tistega, ki je šele vpisan. Datoteka dobi ime, ki ga da funkcija, ali `audit-<organizacija>-<dan UTC>.<oblika>`,
  če ga brskalnik ne sme prebrati; datoteka, ki jo je skrajšala zgornja meja funkcije, se tako tudi imenuje, in
  datoteka, za katero tega ni mogoče vedeti, nikoli ne velja za celo. Ker naslov dobi žeton, ga Helm chart sprejme
  le z `https`, `config.json` pa navaden `http` le za `localhost`. Brez nastavitve se stran ne spremeni. V AKS je nastavljen
  od 26. 12. 2026.
- **Izgubljen odgovor.** Zahteva lahko uspe, odgovor pa se na poti izgubi. Denarnica zato takrat ne trdi, da dviga ni bilo: napiše,
  da izid še ni znan in da je isti znesek varno poslati še enkrat, ker ostane ključ `Idempotency-Key` isti. Tako je tudi pri
  nakupu, prodaji in dejanjih skrbnika. Sprememba vloge, preklic in pridružitev ključa nimajo, ker ponovitev ničesar ne
  spremeni; tudi tam stran pove, da izid še ni znan. Nejasen dvig ostane na strani tudi po osvežitvi, dokler ga uporabnik ne pošlje znova ali
  pozabi. Ponovitev vrne prvi dvig, kar stran tudi napiše, sicer bi bil videti kot drugi. Pošlje se tudi, ko je stanje že
  nižje od zneska, ker je prvi poskus kredite morda že vzel.
- **Tipkovnica.** Obrazec ali vprašanje, ki nadomesti gumb, dobi fokus in ga ob preklicu, tipki Escape ali odgovoru
  vrne, zato fokus nikoli ne skoči na začetek strani.
- **Strežba.** Slika v dveh stopnjah: Node.js zgradi aplikacijo, uradna slika nginx jo streže brez pravic root.
  Datoteke z zgoščeno vrednostjo v imenu se hranijo v predpomnilniku eno leto, `config.json` se vedno
  preveri, `index.html` pa se ne hrani, zato je nova različica vidna takoj. Vsak odgovor ima varnostne glave in Content-Security-Policy brez vrinjenih skript. Izvor funkcije za
  izvoz se doda v `connect-src` ob zagonu vsebnika, samo če je nastavljen.

## Analiza

- **SPA na istem izvoru kot API.** Ločen izvor bi zahteval CORS in bi žetone pošiljal čez izvore. Prehod je že tu,
  zato je aplikacija le še ena pot.
- **PKCE in javni odjemalec.** Aplikacija v brskalniku ne more hraniti skrivnosti odjemalca; PKCE prepreči, da bi
  prestreženo avtorizacijsko kodo uporabil kdo drug.
- **`sessionStorage` namesto `localStorage`.** Žetoni ne preživijo zaprtja zavihka in niso skupni vsem zavihkom;
  ob kratki veljavnosti žetona je to sprejemljiva cena za manjšo izpostavljenost.
- **Konfiguracija ob zagonu** (`/config.json`) namesto vgrajene ob gradnji: ista slika za vsa okolja.
- **Registracija pri Keycloaku** namesto lastnega obrazca: geslo in potrditveno pošto vidi samo Keycloak, pravila
  zaščite računov pa ostanejo na enem mestu ([24](24-iam-oauth2-oidc.md)). Cena: obrazec ima Keycloakov videz.
- **Izklopljeni gumbi poleg zavrnitve storitve.** Storitve ustavitev organizacije uveljavijo same; vmesnik isto pravilo
  pokaže vnaprej, da uporabnik ne pošilja zahtev, ki bodo zavrnjene. Cena: pravilo je zapisano dvakrat.
- **»Ne vemo« namesto »ni uspelo«.** Trgovec, ki bi po izgubljenem odgovoru prebral, da ni kupil ničesar, bi kupil še
  enkrat. Zato stran loči zavrnitev od neznanega izida. Cena: za vsako kodo napake mora vedeti, ali je bila sprememba
  lahko narejena.
- **Cene iz bralnega modela, z rezervo.** Seznam iz market-data ima cene, a zaostaja za trenutek; markets je izvor, a
  cen nima. Uporabimo oba, zato izpad bralnega modela vzame le cene.
- **Lasten grafikon** namesto knjižnice: ena črta in nekaj oznak ne odtehtajo nove odvisnosti.
- **Zaokroževanje navzdol.** Zaokrožen navzgor bi znesek lahko pokazal več, kot je na računu, in uporabnik bi zahteval
  dvig, ki ga storitev zavrne.

## Dokazi

- **Izgubljen odgovor v AKS**, 26. 12. 2026. Program je v brskalniku dvignil 3 kredite in odgovor na poti prestregel: zahteva
  je do storitve payments prišla, stran pa odgovora ni dobila. Isti znesek, poslan še enkrat, je vrnil prvi dvig in ne drugega;
  stanje je bilo nižje za 3 kredite, ne za 6. Dan pozneje je enako uspelo z novo denarnico, ki nepotrjeni dvig našteje, dokler
  njegov izid ni znan.
- **Ustavljena organizacija v AKS**, 27. 12. 2026: pasica nad stranjo trga in opombi pri nakupu in prodaji
  ([slika](10-vecnajemnistvo.md#dokazi)).
- Testi strani, odjemalca API in prijave (Vitest, Testing Library), tudi preizkus, da prijava pošlje izziv S256.
  Vsak klic gre na lažni API (MSW), ki zahtevo in odgovor preveri proti kopijam pogodb storitev.
- Registracija: `tests/oidc.test.ts` (parameter `prompt=create` na zahtevi za avtorizacijo), `tests/app.test.tsx` in
  `tests/auth-context.test.tsx` (gumb in zahteva za obrazec za registracijo; vrnitev v zavihek brez stanja prijave
  začne eno navadno prijavo, druga taka vrnitev pokaže napako).
- Preklop organizacije: `tests/auth-context.test.tsx` in `tests/oidc.test.ts` (zavrnjen preklop z obnovljeno sejo in
  sporočilom, `invalid_scope`, katere napake se tiho obdržijo), `tests/organizations.test.tsx` (ena prijava, ko
  pridružitev prestavlja sejo).
- Trgovanje: `tests/selling.test.tsx` (ponudba, meja, prodaja vseh delnic), `tests/unknown-outcome.test.tsx` (izgubljen
  odgovor pri nakupu, prodaji in dejanjih skrbnika, isti ključ ob ponovitvi), `tests/price-chart.test.tsx`.
- Pregled trgov: `tests/market-data-page.test.tsx` in `tests/market-data-graphql.test.ts`; lažni API poizvedbi izvede
  nad kopijo sheme storitve in z njenimi omejitvami.
- Deljenje: `tests/share-market.test.tsx` (vrste povezav, prikaz enkrat, preklic) in `tests/share-page.test.tsx`.
- Izpadi: `tests/renewal.test.ts` in `tests/auth-context.test.tsx` (obnova seje med izpadom, konec samo ob zavrnitvi),
  `tests/api-client.test.ts` in `tests/config.test.ts` (časovne omejitve), `tests/page-boundary.test.tsx` (pokvarjena
  stran), `tests/wallet.test.tsx` (en dvig in en polog ob dvojnem kliku, isti ključ po izgubljenem odgovoru).
- Revizijska sled: `tests/audit.test.tsx` (seznam, podrobnosti, kazalec, filter, preverjanje verige in `verify_busy`)
  in `tests/audit-export.test.tsx` (nastavitev, zahteva s filtrom in žetonom, ime datoteke, napake, fokus).
- Konec trgovanja, dve decimalki in ustavljena organizacija: `tests/markets.test.tsx`, `tests/market-page.test.tsx`,
  `tests/portfolio.test.tsx`, `tests/balance.test.tsx`, `tests/organizations.test.tsx`.
- V AKS: avtomatiziran brskalnik je na javnem naslovu opravil celoten tok, od registracije do dviga, brez napake v naših
  skriptah (vse takratne strani na širini računalnika, prijava tudi na širini telefona;
  [8](08-namestitev-v-oblak.md#dokazi)).
- Isti preizkus 26. 12. 2026 ob 22.35 je opravil tudi prodajo, grafikon cene in pregled trgov ter odprl portfelj z oceno
  vrednosti delnic, zadnjimi posli in izplačili.
- Deljenje trga v AKS, isti dan ob 19.41: povezava za vse je trg odprla brez prijave, povezava za izbrane osebe je neprijavljenega
  zavrnila, preklicana ni odprla ničesar.
- Razrešitev z INVALID v AKS, 27. 12. 2026 ob 16.30, z gumbom na strani trga. Trgovec je kupil delnice DA za 1.000 kreditov in jih
  500 prodal za 264,04. Po razrešitvi je imel spet 10.000 kreditov kot pred nakupom, ustvarjalec trga pa spet 50.000, skupaj z
  10.000 krediti financiranja. V portfelju je izplačilo zapisano kot vračilo.

Polog je potrjen na strani ponudnika in takoj viden v stanju:

![Potrjen polog](slike/polog.png)

Portfelj trgovca z odprtima položajema na obeh straneh trga:

![Portfelj](slike/portfelj.png)

## Omejitve in naslednji koraki

- Nakup z neznanim izidom je vezan na zavihek: v drugem zavihku ali po njegovem zaprtju ga trgovec preveri v portfelju.
