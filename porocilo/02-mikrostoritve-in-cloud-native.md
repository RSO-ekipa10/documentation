# 2. Mikrostoritve in cloud-native aplikacija

| Obvezna | Točke | Stanje |
|---|---|---|
| da | 5 | ✓ narejeno; v AKS od 25. 12. 2026, market-data od 26. 12. 2026 |

## Zahteva

Nastavite razvojno okolje in definirajte strukturo projekta, zasnujte in implementirajte aplikacijo z uporabo
arhitekture mikrostoritev ter jih namestite na gručo Kubernetes.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| IDE | ✓ | Visual Studio Code z ESLint in TypeScript; nastavitve in razhroščevanje opisujejo [navodila za lokalni razvoj](https://github.com/RSO-ekipa10/infrastructure/blob/main/local/README.md#in-the-editor) |
| Struktura projekta po dobrih praksah | ✓ | `src/`, `tests/`, `contracts/`, `helm/` v vsaki storitvi, `migrations/` v vsaki z bazo |
| Razvojno okolje z vsemi datotekami | ✓ | `package.json` in `package-lock.json`, `tsconfig.json`, `eslint.config.js`, `vitest.config.ts`, `Dockerfile`, `compose.yaml` |
| Navodila za druge razvijalce | ✓ | razdelek "Run locally" v README vsake storitve |
| Vsaj dve mikrostoritvi poleg GUI | ✓ | sedem: tri (Erik) in štiri (Dominik), [seznam](00-uvod.md#mikrostoritve) |
| Komunikacija prek HTTP ali sporočil | ✓ | REST prek prehoda, notranji klici HTTP, dogodki v NATS JetStream |
| Manifesti Kubernetes | ✓ | Helm chart v mapi `helm/` vsakega repozitorija |
| Storitve, namestitve in podi | ✓ | v chartih (Deployment, Service, ConfigMap, NetworkPolicy); v AKS je nameščenih vseh sedem mikrostoritev in spletni vmesnik |
| Cloud-native koncepti | ✓ | spodaj |
| Clean architecture | ✓ | plasti, ki jih preverja ESLint, spodaj |

## Kaj smo naredili

Aplikacija je razdeljena na sedem mikrostoritev, vsaka z eno poslovno odgovornostjo in svojimi podatki: tenants,
payments, audit, markets, trading, market-data in market-maker. Ob njih so spletni vmesnik, simulirani plačilni
ponudnik in deli platforme (prehod, identiteta, baza, posrednik, opazovanje). Vse storitve so napisane v TypeScriptu
na Node.js z enako zgradbo, orodji in pravili.

## Kako deluje

**Meje storitev** sledijo poslovnim področjem: organizacije in članstva (tenants), denar od zunaj (payments), trgi
(markets), krediti in delnice (trading), branje cen (market-data), zagotavljanje likvidnosti (market-maker) in
revizija (audit). Vsak kredit je samo v trading, zato nakup, financiranje trga in izplačilo potekajo v eni
transakciji ene storitve.

**Komunikacija.**
- Uporabnik kliče REST API-je storitev skozi prehod (`/v1/tenants`, `/v1/markets`, `/v1/trading`, ...).
- Storitev kliče drugo storitev neposredno samo, ko potrebuje odgovor takoj: payments zahteva bremenitev ob dvigu,
  markets financiranje ob odprtju trga, market-maker postavlja ponudbe bota, tenants pa vpraša markets, koga sme spustiti
  povezava za deljenje. trading ima za te klice notranja vrata, poti pod `/v1/internal` pa prehod zavrne pri vseh. Bremenitev
  gre prek gRPC, ostali klici prek REST
  ([17. GraphQL in gRPC](17-graphql-in-grpc.md)).
- Vse ostalo so dogodki: storitev objavi, kaj se je zgodilo, druge se odzovejo ([18. Event streaming](18-event-streaming.md)).

**Clean architecture.** Vsaka storitev ima iste plasti:

| Mapa | Vsebina | Sme uvoziti |
|---|---|---|
| `src/domain` | entitete, pravila, gradniki dogodkov, brez vhoda in izhoda | nič zunaj domene |
| `src/usecases` | en razred za vsak primer uporabe in vmesniki (porti) | domeno |
| `src/adapters` | PostgreSQL, NATS, izhodna tabela, odjemalci drugih storitev | primere uporabe in domeno |
| `src/web` | poti Fastify, napake RFC 9457 | primere uporabe in domeno |
| `src/main.ts` | sestavi vse skupaj | vse |

Pravilo ESLint ustavi gradnjo, če notranja plast uvozi zunanjo. Primeri uporabe se zato testirajo s shrambami v
pomnilniku, adapterji pa posebej z integracijskimi testi na pravem PostgreSQL in NATS.

**Cloud-native lastnosti.**
- Konfiguracija iz okolja, skrivnosti iz priklopljenih datotek, oboje preverjeno ob zagonu
  ([14. Upravljanje s konfiguracijo](14-upravljanje-s-konfiguracijo.md)).
- Dnevniki kot JSON na standardni izhod, nič v datoteke ([19. Beleženje](19-centralizirano-belezenje.md)).
- Brez stanja v procesu: stanje je v bazi ali v posredniku, zato lahko teče več replik: markets in trading imata v
  produkciji po dve, market-data dobi drugo ob obremenitvi. Tudi delo v ozadju je na to pripravljeno: trge ob času
  zaprtja zapira vsaka replika markets in baza poskrbi, da nobenega ne zapreta dve
  ([13](13-izolacija-in-toleranca-napak.md)).
- Hiter zagon in urejena zaustavitev: ob signalu SIGTERM storitev neha sprejemati zahteve, dokonča tekoče in zapre
  povezave v določenem vrstnem redu.
- Sonde zdravja za Kubernetes ([11. Preverjanje zdravja](11-preverjanje-zdravja.md)).
- Slika zabojnika v več stopnjah, uporabnik brez pravic root, osnovna slika pripeta na različico in povzetek (digest). V
  končnih slikah storitev, ki se izdajajo, ni npm: tam ga nihče ne požene, večina znanih ranljivosti osnovne slike pa je v
  njem.

## Analiza

- **Sedem storitev, ne več.** Vsaka meja med storitvami stane klic po omrežju ali dogodek z zamikom. Krediti zato
  niso razdeljeni med payments, markets in trading: denar je v eni storitvi, da sta nakup in poravnava ena
  transakcija. Ločili smo tisto, kar se spreminja ali skalira drugače (bralni model cen, bot, revizija).
- **Sinhrono ali asinhrono.** Klic HTTP uporabimo samo, kadar klicatelj ne more nadaljevati brez odgovora (ali ima
  uporabnik dovolj kreditov). Vsa obvestila so dogodki, zato storitev, ki je ne potrebujemo takoj, lahko ne teče, ne
  da bi zaustavila druge ([13. Izolacija](13-izolacija-in-toleranca-napak.md)).
- **En jezik in ena predloga.** Vse storitve izhajajo iz iste predloge (tenants), zato imajo enako konfiguracijo,
  napake, sonde, zaustavitev in cevovod. Cena: težji prehod na drug jezik za posamezno storitev; korist: vsak član
  ekipe bere vsako storitev.

## Dokazi

- Testi enot, pogodb in integracije v vsaki storitvi (`npm test`, `npm run test:integration`), zahtevana pokritost
  80 %; poročila so artefakti cevovoda.
- `docker compose up` v repozitoriju storitve zažene storitev z njenimi odvisnostmi.
- [Prva namestitev v AKS](https://github.com/RSO-ekipa10/deployments/actions/runs/51820647735): šest mikrostoritev je
  prestalo svoj preizkus. Vsaka je porabila 30 do 40 MiB pomnilnika ([8](08-namestitev-v-oblak.md#dokazi)).
  Sedma, market-data, ga je prestala 26. 12. 2026.

## Omejitve in naslednji koraki

- Gruča ne teče ves čas ([8. Namestitev v oblak](08-namestitev-v-oblak.md)).
