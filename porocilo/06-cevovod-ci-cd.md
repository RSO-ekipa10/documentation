# 6. Cevovod CI/CD

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 6 | ✓ narejeno; prva samodejna posodobitev v AKS 25. 12. 2026 |

## Zahteva

Uvedite CI/CD (continuous integration in continuous deployment).

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Orodje CI/CD za gradnjo in testiranje | ✓ | GitHub Actions, skupni workflow [`service-ci-cd.yml`](https://github.com/RSO-ekipa10/.github/blob/main/.github/workflows/service-ci-cd.yml) |
| Samodejno testiranje in namestitev na Kubernetes ob spremembi `main` | ✓ | test ob vsaki spremembi, izdaja različice pri vseh štirinajstih repozitorijih; Argo CD jo namesti v AKS takoj ali ob naslednjem vklopu gruče |

## Kaj smo naredili

Sprememba, združena v `main`, gre do gruče brez ročnega koraka. Cevovod storitve jo preizkusi, enkrat zgradi sliko in
novo različico zapiše v repozitorij [deployments](https://github.com/RSO-ekipa10/deployments). Tam jo prebere Argo CD,
ki teče v gruči, in jo namesti. Cevovod se gruče ne dotakne, zato združitev uspe tudi, ko je gruča ugasnjena:
različica počaka v Gitu in pride v gručo ob naslednjem vklopu ([8. Namestitev v oblak](08-namestitev-v-oblak.md)).

```mermaid
flowchart LR
  merge["združitev v main"] --> test["test"] --> build["build<br/>slika na Docker Hub"] --> release["release"]
  release -->|"commit, povzetek slike, vrednosti"| versions["deployments<br/>datoteka z različico"]
  versions -->|"vsako minuto"| argo["Argo CD v gruči"]
  argo -->|"izriše in uveljavi chart"| pods["novi podi"]
  pods --> smoke{"preizkus"}
  smoke -->|"uspe"| runs["različica teče"]
  smoke -->|"spodleti"| rollout["rollout"]
  rollout -->|"zapiše zadnjo dobro različico"| versions
```

Tako dela vseh štirinajst repozitorijev storitev in delov platforme. 25. 12. 2026 je pot prvič tekla do konca v AKS: od
združitve pull requesta do preizkušene nove različice v gruči so minile 3 minute in 22 sekund.

Vse storitve uporabljajo isti cevovod: workflow za večkratno uporabo v repozitoriju `.github`. Vsaka storitev ima le
kratek `ci-cd.yml`, ki ga pokliče in mu poda nastavitve.

| Repozitorij | Dogodek | Opravila | Kaj se zgodi |
|---|---|---|---|
| storitev | pull request | `test` | lint workflowov, preverjanje, da pogodbe in migracije delujejo s prejšnjo različico, `npm ci`, lint, preverjanje tipov, testi s pokritostjo, integracijski testi (tenants, payments, audit, identity), `helm lint` in preverjanje sheme charta z vrednostmi dev in prod, preverjanje, da vrednosti prod nimajo lokalnih naslovov, gradnja slike brez objave |
| storitev | push v `main` | `test` → `build` → `release` | slika se zgradi enkrat in objavi na Docker Hub kot `sha-<commit>`; različica se zapiše v `deployments` |
| storitev | ročni zagon | `release` | znova izda sliko starejšega commita iz `main`, brez gradnje |
| deployments | pull request in push v `main` | `check` | izriše vse aplikacije tako kot Argo CD in jih preveri proti shemam Kubernetes |
| deployments | nova različica ali sprememba nastavitev | `rollout` | počaka na preizkus v gruči; neuspelo različico zamenja s prejšnjo |

## Kako deluje

- **Ena slika, ena različica.** Slika se zgradi samo enkrat, iz commita v `main`. Različica storitve je ena datoteka v
  `deployments`: commit, iz katerega pride chart, povzetek (digest) slike in vrednosti, odvisne od javnega gostitelja. V
  gruči zato teče točno to, kar je bilo testirano. Izsek iz
  [`apps/versions/tenants.yaml`](https://github.com/RSO-ekipa10/deployments/blob/main/apps/versions/tenants.yaml):

  ```yaml
  revision: 606c898079f8e621837c068776d9d41f5c3113e2
  parameters:
    - name: image.digest
      value: sha256:0cd0fd5e03bb8da670c89168236d7c27f4b4c2e75b03f3093699d992475060d3
      forceString: true
  ```

- **Kdo sme pisati v `deployments`.** Cevovod piše z GitHub App, ki ima eno samo pravico (vsebina) v enem samem
  repozitoriju; njen žeton velja eno uro. Samo ta aplikacija sme pisati v `main` brez pull requesta, ljudje pa s pull
  requestom in zelenim `check`. Vsaka storitev piše svojo datoteko. Če GitHub pisanje zavrne, ker se je vmes kaj
  spremenilo, cevovod datoteko prebere znova in poskusi še enkrat, največ šestkrat.
- **Namestitev.** Argo CD vsako minuto pogleda v Git, izriše chart, ga uveljavi in počaka, da so novi podi pripravljeni.
  Stari podi strežejo, dokler novi niso pripravljeni. Nato požene preizkus iz charta (`smoke-test`), ki storitev pokliče
  prek njenega Service. Ročno spremembo v gruči razveljavi, zato velja samo to, kar piše v Gitu.
- **Posodobitev po korakih (canary).** web, tenants, audit in payments dobijo novo različico v dveh korakih. Najprej se zažene en
  sam pod nove različice v svojem Deploymentu `<storitev>-canary`. Service mu pošilja delež pravih zahtev: polovico ob
  enem starem podu, tretjino ob dveh. Drugi vsebnik v tem podu ves čas ponavlja preizkus, pri API-jih pa šteje tudi
  odgovore `5xx`. Kubernetes pošilja zahteve samo podu, ki je v celoti pripravljen: različica, ki preizkusa ne prestane,
  zato uporabnika sploh ne dobi, tista, ki se pokvari pozneje, pa jih izgubi v nekaj sekundah. Po minuti brez napake
  dobi novo različico še Deployment storitve in poskusni pod izgine. Za to zadoščajo Kubernetes, Argo CD in chart
  ([opis](https://github.com/RSO-ekipa10/deployments#an-update-begins-with-a-canary)). Po starem se posodabljajo druge
  storitve: markets in trading zamenjata pod za podom, medtem ko drugi streže, market-maker pa namenoma teče kot en pod.
- **Neuspela različica.** En poskus traja največ sedem minut. Če se različica do takrat ne postavi ali preizkus
  spodleti, `rollout` izpiše razlog, zapiše zadnjo različico, ki je delovala, in se konča rdeče. Novejše izdaje ne
  povozi, različice, ki je nekoč že delovala, pa ne umakne, ker je vzrok takrat drugje. Nedosegljiva gruča ne šteje
  kot napaka različice. Če GitHub zapis prejšnje različice zavrne, ga skript poskusi znova.
- **Kdo za neuspeh izve.** GitHub o neuspelem zagonu piše samo tistemu, ki ga je sprožil, izdajo pa sproži aplikacija GitHub in
  nočno ustavitev ura. Ob neuspeli izdaji, vklopu ali ustavitvi zato workflow v `deployments` odpre nalogo (issue), dodeljeno
  obema. Naslednji enak neuspeh je komentar na njej.
- **Pogled od zunaj.** Preizkusi iz chartov tečejo v gruči. Na koncu izdaje in vklopa zato skript vpraša še javni naslov: stran
  se mora odpreti, klic brez žetona mora dobiti `401`, notranja pot pa `403`. Če ne odgovori tako in je s to izdajo prišla nova
  različica prehoda, spletne aplikacije ali Keycloaka, `rollout` vrne prejšnjo, čeprav je preizkus v gruči prestala.
- **Baza in posrednik ob vrnitvi.** StatefulSet čaka, da njegov pod postane pripravljen, tudi če ga pokvarjena različica nikoli
  ne bo pripravila. Po vrnitvi prejšnje različice, tudi ročni, zato skript tak pod izbriše, da ga Kubernetes naredi na novo.
- **Ko je gruča ugasnjena,** `rollout` to ugotovi in se konča zeleno. Če niti GitHub niti Azure ne povesta, ali teče, se konča
  rdeče, ker o različici ne ve ničesar. Ob vklopu pridejo v gručo najnovejše različice
  in vsi preizkusi tečejo še enkrat; različice, ki takrat spodletijo, workflow `cluster` zamenja s prejšnjimi.
- **Integracijski testi.** Storitev jih vklopi z vhodom `integration-tests: true`. Tečejo v istem opravilu `test` za
  testi enot, na GitHubovem izvajalcu, in si sami zaženejo, kar potrebujejo: PostgreSQL 18, NATS ali Keycloak v
  vsebniku. Padec ustavi pull request enako kot padec testa enote.
  markets, trading, market-data in market-maker jih poženejo v svojem workflowu `integration.yml`
  ([primer](https://github.com/RSO-ekipa10/markets/blob/main/.github/workflows/integration.yml)), ob vsakem pull requestu in
  pushu v `main`. Pravilo veje zahteva tudi to preverjanje, zato padec tudi tu ustavi združitev.
- **Združljivost gRPC pogodbe.** trading ima še workflow `proto`: v pull requestu `buf build` preveri `.proto`,
  `buf breaking` pa ga primerja z vejo `main` in ustavi spremembo, ki bi pokvarila obstoječega odjemalca.
- **Prijava v Azure brez gesla.** V Azure se prijavi samo repozitorij `deployments`, z OIDC: GitHub izda kratkotrajen
  žeton za okolje `production`, ki dovoli le vejo `main`, Azure pa ga zamenja za dostop do gruče. V GitHubu ni
  shranjenega gesla za oblak. Repozitoriji storitev prijave nimajo ([22. Terraform](22-terraform.md)).
- **Združljivost s prejšnjo različico.** Med posodobitvijo dve različici strežeta iste odjemalce iz iste baze. Opravilo
  `test` zato pull request primerja z vejo `main`: `oasdiff` zavrne spremembo pogodbe OpenAPI, ki bi podrla
  odjemalca, preverjanje migracij pa spremembo že izvedene migracije in novo, ki prejšnji različici kaj vzame
  (izbris, preimenovanje, obvezen stolpec). Namerna sprememba potrebuje zapisan razlog, ki je del pregleda.
- **Skrivnosti** ne gredo skozi cevovod storitve. Workflow `cluster` v `deployments` iz organizacijskih skrivnosti
  naredi objekte Secret ([14](14-upravljanje-s-konfiguracijo.md)). Izdana različica je javna, zato skupni workflow
  vrednosti iz skrivnosti pri izdaji zavrne.
- **Preizkus mora obstajati.** Argo CD ne požene preizkusov `helm test`, zato ima isti pod še anotacijo za Argo CD.
  Opravilo `test` zavrne chart brez preizkusa ali s preizkusom, ki ga Argo CD ne bi pognal.
- **Deli drugih proizvajalcev.** Prehod potrebuje CRD-je Gateway API v1.6.3, cert-manager v1.21.3 in Traefik (chart
  42.3.1). Namesti jih Argo CD iz uradnih virov, na pripetih različicah. Pull request prehoda iste različice prenese,
  preveri njihov sha256 in jih preveri proti shemam, zato napačna različica pade pred združitvijo.
- **Repozitoriji brez slike** (database, broker, observability, gateway) uporabljajo isti workflow z
  `build-image: false` in dodajo svoje preverbe (na primer gateway preizkusi delujoč prehod v Dockerju). Različico izdajo
  šele, ko uspejo tudi te.
- **Infrastruktura** ima svoj workflow: `terraform fmt`, `validate`, `test`, TFLint in Checkov
  ([22. Terraform](22-terraform.md)).

## Analiza

- **Argo CD v gruči namesto namestitve iz cevovoda.** Po prvotni zasnovi bi cevovod sam pognal `helm upgrade` na
  gruči. Ker je gruča večino časa ugasnjena, bi vsaka združitev takrat spodletela, ob vklopu pa bi morali znova
  pognati do štirinajst cevovodov. Vsak od štirinajstih repozitorijev bi potreboval tudi prijavo, ki je v gruči v
  resnici skrbniška. Zdaj se prijavi en repozitorij, v Gitu pa piše, kaj teče, od kdaj in zakaj. Cena: v gruči ni
  izdaj Helm ([7](07-helm-charts.md)), Argo CD v AKS porabi okoli 370 MiB pomnilnika, vzdržujemo en repozitorij in eno
  aplikacijo GitHub več. Flux bi izdaje Helm ohranil in porabil manj, nima pa strani, na kateri se
  vidi stanje vseh storitev.
- **Vrnitev je nov commit.** Argo CD sam ne vrne neuspele različice; če bi jo vrnili le v gruči, bi Git trdil nekaj
  drugega, kot teče. Zato `rollout` prejšnjo različico zapiše v Git. Cena: do vrnitve lahko mine sedem minut,
  popravljena različica pa mora počakati na konec neuspelega poskusa. Migracij baze vrnitev ne razveljavi, zato morajo
  delovati tudi s prejšnjo različico storitve.
- **Canary namesto dveh celih okolij (blue/green).** Preizkusili smo tudi blue/green z orodjem Argo Rollouts. Potrebuje
  dodaten krmilnik v gruči in med zamenjavo dvojno število podov, preklop pa vse uporabnike naenkrat prestavi na novo
  različico. Pri canaryju jo v prvi minuti dobi le del zahtev, za to pa zadošča en pod več. Cena: posodobitev je minuto
  daljša, v tej minuti pa stara in nova različica obe bereta dogodke, zato morata delovati ena ob drugi.
- **Zaupanje.** S ključem aplikacije GitHub lahko cevovod vsake storitve spremeni katerokoli datoteko v `deployments`.
  Kdor sme v repozitorij storitve potisniti vejo, zato posredno odloča o gruči. V ekipi dveh je to sprejemljivo.
- **Skupni workflow namesto kopije v vsakem repozitoriju.** Sprememba cevovoda se naredi enkrat in velja za vse
  storitve. Workflow ima oznake različic. Vseh štirinajst repozitorijev kliče natanko določen commit ene od
  zadnjih različic (`v1.9.x`), zato sprememba skupnega cevovoda pride vanje šele s pull requestom,
  ki to različico zamenja. Cena: zamenjamo jo ročno v vsakem repozitoriju, storitev, ki potrebuje nekaj posebnega, pa
  mora to dodati kot vhod workflowa ali kot svoje dodatno opravilo.
- **Izdaja ob vsakem pushu v `main` (continuous deployment)** namesto ročne: sprememb je veliko in so majhne; vsaka
  gre skozi teste in preizkus po namestitvi, neuspeh pa se samodejno povrne.
- **Docker Hub** je bil določen v prijavi projekta; javne slike lahko gruča potegne brez poverilnic. Cena: omejitev
  števila potegov z deljenih naslovov.
- **Pokritost 80 % kot pogoj.** Prag je v nastavitvah testov vsake storitve, zato ga cevovod uveljavi brez posebne
  logike.
- **Najprej dodaj, šele nato odstrani.** Sprememba sheme ali API-ja gre v dveh pull requestih: novo ob staro, staro pa
  stran, ko ga nihče več ne uporablja. Prej je bilo to le pravilo v README. Preverjanje smo pognali na 105 že
  združenih pull requestih: zavrnilo bi dva, oba upravičeno. Ne vidi dogodkov (AsyncAPI) in tega, kaj migracija naredi
  s podatki.
- **Integracijski testi kot korak, ne kot svoje opravilo.** Zahtevani pregled pull requesta (`pipeline / test`) ostane
  isti, zato pravil repozitorijev ni bilo treba spreminjati, storitve pa jih vklapljajo postopoma. Napake v SQL,
  migracijah in dogovoru s posrednikom ali Keycloakom najdejo le ti testi. Cena je čas: pri identity približno minuta
  in pol na zagon, ker se Keycloak zaganja dlje kot baza.

## Dokazi

- **Kako hitro in kako zanesljivo dostavljamo.** Izmerjeno iz zgodovine repozitorija `deployments` in zagonov workflowa
  `rollout`, od prve namestitve 25. 12. 2026 ob 18.23 do 26. 12. 2026 ob 15.20, osem repozitorijev:

  | Mera | Vrednost |
  |---|---|
  | izdane različice | 33 |
  | od združitve do preizkušene različice v gruči | mediana 3,2 min, 90 % v 3,8 min, največ 4,4 min |
  | različice, ki so padle na preizkusu v gruči | 0 |
  | različice, ki so preizkus prestale, a jih je bilo treba popraviti | 1 od 33 (3 %): audit ni bral dogodkov ([13](13-izolacija-in-toleranca-napak.md#dokazi)) |
  | od odkritja te napake do popravka v gruči | 14 min; napaka je trajala 84 min |

  Obdobje je kratko in obsega predvsem prve popravke po namestitvi, zato so številke izhodišče in ne trend. Največ povesta
  zadnji dve: preizkus po namestitvi je bil preozek, zato različica storitve audit zdaj ni pripravljena, dokler ji posrednik
  zavrača bralce ([audit #19](https://github.com/RSO-ekipa10/audit/pull/19)).
- **Od združitve do gruče:** prva samodejna posodobitev v AKS, storitev tenants, 25. 12. 2026:

  | Ura | Korak |
  |---|---|
  | 19.04.10 | [pull request #21](https://github.com/RSO-ekipa10/tenants/pull/21) združen v `main` |
  | 19.06.41 | cevovod je spremembo preizkusil, zgradil sliko in zapisal commit `Release tenants 606c898` |
  | 19.07.32 | [`rollout`](https://github.com/RSO-ekipa10/deployments/actions/runs/51826607408) zelen: nova različica teče in je prestala preizkus |

- **Neuspela različica se vrne sama**, AKS, 26. 12. 2026. V audit smo namenoma združili produkcijsko nastavitev z ravnjo
  dnevnika, ki ne obstaja ([audit #21](https://github.com/RSO-ekipa10/audit/pull/21)). Testi so jo spustili skozi, ker
  vrednosti za produkcijo ni nihče primerjal s tem, kar storitev sprejme.

  | Ura | Dogodek |
  |---|---|
  | 18.06.08 | pull request združen v `main` |
  | 18.08.22 | cevovod zapiše `Release audit 529b913` |
  | 18.08.51 | poskusni pod se zažene in takoj konča: `LOG_LEVEL must be one of ...`; Deployment `audit` ostane nedotaknjen |
  | 18.11.30 | drugi in zadnji poskus, enak izid |
  | 18.13.51 | [`rollout`](https://github.com/RSO-ekipa10/deployments/actions/runs/51980215098) izpiše razlog in zapiše [`Take back audit 529b913, ed1bf18 runs again`](https://github.com/RSO-ekipa10/deployments/commit/325390b712cd431618f954403cbeea60248f4992) |
  | 18.16.36 | popravek združen ([audit #22](https://github.com/RSO-ekipa10/audit/pull/22)) |

  Skrbnica organizacije je od 18.09.56 do 18.14.55 revizijsko sled odprla 262-krat; vsi odgovori so bili `200`. Popravek ima
  tudi nov test: vrednosti charta za razvoj in produkcijo preveri ista koda kot ob zagonu storitve, zato bi se taka
  različica zdaj ustavila že v pull requestu.
- **Dobra različica po korakih**, AKS, 26. 12. 2026. tenants in audit sta se posodobila hkrati. Ob 18.16.19 sta bila poskusna
  poda pripravljena in sta začela dobivati zahteve, po minuti sta novo različico dobila tudi Deploymenta, ob 18.17.38 poskusnih podov ni
  bilo več. Program od zunaj je medtem obe storitvi in spletno stran klical štirikrat na sekundo, v petih minutah 3591-krat: na vse je
  odgovorila storitev, nobena se ni izgubila.
- **Izdane so** tenants, payments, audit, payment-provider, markets, trading, market-maker, identity, gateway, web, database
  in broker, od 26. 12. 2026 tudi market-data in observability. Commiti `Release <storitev> <commit>` so v
  [zgodovini različic](https://github.com/RSO-ekipa10/deployments/commits/main/apps/versions). Prve so bile zapisane, ko je
  bila gruča ustavljena: `rollout` je to ugotovil in se končal zeleno. V gruči se je prvih dvanajst postavilo skupaj, ob
  [prvi namestitvi](https://github.com/RSO-ekipa10/deployments/actions/runs/51820647735) ([8](08-namestitev-v-oblak.md#dokazi)),
  market-data in observability pa dan pozneje; oba sta prestala svoj preizkus v gruči.
- **Preizkus v lokalnem Kubernetesu (k3s) s pravim Argo CD** in z našimi charti in slikami. Teklo je osem delov,
  ki so bili takrat izdani, v več krogih in nikoli vsi hkrati.

  | Preizkus | Izid |
  |---|---|
  | prva namestitev v prazno gručo | vsi deli so se postavili brez ročnega posega |
  | nova različica | pripravljena po približno 25 s |
  | različica s sliko, ki ne obstaja | stari pod je stregel naprej; po petih minutah je različica obveljala za neuspelo, prejšnja je bila nazaj v 25 s |
  | sprememba, ki jo Kubernetes zavrne | različica obvelja za neuspelo |
  | ročna sprememba števila podov | razveljavljena v nekaj sekundah |
  | zagon vseh podov hkrati, kot po vklopu gruče | vse zdravo po 57 s |
  | ključ izvajanja, spremenjen v `deployments` | storitev payments ga je prevzela med delovanjem, pod se ni znova zagnal |

- **Vklop po dnevu izdaj**, 29. 12. 2026, v lokalnem Kubernetesu s slikami z Docker Huba. Gručo smo postavili z različicami, ki
  so 28. 12. 2026 tekle v AKS, jo ustavili, medtem zapisali deset novih različic in jo vklopili z istimi skripti kot workflow
  `cluster`. Vseh 16 aplikacij je bilo zdravih po 2 min 26 s, noben nov pod se ni znova zagnal. Prvi postavitvi pred tem je
  med prenosom slik potekel čas za sinhronizacijo, zato opravilo, ki v bazi naredi prijave storitev, ni steklo. `await.sh` je
  to opazil in zahteval novo sinhronizacijo; po 4 min 23 s je bilo vse zdravo brez ročnega posega.
- Pull requesti v `deployments`: [namestitev Argo CD](https://github.com/RSO-ekipa10/deployments/pull/1),
  [vračanje neuspele različice](https://github.com/RSO-ekipa10/deployments/pull/2),
  [vklop in izklop gruče](https://github.com/RSO-ekipa10/deployments/pull/3).
- Slike na Docker Hub z oznako `sha-<commit>`.
- identity: korak `Integration tests` v [pull requestu #11](https://github.com/RSO-ekipa10/identity/pull/11) zažene
  pravi Keycloak in v njem preveri registracijo s potrditvijo naslova, prijavo in izbiro organizacije.
- gateway: `pipeline / test` v vsakem pull requestu prenese CRD-je Gateway API, cert-manager in Traefik, preveri
  njihove sha256 in jih preveri proti shemam.

## Omejitve in naslednji koraki

- Kadar cevovod v `main` pade, izdaje ni in v gruči ostane prejšnja različica, dokler ga nekdo ne popravi ali znova požene.
- markets, trading, market-data in market-maker imajo integracijske teste v svojem workflowu. Pull request nanje čaka, izdaja po
  združitvi pa ne: dve spremembi, ki sta vsaka zase zeleni, bi skupaj lahko prišli v gručo, preden test pade.
- Mere dostave preberemo iz zgodovine ročno, nadzorne plošče zanje ni.
- Argo CD kontrolnih vsot chartov cert-manager in Traefik ne preverja; pripeta je samo različica. sha256 preveri le pull
  request prehoda.
- Različici Traefika in cert-managerja sta zapisani v dveh repozitorijih (gateway za preverjanje, `deployments` za
  gručo) in ju zamenjamo ročno na obeh mestih.
