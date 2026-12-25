# 6. Cevovod CI/CD

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 6 | ◐ testi, gradnja in izdaja različic tečejo; namestitev je preizkušena lokalno, v AKS še ni tekla |

## Zahteva

Uvedite CI/CD (continuous integration in continuous deployment).

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Orodje CI/CD za gradnjo in testiranje | ✓ | GitHub Actions, skupni workflow [`service-ci-cd.yml`](https://github.com/RSO-ekipa10/.github/blob/main/.github/workflows/service-ci-cd.yml) |
| Samodejno testiranje in namestitev na Kubernetes ob spremembi `main` | ◐ | test in gradnja ob vsaki spremembi, izdaja različice pri devetih od štirinajstih repozitorijev; Argo CD je različice nameščal v lokalnem Kubernetesu, v AKS še ne |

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

Tako delajo repozitoriji devetih storitev in delov platforme; ostalih pet spremembo za zdaj le preizkusi in zgradi. V
AKS ta pot še ni tekla do konca, ker gruče od njene uvedbe še nismo vklopili.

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
  revision: cefcbb5e3ed5bb2c3e4dae303e182d6158e6cacc
  parameters:
    - name: image.digest
      value: sha256:27999a23d6bc350eced45c205682c1ca07771cb7974c24a89ccfeaeaf1116939
      forceString: true
  ```

- **Kdo sme pisati v `deployments`.** Cevovod piše z GitHub App, ki ima eno samo pravico (vsebina) v enem samem
  repozitoriju; njen žeton velja eno uro. Samo ta aplikacija sme pisati v `main` brez pull requesta, ljudje pa s pull
  requestom in zelenim `check`. Vsaka storitev piše svojo datoteko. Če GitHub pisanje zavrne, ker se je vmes kaj
  spremenilo, cevovod datoteko prebere znova in poskusi še enkrat, največ šestkrat.
- **Namestitev.** Argo CD vsako minuto pogleda v Git, izriše chart, ga uveljavi in počaka, da so novi podi pripravljeni.
  Stari podi strežejo, dokler novi niso pripravljeni. Nato požene preizkus iz charta (`smoke-test`), ki storitev pokliče
  prek njenega Service. Ročno spremembo v gruči razveljavi, zato velja samo to, kar piše v Gitu.
- **Neuspela različica.** En poskus traja največ pet minut. Če se različica do takrat ne postavi ali preizkus
  spodleti, `rollout` izpiše razlog, zapiše zadnjo različico, ki je delovala, in se konča rdeče. Novejše izdaje ne
  povozi, različice, ki je nekoč že delovala, pa ne umakne, ker je vzrok takrat drugje. Nedosegljiva gruča ne šteje
  kot napaka različice.
- **Ko je gruča ugasnjena,** `rollout` to ugotovi in se konča zeleno. Ob vklopu pridejo v gručo najnovejše različice
  in vsi preizkusi tečejo še enkrat; različice, ki takrat spodletijo, workflow `cluster` zamenja s prejšnjimi.
- **Integracijski testi.** Storitev jih vklopi z vhodom `integration-tests: true`. Tečejo v istem opravilu `test` za
  testi enot, na GitHubovem izvajalcu, in si sami zaženejo, kar potrebujejo: PostgreSQL 18, NATS ali Keycloak v
  vsebniku. Padec ustavi pull request enako kot padec testa enote.
  markets jih požene v svojem workflowu
  [`integration.yml`](https://github.com/RSO-ekipa10/markets/blob/main/.github/workflows/integration.yml), ob vsakem
  pull requestu in pushu v `main`.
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
  `build-image: false` in dodajo svoje preverbe (na primer gateway preizkusi delujoč prehod v Dockerju). database,
  gateway in broker različico izdajo šele, ko uspejo tudi te.
- **Infrastruktura** ima svoj workflow: `terraform fmt`, `validate`, `test`, TFLint in Checkov
  ([22. Terraform](22-terraform.md)).

## Analiza

- **Argo CD v gruči namesto namestitve iz cevovoda.** Po prvotni zasnovi bi cevovod sam pognal `helm upgrade` na
  gruči. Ker je gruča večino časa ugasnjena, bi vsaka združitev takrat spodletela, ob vklopu pa bi morali znova
  pognati do štirinajst cevovodov. Vsak od štirinajstih repozitorijev bi potreboval tudi prijavo, ki je v gruči v
  resnici skrbniška. Zdaj se prijavi en repozitorij, v Gitu pa piše, kaj teče, od kdaj in zakaj. Cena: v gruči ni
  izdaj Helm ([7](07-helm-charts.md)), Argo CD porabi okoli 270 MiB pomnilnika (izmerjeno lokalno), vzdržujemo en
  repozitorij in eno aplikacijo GitHub več. Flux bi izdaje Helm ohranil in porabil manj, nima pa strani, na kateri se
  vidi stanje vseh storitev.
- **Vrnitev je nov commit.** Argo CD sam ne vrne neuspele različice; če bi jo vrnili le v gruči, bi Git trdil nekaj
  drugega, kot teče. Zato `rollout` prejšnjo različico zapiše v Git. Cena: do vrnitve lahko mine pet minut,
  popravljena različica pa mora počakati na konec neuspelega poskusa. Migracij baze vrnitev ne razveljavi, zato morajo
  delovati tudi s prejšnjo različico storitve.
- **Zaupanje.** S ključem aplikacije GitHub lahko cevovod vsake storitve spremeni katerokoli datoteko v `deployments`.
  Kdor sme združevati v repozitorij storitve, zato posredno odloča o gruči. V ekipi dveh je to sprejemljivo.
- **Skupni workflow namesto kopije v vsakem repozitoriju.** Sprememba cevovoda se naredi enkrat in velja za vse
  storitve. Workflow ima oznake različic (zadnja je `v1.8.0`), da ga storitve lahko pripnejo in novo različico uvajajo
  postopoma; zaenkrat ga kličejo z `@main`. Cena: storitev, ki potrebuje nekaj posebnega, mora to dodati kot vhod
  workflowa ali kot svoje dodatno opravilo.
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

- **Od združitve do izdane različice:** 23. 12. 2026 je
  [zagon cevovoda tenants](https://github.com/RSO-ekipa10/tenants/actions/runs/51325253827) opravila `test`, `build` in
  `release` končal v dveh minutah in pol. Commiti `Release <storitev> <commit>` so v
  [zgodovini različic](https://github.com/RSO-ekipa10/deployments/commits/main/apps/versions).
- **Izdane so** tenants, payments, audit, payment-provider, identity, gateway, web in database. Njihovi zagoni
  [`check` in `rollout`](https://github.com/RSO-ekipa10/deployments/actions) so zeleni: `rollout` se je z OIDC
  prijavil v Azure, ugotovil, da je gruča ustavljena, in se končal. Po isti poti se izdaja tudi broker, ki v gruči in
  lokalnem Kubernetesu z Argo CD še ni tekel.
- **Preizkus v lokalnem Kubernetesu (k3s) s pravim Argo CD** in z našimi charti in slikami. Tekli so deli, ki so zdaj
  izdani, v več krogih in nikoli vsi hkrati; ostale storitve niso bile vključene.

  | Preizkus | Izid |
  |---|---|
  | prva namestitev v prazno gručo | vsi deli so se postavili brez ročnega posega |
  | nova različica | pripravljena po približno 25 s |
  | različica s sliko, ki ne obstaja | stari pod je stregel naprej; po petih minutah je različica obveljala za neuspelo, prejšnja je bila nazaj v 25 s |
  | sprememba, ki jo Kubernetes zavrne | različica obvelja za neuspelo |
  | ročna sprememba števila podov | razveljavljena v nekaj sekundah |
  | zagon vseh podov hkrati, kot po vklopu gruče | vse zdravo po 57 s |
  | ključ izvajanja, spremenjen v `deployments` | storitev payments ga je prevzela med delovanjem, pod se ni znova zagnal |

- Pull requesti v `deployments`: [namestitev Argo CD](https://github.com/RSO-ekipa10/deployments/pull/1),
  [vračanje neuspele različice](https://github.com/RSO-ekipa10/deployments/pull/2),
  [vklop in izklop gruče](https://github.com/RSO-ekipa10/deployments/pull/3).
- Slike na Docker Hub z oznako `sha-<commit>`.
- identity: korak `Integration tests` v [pull requestu #11](https://github.com/RSO-ekipa10/identity/pull/11) zažene
  pravi Keycloak in v njem preveri registracijo s potrditvijo naslova, prijavo in izbiro organizacije.
- gateway: `pipeline / test` v vsakem pull requestu prenese CRD-je Gateway API, cert-manager in Traefik, preveri
  njihove sha256 in jih preveri proti shemam.

## Omejitve in naslednji koraki

- Namestitev v AKS še ni tekla. Skripti, ki kličeta Azure (vklop, izklop) in GitHub (vrnitev različice), sta preizkušeni
  proti nadomestkom, ne proti pravi gruči.
- markets, trading, market-data, market-maker in observability se še ne izdajajo v `deployments`. Njihov cevovod
  testira in zgradi sliko, kjer jo imajo; charti potrebujejo še anotacijo preizkusa za Argo CD.
- Ob prvi namestitvi v AKS: izmeriti čas od združitve do delujoče storitve in pogostost namestitev.
- Argo CD kontrolnih vsot chartov cert-manager in Traefik ne preverja; pripeta je samo različica. sha256 preveri le pull
  request prehoda.
- Različici Traefika in cert-managerja sta zapisani v dveh repozitorijih (gateway za preverjanje, `deployments` za
  gručo) in ju zamenjamo ročno na obeh mestih.
