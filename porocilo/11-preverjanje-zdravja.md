# 11. Preverjanje zdravja

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 5 | ✓ narejeno |

## Zahteva

Implementirajte preverjanja zdravja za mikrostoritve.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Končne točke, ki vrnejo stanje storitve | ✓ | `/health/startup`, `/health/ready`, `/health/live` v vsaki storitvi |
| Kubernetes spremlja te končne točke | ✓ | `startupProbe`, `readinessProbe` in `livenessProbe` v chartu vsake storitve |

## Kaj smo naredili

Vsaka storitev ima tri ločene sonde, vsaka odgovarja na drugo vprašanje. Charti jih povežejo s sondami Kubernetes,
preizkus iz charta pa po vsaki namestitvi pokliče sondo pripravljenosti prek Service. Od nje je odvisno, ali nova
različica ostane ali se vrne prejšnja ([6](06-cevovod-ci-cd.md)).

| Sonda | Vprašanje | Kaj preveri | Posledica neuspeha |
|---|---|---|---|
| `/health/startup` | Ali se je zagon končal? | migracije so izvedene, strežnik posluša | Kubernetes počaka, druge sonde še ne tečejo |
| `/health/ready` | Ali lahko sprejmem promet? | samo lastno bazo (`SELECT 1`); med zaustavitvijo `503 shutting_down` | pod gre iz Service, ne dobi zahtev |
| `/health/live` | Ali je proces živ? | samo proces, brez odvisnosti | Kubernetes pod znova zažene |

Deli platforme imajo svoje sonde: Keycloak na vratih za upravljanje 9000 (`/health/started`, `/health/ready`,
`/health/live`, tam so tudi metrike), ki jih Service ne izpostavi, spletni vmesnik `/healthz`, PostgreSQL in NATS
sonde svojih uradnih slik.

## Kako deluje

- **Zagon.** Storitev najprej odpre vrata, da sonda zagona dobi odgovor, nato izvede migracije. Dokler migracije
  tečejo, sonda vrača 503; sonda zagona ima dovolj časa, da počasna migracija ne sproži ponovnega zagona.
- **Zaustavitev.** Ob SIGTERM storitev takoj odgovori `503 shutting_down` na sondo pripravljenosti, počaka nekaj
  sekund, da Kubernetes pod umakne iz Service, nato dokonča tekoče zahteve in zapre povezave. Tako med posodobitvijo
  nobena zahteva ne pride na pod, ki se zapira.
- **Časovne omejitve.** Vsaka sonda ima svoj `timeoutSeconds`, preverjanje baze pa svojo kratko časovno omejitev,
  zato počasna baza ne zadrži sonde.

## Analiza

- **Živost ne preveri baze.** Če baza ne odgovarja, ponovni zagon storitve ne pomaga, ustvari pa nevihto ponovnih
  zagonov vseh storitev hkrati. Ko baze ni, storitev le ni pripravljena (ready), proces pa ostane živ.
- **Pripravljenost preveri samo lastne odvisnosti.** Če bi payments ob nedosegljivem trading poročal, da ni
  pripravljen, bi izpad ene storitve iz prometa umaknil še druge. Storitev, ki je ne potrebuje za vsako zahtevo
  (posrednik, druge storitve), ne vpliva na pripravljenost; market-maker stanje posrednika le poroča.
- **Ločena sonda zagona** namesto dolge začetne zakasnitve pri živosti: zagon lahko traja dlje (migracije), po zagonu
  pa živost ostane hitra.

## Dokazi

- Testi končnih točk v vsaki storitvi (tudi odgovor 503 med zaustavitvijo, preizkušen z lažno uro).
- `helm template` pokaže sonde v Deploymentu.
- V lokalnem Kubernetesu je Argo CD na sonde čakal pri vsaki namestitvi: pod s sliko, ki ne obstaja, nikoli ni postal
  pripravljen in prometa ni dobil, stari pod je stregel naprej.

## Omejitve in naslednji koraki

- Obnašanje sond ob posodobitvi in izpadu baze preverimo v gruči AKS po prvi namestitvi.
