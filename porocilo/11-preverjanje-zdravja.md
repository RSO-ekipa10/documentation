# 11. Preverjanje zdravja

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 5 | ✓ narejeno |

## Zahteva

Implementirajte preverjanja zdravja za mikrostoritve.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Končne točke, ki vrnejo stanje storitve | ✓ | `/health/startup`, `/health/ready`, `/health/live` v vsaki storitvi |
| Kubernetes spremlja te končne točke | ✓ | `startupProbe`, `readinessProbe` in `livenessProbe` v chartu vsake storitve; v AKS od 25. 12. 2026 |

## Kaj smo naredili

Vsaka storitev ima tri ločene sonde, vsaka odgovarja na drugo vprašanje. Charti jih povežejo s sondami Kubernetes,
preizkus iz charta pa po vsaki namestitvi pokliče sondo pripravljenosti prek Service. Od nje je odvisno, ali nova
različica ostane ali se vrne prejšnja ([6](06-cevovod-ci-cd.md)).

| Sonda | Vprašanje | Kaj preveri | Posledica neuspeha |
|---|---|---|---|
| `/health/startup` | Ali se je zagon končal? | migracije so izvedene, strežnik posluša | Kubernetes počaka, druge sonde še ne tečejo |
| `/health/ready` | Ali lahko sprejmem promet? | lastno bazo (`SELECT 1`) in to, ali posrednik sprejme bralce dogodkov; med zaustavitvijo `503 shutting_down` | pod gre iz Service, ne dobi zahtev |
| `/health/live` | Ali je proces živ? | samo proces, brez odvisnosti | Kubernetes pod znova zažene |

Deli platforme imajo svoje sonde: Keycloak na vratih za upravljanje 9000 (`/health/started`, `/health/ready`,
`/health/live`, tam so tudi metrike), ki jih Service ne izpostavi, spletni vmesnik `/healthz`, PostgreSQL in NATS
sonde svojih uradnih slik.

## Kako deluje

- **Zagon.** Vrstni red ni povsod enak. markets in trading najprej odpreta vrata in med migracijami sondi zagona vračata
  503. tenants, payments, audit in market-data najprej izvedejo migracije in šele nato odprejo vrata, zato sonda do takrat ne
  dobi odgovora. Za Kubernetes je oboje isto: zagon še traja. Sonda zagona ima dovolj časa, da počasna migracija ne sproži ponovnega zagona: večina storitev 60 s,
  markets 150 s, trading 11 minut in market-data 9, ker najprej do dvajsetkrat poskusita doseči bazo, Keycloak 5 minut.
- **Val prijav.** Keycloak pripravljenost preverja v isti vrsti kot prijave, ker pri tem vpraša bazo. Sonda zato čaka do deset sekund: z eno
  sekundo bi val prijav edini pod umaknil iz prometa, čeprav je bil samo počasen.
- **Zagon brez baze.** Storitev nanjo čaka omejen čas: tenants, payments in audit poskusijo desetkrat, markets, trading in
  market-data dvajsetkrat, v razmiku 3 s. Nato
  se proces konča in Kubernetes ga zažene znova.
- **Zaustavitev.** Ob SIGTERM storitev takoj odgovori `503 shutting_down` na sondo pripravljenosti, počaka nekaj
  sekund, da Kubernetes pod umakne iz Service, nato dokonča tekoče zahteve in zapre povezave. Tako med posodobitvijo
  nobena zahteva ne pride na pod, ki se zapira.
- **Zaustavitev med zagonom.** Dokler se zagon ne konča, SIGTERM proces konča takoj. V zabojniku je Node.js proces 1, ki
  mu jedro signala brez poslušalca ne preda, zato je pod, ustavljen sredi zagona, prej čakal na SIGKILL. Tako delajo
  markets, trading, market-data in market-maker.
- **Bralci dogodkov.** Če posrednik bralca nove različice zavrne, sonda vrača `503 not_ready`, dokler ne začne brati:
  različica, ki bi samo odgovarjala na zahteve, zato ne zamenja prejšnje. markets, trading, market-data in market-maker so
  pripravljeni šele, ko se konča prvi poskus vsakega bralca. payments in audit na prvi poskus ne čakata, ob zavrnitvi pa
  nista več pripravljena. Nedosegljiv posrednik ali tok, ki ga še ni, pripravljenosti ne ustavi. Zavrnitev bralca, ki je že
  bral, gre samo v dnevnik.
- **Časovne omejitve.** Sonda pripravljenosti v tenants, payments, audit, markets, trading, market-data in market-maker čaka 4 s, v
  Keycloaku 10 s, sonde PostgreSQL 5 s, druge sonde storitev privzeto sekundo. Preverjanje baze lastne omejitve nima, veljata zanj omejitvi bazena povezav: 3 s za povezavo
  in 5 s za poizvedbo. Kubernetes zato počasno bazo šteje za neuspelo sondo, še preden storitev sama odneha.

## Analiza

- **Živost ne preveri baze.** Če baza ne odgovarja, ponovni zagon storitve ne pomaga, ustvari pa nevihto ponovnih
  zagonov vseh storitev hkrati. Ko baze ni, storitev le ni pripravljena (ready), proces pa ostane živ.
- **Pripravljenost preveri samo lastne odvisnosti.** Če bi payments ob nedosegljivem trading poročal, da ni pripravljen,
  bi izpad ene storitve iz prometa umaknil še druge. Storitev, ki je ne potrebuje za vsako zahtevo (posrednik, druge
  storitve), ne vpliva na pripravljenost. Izjema je zavrnjen bralec dogodkov: to ni izpad posrednika, ampak napaka nove
  različice, ki sama ne mine. Prav taka napaka je v AKS ostala skrita dobro uro
  ([13](13-izolacija-in-toleranca-napak.md#dokazi)).
- **Ločena sonda zagona** namesto dolge začetne zakasnitve pri živosti: zagon lahko traja dlje (migracije), po zagonu
  pa živost ostane hitra.
- **Omejeno čakanje na bazo** namesto neskončnega. Storitev, ki baze ne najde, je kmalu vidna v številu ponovnih zagonov,
  namesto da bi tiho čakala. Cena: ob zagonu cele gruče, ko baza zamuja, je nekaj ponovnih zagonov običajnih in ne pomeni
  napake.

## Dokazi

- Testi končnih točk v vsaki storitvi (tudi odgovor 503 med zaustavitvijo, preizkušen z lažno uro).
- Bralci dogodkov: `tests/adapters/jetstream-consumer.test.ts` v trading, market-data in market-maker ter
  `tests/adapters/tenant-created-consumer.test.ts` v markets, z lažnim posrednikom, ki bralca zavrne, molči ali ga ni.
  Zaustavitev med zagonom preveri `tests/shutdown.test.ts`.
- `helm template` pokaže sonde v Deploymentu.
- V lokalnem Kubernetesu je Argo CD na sonde čakal pri vsaki namestitvi: pod s sliko, ki ne obstaja, nikoli ni postal
  pripravljen in prometa ni dobil, stari pod je stregel naprej.
- **Prva namestitev v AKS** ([zagon](https://github.com/RSO-ekipa10/deployments/actions/runs/51820647735), 25. 12. 2026).
  PostgreSQL je čakal na svoj disk in na drugo vozlišče dlje, kot nanj čakajo storitve. payments se je zato znova zagnal
  trikrat, trading in Keycloak po enkrat. Ko je baza odgovorila, so vsi postali pripravljeni brez ročnega posega.
- **Posodobitev v AKS.** Nova različica storitve tenants je šla skozi sonde in preizkus, zagon workflowa `rollout` je trajal
  48 s ([6](06-cevovod-ci-cd.md#dokazi)).

## Omejitve in naslednji koraki

- Čakanja na bralce dogodkov v markets, trading, market-data in market-maker v AKS še nismo preizkusili z zavrnjenim
  bralcem.
- Izpad baze med delovanjem v AKS je trajal do 14 s ([13](13-izolacija-in-toleranca-napak.md#dokazi)); daljšega še nismo
  preizkusili.
