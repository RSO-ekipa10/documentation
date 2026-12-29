# 1. Repozitorij

| Obvezna | Točke | Stanje |
|---|---|---|
| da | 2 | ✓ narejeno |

## Zahteva

Ustvarite repozitorij za projekt z uporabo Git.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Git repozitorij na GitHubu | ✓ | organizacija [RSO-ekipa10](https://github.com/RSO-ekipa10), en javni repozitorij za vsako storitev in vsak del platforme |
| README z opisom in navodili za namestitev | ✓ | README v vsakem repozitoriju; profil organizacije opiše projekt |
| Strategija razvejitve | ✓ | kratkožive veje `feat/...`, `fix/...`, `ci/...`, v `main` združene s pull requestom |

## Kaj smo naredili

Projekt živi v organizaciji GitHub z enim repozitorijem za vsako mikrostoritev, za spletni vmesnik in za vsak del
platforme ([seznam](00-uvod.md#mikrostoritve)). Vsak repozitorij ima README z opisom, konfiguracijo, lokalnim
zagonom, testi in namestitvijo. Spremembe pridejo v `main` prek pull requestov.

## Kako deluje

- **Repozitorij na storitev.** Vsaka storitev ima svojo zgodovino, svoj cevovod, svojo sliko Docker in svoj Helm
  chart. Sprememba ene storitve zgradi in namesti samo njo. Kaj od tega teče v gruči, je zapisano na enem mestu, v
  repozitoriju [`deployments`](https://github.com/RSO-ekipa10/deployments).
- **Veje.** `main` je vedno pripravljen za namestitev. Delo poteka v kratkoživih vejah, imenovanih po vsebini
  (`feat/self-service-organizations`, `fix/hardening`), ki se v `main` vrnejo s pull requestom in združitvenim
  commitom. Pull request pred združitvijo požene preverjanje `pipeline / test`, v osmih repozitorijih pa še njihova lastna:
  integracijske teste (markets, trading, market-data, market-maker), pogodbo gRPC (trading), pravila charta (broker, database,
  gateway, observability) in poti prehoda v pravem Traefiku (gateway) ([6. Cevovod CI/CD](06-cevovod-ci-cd.md)).
- **Pravila veje `main`.** V štirinajstih repozitorijih storitev in platforme ter v `deployments` GitHub združitev
  dovoli samo s pull requestom, na katerem so zelena vsa preverjanja tega repozitorija, force push in brisanje veje pa
  zavrne. Pravila so zapisana v Terraformu in veljajo od 23. 12. 2026 ([22. Terraform](22-terraform.md)), od 28. 12.
  2026 pa tudi v `.github`, `audit-export` in `infrastructure`. V `.github` poleg tega nihče ne more premakniti ali
  izbrisati oznake izdaje skupnega cevovoda, na katero se sklicujejo storitve. Izjema je ena: v `deployments` izdane
  različice zapisuje aplikacija GitHub cevovoda neposredno.
- **Skupne datoteke** so v repozitoriju [`.github`](https://github.com/RSO-ekipa10/.github): profil organizacije,
  predloga za pull request, začetni workflow za novo storitev in skupni cevovod, ki ga kličejo vse storitve.
- **Lastništvo.** Datoteka `CODEOWNERS` v repozitorijih storitev in platforme določa, koga GitHub prosi za pregled sprememb
  cevovoda in charta.

## Analiza

- **Repozitorij na storitev ali en sam repozitorij.** En repozitorij za vse bi olajšal spremembe, ki sežejo čez več
  storitev (na primer nova polja v dogodku), in skupno orodjarno. Izbrali smo repozitorij na storitev, ker se
  storitve gradijo, različicirajo in nameščajo neodvisno, ker cevovod gradi samo spremenjeno storitev in ker je meja
  repozitorija tudi meja lastništva. Cena: pogodbe med storitvami so kopirane (kopija tuje pogodbe s kontrolno vsoto v
  mapi `contracts/`), za skupni cevovod pa je potreben ločen repozitorij `.github`.
- **Kratke veje namesto `main` in `dev`.** Veja `dev` bi pomenila dodatno združevanje in okolje, ki ga v gruči
  nimamo: produkcija je edino okolje. Kratke veje s pull requesti dajo pregled in preverjanje pred vsako spremembo
  `main`, brez dolgoživih vej, ki se razhajajo.
- **Združitveni commit namesto stiskanja (squash).** Ohrani posamezne commite in pokaže, s katerim pull requestom je
  sprememba prišla.

## Dokazi

- Združeni pull requesti, na primer v [tenants](https://github.com/RSO-ekipa10/tenants/pulls?q=is%3Apr+is%3Amerged)
  in [trading](https://github.com/RSO-ekipa10/trading/pulls?q=is%3Apr+is%3Amerged).
- README vsakega repozitorija.
- Aktivno pravilo veje `main`, na primer v [tenants](https://github.com/RSO-ekipa10/tenants/rules).

## Omejitve in naslednji koraki

- V repozitoriju documentation pravilo za vejo `main` prepove samo force push in brisanje. Pull requesta in preverjanja ne
  zahteva, ker v njem ni ničesar, kar bi cevovod preveril; pull request odpremo po dogovoru.
