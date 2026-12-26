# 15. Grafični vmesnik

| Obvezna | Točke | Stanje |
|---|---|---|
| da | 5 | ✓ narejeno |

## Zahteva

Razvijte grafični uporabniški vmesnik za aplikacijo.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Ogrodje (React, Angular, Vue.js) | ✓ | React z Vite in TypeScriptom, repozitorij [web](https://github.com/RSO-ekipa10/web) |
| Vsaj dve podstrani | ✓ | dvanajst strani, spodaj |
| Komunikacija z mikrostoritvami prek REST | ✓ | REST prek API prehoda, na istem izvoru kot aplikacija |

## Kaj smo naredili

Spletna aplikacija na eni strani (SPA). Uporabnik se prijavi ali registrira pri Keycloaku, aplikacija nato kliče REST
API-je storitev skozi prehod. Meni in strani so odvisni od vloge v trenutni organizaciji.

Na širokem zaslonu je meni stranska vrstica z izbiro organizacije, stanjem kreditov in vnosi po skupinah (trgovanje,
organizacija, platforma, račun); na ozkem zaslonu se skrije za gumb. Denarnica in portfelj pokažeta številke kot
ploščice, stran trga ima pas začetnih cen DA in NE ter ploščo za nakup. Slogi so v dveh datotekah CSS, za svetlo in
temno temo in od širine telefona naprej, brez slogov v vrsticah.

| Stran | Pot | Vloga | Kaj dela |
|---|---|---|---|
| Profil | `/profile` | vsi | uporabnik, trenutna organizacija in vloga, vse organizacije s preklopom |
| Nova organizacija | `/organizations/new` | vsi | ustvari organizacijo; ustvarjalec postane skrbnik |
| Pridruži se | `/join` | vsi | sprejme kodo vabila |
| Organizacije | `/platform/tenants` | skrbnik platforme | seznam organizacij, ustavitev in ponovna aktivacija |
| Vabila | `/admin/invites` | skrbnik organizacije | koda vabila z vlogo, številom uporab in rokom |
| Člani | `/admin/members` | skrbnik organizacije | člani in sprememba vloge |
| Revizijska sled | `/audit` | skrbnik organizacije | vnosi od najnovejšega, filter, podrobnosti vnosa, preverjanje verige, izvoz v datoteko |
| Denarnica | `/wallet` | člani | stanje, polog, dvig |
| Vrnitev s plačila | `/deposits/success`, `/deposits/cancelled` | člani | spremlja polog do končnega stanja |
| Trgi | `/markets` | člani | seznam trgov; skrbnik ustvari osnutek |
| Trg | `/markets/:id` | člani | podrobnosti, nakup DA ali NE; skrbnik odpre, zapre, razreši z DA ali NE |
| Portfelj | `/portfolio` | člani | stanje, pozicije po trgih, financirani trgi |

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
  Keycloak 26.8.2 ne zavrne z napako: znova vpraša za geslo in vrne žeton brez organizacije (za neznano organizacijo
  vrne `invalid_scope`). Aplikacija to prepozna, obnovi prejšnjo sejo in na strani, kamor se vrne, pove "Could not
  switch to <ime>: you are not a member of it any more."; ime nese stanje prijave. Tiho se prejšnja seja obdrži le
  po tipki Nazaj, v novem zavihku in za izbirnik, ki mu je potekel čas; druge napake ob vrnitvi pokažejo stran z
  napako.
- **Nova organizacija ali pridružitev.** Ko seznam članstev novo organizacijo vsebuje in Keycloak jo že pozna, seja sama
  preide vanjo in to pove. V ustavljeno organizacijo nikoli ne preide sama, ponudi le preklop. Medtem izbirnik
  organizacije ne začne svoje prijave, zato se prehod in izbirnik ne prehitevata.
- **Ustavljena organizacija.** Gumbi za dejanja, ki jih storitve zavrnejo (nakup, nov trg, dejanja na trgu, vabila,
  sprememba vloge), so izklopljeni z opombo, polog prav tako, ker pasica ustavljene organizacije obljubi le branje in
  dvig. Branje, dvig in ponudba za nakup delujejo.
- **Isti izvor.** Prehod streže aplikacijo na `/` in API-je na `/v1/...`, zato brskalnik ne potrebuje CORS, piškotki
  in žetoni pa ne gredo na drug izvor.
- **Klici API.** En odjemalec doda žeton, prebere napake RFC 9457 in jih pokaže z razlogom in nasvetom (premalo
  kreditov s povezavo na denarnico, ustavljena organizacija, ...). Obrazci preverijo meje iz pogodb, preden pošljejo.
- **Nič ne čaka v nedogled.** Klic API ima 35 s (prehod odgovori po 30 s), izvoz 240 s, zahteva k ponudniku identitet in
  branje `config.json` 10 s; nato stran pove, kaj ni odgovorilo, in ponudi nov poskus. Stran, ki se pri izrisu pokvari,
  zamenja sporočilo, meni in druge strani delajo naprej.
- **Denar.** Zneski pridejo v mikroenotah (1 kredit = 1 000 000) in se izpišejo s celoštevilsko aritmetiko, nikoli
  prek števil s plavajočo vejico, z dvema decimalkama in zaokroženi navzdol, da nikoli ne kažejo več, kot je na
  računu. Nakup pošlje ključ idempotentnosti in najvišjo povprečno ceno (ponudba + 1 %), zato trading nakup zavrne,
  namesto da bi zaračunal več, če so se ponudbe vmes spremenile. Dvig teče eden naenkrat in vsak ostane na seznamu.
- **Konec trgovanja.** Po času zaprtja trading ne sprejme nakupov, čeprav je trg v markets še za kratek čas odprt,
  dokler ga storitev ne zapre ([13](13-izolacija-in-toleranca-napak.md)). Seznam, stran trga in portfelj zato pokažejo
  *Trading ended*, stran trga skrije obrazec za nakup in pove, da trg zdaj zapre in razreši skrbnik (besedilo še ne
  omenja samodejnega zapiranja). Razrešitve z INVALID aplikacija še ne ponuja, mogoča je prek API-ja.
- **Revizijska sled.** Filter (vrste dogodkov, od, do, glavni id, izvajalec, id korelacije) se preveri, preden se
  pošlje, in pošlje šele ob *Apply*. Podrobnosti vnosa pokažejo id-je, obe zgoščeni vrednosti in podatke dogodka.
  Preverjanje verige (`GET /v1/audit/verify`) teče samo na zahtevo, ker audit zanj prebere ves dnevnik; odgovor
  `503 verify_busy` pokaže, koliko počakati.
- **Izvoz revizijske sledi.** Ko `config.json` navede naslov funkcije za izvoz (`auditExportUrl`), stran ponudi
  izvoz v CSV ali JSON Lines ([16](16-serverless-funkcija.md)). Zahteva nese uporabnikov žeton in uporabljeni filter,
  ne tistega, ki je šele vpisan. Datoteka dobi ime, ki ga da funkcija, ali `audit-<organizacija>-<dan UTC>.<oblika>`,
  če ga brskalnik ne sme prebrati; datoteka, ki jo je skrajšala zgornja meja funkcije, se tako tudi imenuje, in
  datoteka, za katero tega ni mogoče vedeti, nikoli ne velja za celo. Ker naslov dobi žeton, ga Helm chart sprejme
  le z `https`, `config.json` pa navaden `http` le za `localhost`. Brez nastavitve se stran ne spremeni. V AKS je nastavljen
  od 26. 12. 2026.
- **Izgubljen odgovor.** Zahteva lahko uspe, odgovor pa se na poti izgubi. Denarnica zato takrat ne trdi, da dviga ni bilo: napiše,
  da izid še ni znan in da je isti znesek varno poslati še enkrat, ker ostane ključ `Idempotency-Key` isti. Tako je tudi pri
  nakupu, prodaji in dejanjih skrbnika.
- **Tipkovnica.** Obrazec ali vprašanje, ki nadomesti gumb, dobi fokus in ga ob preklicu, tipki Escape ali odgovoru
  vrne, zato fokus nikoli ne skoči na začetek strani.
- **Strežba.** Slika v dveh stopnjah: Node.js zgradi aplikacijo, uradna slika nginx jo streže brez pravic root.
  Datoteke z zgoščeno vrednostjo v imenu se hranijo v predpomnilniku eno leto, `index.html` in `config.json` se vedno
  preverita. Vsak odgovor ima varnostne glave in Content-Security-Policy brez vrinjenih skript. Izvor funkcije za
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
- **Zaokroževanje navzdol.** Zaokrožen navzgor bi znesek lahko pokazal več, kot je na računu, in uporabnik bi zahteval
  dvig, ki ga storitev zavrne.

## Dokazi

- **Izgubljen odgovor v AKS**, 26. 12. 2026. Program je v brskalniku dvignil 3 kredite in odgovor na poti prestregel: zahteva
  je do storitve payments prišla, stran pa odgovora ni dobila. Isti znesek, poslan še enkrat, je vrnil prvi dvig in ne drugega;
  stanje je bilo nižje za 3 kredite, ne za 6.
- Testi strani, odjemalca API in prijave (Vitest, Testing Library), tudi preizkus, da prijava pošlje izziv S256.
  Vsak klic gre na lažni API (MSW), ki zahtevo in odgovor preveri proti kopijam pogodb storitev.
- Registracija: `tests/oidc.test.ts` (parameter `prompt=create` na zahtevi za avtorizacijo), `tests/app.test.tsx` in
  `tests/auth-context.test.tsx` (gumb in zahteva za obrazec za registracijo; vrnitev v zavihek brez stanja prijave
  začne eno navadno prijavo, druga taka vrnitev pokaže napako).
- Preklop organizacije: `tests/auth-context.test.tsx` in `tests/oidc.test.ts` (zavrnjen preklop z obnovljeno sejo in
  sporočilom, `invalid_scope`, katere napake se tiho obdržijo), `tests/organizations.test.tsx` (ena prijava, ko
  pridružitev prestavlja sejo).
- Izpadi: `tests/renewal.test.ts` in `tests/auth-context.test.tsx` (obnova seje med izpadom, konec samo ob zavrnitvi),
  `tests/api-client.test.ts` in `tests/config.test.ts` (časovne omejitve), `tests/page-boundary.test.tsx` (pokvarjena
  stran), `tests/wallet.test.tsx` (en dvig in en polog ob dvojnem kliku, isti ključ po izgubljenem odgovoru).
- Revizijska sled: `tests/audit.test.tsx` (seznam, podrobnosti, kazalec, filter, preverjanje verige in `verify_busy`)
  in `tests/audit-export.test.tsx` (nastavitev, zahteva s filtrom in žetonom, ime datoteke, napake, fokus).
- Konec trgovanja, dve decimalki in ustavljena organizacija: `tests/markets.test.tsx`, `tests/market-page.test.tsx`,
  `tests/portfolio.test.tsx`, `tests/balance.test.tsx`, `tests/organizations.test.tsx`.
- V AKS: avtomatiziran brskalnik je na javnem naslovu opravil celoten tok, od registracije do dviga, brez napake v naših skriptah (vse
  strani na širini računalnika, prijava tudi na širini telefona; [8](08-namestitev-v-oblak.md#dokazi)).

Polog je potrjen na strani ponudnika in takoj viden v stanju:

![Potrjen polog](slike/polog.png)

Portfelj trgovca z odprtima položajema na obeh straneh trga:

![Portfelj](slike/portfelj.png)

## Omejitve in naslednji koraki

- Prodaja delnic: trading jo podpira ([12](12-event-sourcing-in-cqrs.md)), stran trga je še ne ponuja.
- Trenutne cene na seznamu trgov ter cena in grafikon na strani trga (iz market-data). Seznam zdaj pride iz markets, brez
  cen, pas na strani trga pa kaže začetni ceni.
