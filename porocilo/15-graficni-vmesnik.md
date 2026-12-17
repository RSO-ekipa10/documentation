# 15. Grafični vmesnik

| Obvezna | Točke | Stanje |
|---|---|---|
| da | 5 | ✓ narejeno |

## Zahteva

Razvijte grafični uporabniški vmesnik za aplikacijo.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Ogrodje (React, Angular, Vue.js) | ✓ | React z Vite in TypeScriptom, repozitorij [web](https://github.com/RSO-ekipa10/web) |
| Vsaj dve podstrani | ✓ | enajst strani, spodaj |
| Komunikacija z mikrostoritvami prek REST | ✓ | REST prek API prehoda, na istem izvoru kot aplikacija |

## Kaj smo naredili

Spletna aplikacija na eni strani (SPA). Uporabnik se prijavi pri Keycloaku, aplikacija nato kliče REST API-je
storitev skozi prehod. Meni in strani so odvisni od vloge v trenutni organizaciji.

| Stran | Pot | Vloga | Kaj dela |
|---|---|---|---|
| Profil | `/profile` | vsi | uporabnik, trenutna organizacija in vloga, vse organizacije s preklopom |
| Nova organizacija | `/organizations/new` | vsi | ustvari organizacijo; ustvarjalec postane skrbnik |
| Pridruži se | `/join` | vsi | sprejme kodo vabila |
| Organizacije | `/platform/tenants` | skrbnik platforme | seznam organizacij, ustavitev in ponovna aktivacija |
| Vabila | `/admin/invites` | skrbnik organizacije | koda vabila z vlogo, številom uporab in rokom |
| Člani | `/admin/members` | skrbnik organizacije | člani in sprememba vloge |
| Denarnica | `/wallet` | člani | stanje, polog, dvig |
| Vrnitev s plačila | `/deposits/success`, `/deposits/cancelled` | člani | spremlja polog do končnega stanja |
| Trgi | `/markets` | člani | seznam trgov; skrbnik ustvari osnutek |
| Trg | `/markets/:id` | člani | podrobnosti, nakup DA ali NE; skrbnik odpre, zapre, razreši |
| Portfelj | `/portfolio` | člani | stanje, pozicije po trgih, financirani trgi |

## Kako deluje

- **Prijava.** Tok avtorizacijske kode s PKCE (S256) pri realmu `chance`, javni odjemalec `web`, knjižnica
  oidc-client-ts. Žetoni so v `sessionStorage`, nikoli v `localStorage`; žeton dostopa velja 5 minut in se obnovi z
  žetonom za osvežitev.
- **Isti izvor.** Prehod streže aplikacijo na `/` in API-je na `/v1/...`, zato brskalnik ne potrebuje CORS, piškotki
  in žetoni pa ne gredo na drug izvor.
- **Klici API.** En odjemalec doda žeton, prebere napake RFC 9457 in jih pokaže z razlogom in nasvetom (premalo
  kreditov s povezavo na denarnico, ustavljena organizacija, ...). Obrazci preverijo meje iz pogodb, preden pošljejo.
- **Denar.** Zneski pridejo v mikroenotah (1 kredit = 1 000 000) in se izpišejo s celoštevilsko aritmetiko, nikoli
  prek števil s plavajočo vejico. Nakup pošlje ključ idempotentnosti in najvišjo povprečno ceno (ponudba + 1 %), zato
  trading nakup zavrne, namesto da bi zaračunal več, če so se ponudbe vmes spremenile.
- **Strežba.** Slika v dveh stopnjah: Node.js zgradi aplikacijo, nginx brez pravic root jo streže. Datoteke z
  zgoščeno vrednostjo v imenu se hranijo v predpomnilniku eno leto, `index.html` in `config.json` se vedno preverita.
  Vsak odgovor ima varnostne glave in Content-Security-Policy brez vrinjenih skript.

## Analiza

- **SPA na istem izvoru kot API.** Ločen izvor bi zahteval CORS in bi žetone pošiljal čez izvore. Prehod je že tu,
  zato je aplikacija le še ena pot.
- **PKCE in javni odjemalec.** Aplikacija v brskalniku ne more hraniti skrivnosti odjemalca; PKCE prepreči, da bi
  prestreženo avtorizacijsko kodo uporabil kdo drug.
- **`sessionStorage` namesto `localStorage`.** Žetoni ne preživijo zaprtja zavihka in niso skupni vsem zavihkom;
  ob kratki veljavnosti žetona je to sprejemljiva cena za manjšo izpostavljenost.
- **Konfiguracija ob zagonu** (`/config.json`) namesto vgrajene ob gradnji: ista slika za vsa okolja.

## Dokazi

- Testi strani, odjemalca API in prijave (Vitest, Testing Library), tudi preizkus, da prijava pošlje izziv S256.

## Omejitve in naslednji koraki

- Cene in grafikon na strani trga (iz market-data), stran revizijske sledi.
- Posnetki zaslona vseh strani v tem poročilu.
