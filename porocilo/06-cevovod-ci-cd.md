# 6. Cevovod CI/CD

| Obvezna | Točke | Stanje |
|---|---|---|
| ne | 6 | ◐ testi in gradnja tečejo, namestitev še ne |

## Zahteva

Uvedite CI/CD (continuous integration in continuous deployment).

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Orodje CI/CD za gradnjo in testiranje | ✓ | GitHub Actions, skupni workflow [`service-ci-cd.yml`](https://github.com/RSO-ekipa10/.github/blob/main/.github/workflows/service-ci-cd.yml) |
| Samodejno testiranje in namestitev na Kubernetes ob spremembi `main` | ◐ | test in gradnja ob vsaki spremembi; namestitveni korak je napisan, a čaka na dostop do gruče |

## Kaj smo naredili

Vse storitve uporabljajo isti cevovod: workflow za večkratno uporabo v repozitoriju `.github`. Vsaka storitev ima le
kratek `ci-cd.yml` z enim opravilom, ki ga pokliče in mu poda nastavitve (pot charta, vrednosti za produkcijo).

| Dogodek | Opravila | Kaj se zgodi |
|---|---|---|
| pull request | `test` | lint workflowov, `npm ci`, lint, preverjanje tipov, testi s pokritostjo, integracijski testi (tenants, payments, audit, identity), `helm lint` in preverjanje sheme charta z vrednostmi dev in prod, preverjanje, da vrednosti prod nimajo lokalnih naslovov, gradnja slike brez objave |
| push v `main` | `test` → `build` → `deploy` | slika se zgradi enkrat in objavi na Docker Hub kot `sha-<commit>`; Helm namesti točno to sliko (po povzetku) v imenski prostor `prod` na AKS; `helm test` požene preizkus; neuspešen preizkus vrne prejšnjo različico |
| ročni zagon | `deploy` | ponovno namesti sliko starejšega commita iz `main` brez gradnje |

## Kako deluje

- **Ena slika, ena različica.** Slika se zgradi samo enkrat, iz commita v `main`, in nosi njegov SHA. Namestitev
  uporabi povzetek (digest) te slike, zato v gruči teče točno to, kar je bilo testirano, in vrnitev na prejšnjo
  različico pomeni le namestitev starejšega SHA.
- **Integracijski testi.** Storitev jih vklopi z vhodom `integration-tests: true` (od različice `v1.7.0`). Tečejo v
  istem opravilu `test` za testi enot, na GitHubovem izvajalcu, in si sami zaženejo, kar potrebujejo: PostgreSQL 18,
  NATS ali Keycloak v vsebniku. Padec ustavi pull request enako kot padec testa enote.
- **Prijava v Azure brez gesla.** Opravilo `deploy` se v Azure prijavi z OIDC: GitHub izda kratkotrajen žeton za ta
  repozitorij in vejo `main`, Azure pa ga zamenja za dostop do gruče. V GitHubu ni shranjenega gesla za oblak.
- **Varovala.** Namestitev teče v okolju `production`, ki dovoli samo vejo `main`. Dve namestitvi iste storitve ne
  tečeta hkrati. Če je prejšnja namestitev obtičala, se korak ustavi, preden kaj spremeni.
- **Skrivnosti.** Organizacijska skrivnost `<STORITEV>_ENV` postane Kubernetes Secret `<storitev>-env`. Zgoščena
  vrednost skrivnosti je v anotaciji poda, zato se podi znova zaženejo točno takrat, ko se nastavitev spremeni.
  Pravila za charte od različice `v1.6.0` zahtevajo, da storitev ta Secret priklopi kot datoteke (ena na ključ, samo
  za branje) in jih prebere pred spremenljivkami okolja, da skrivnost ni v okolju procesa. oauth2-proxy v chartu
  prehoda svoji skrivnosti že bere kot datoteke; charti storitev še uporabljajo `envFrom` in na datoteke preidejo s
  svojimi naslednjimi spremembami.
- **Vrednosti iz organizacije.** Vrednosti, ki ne smejo biti zapisane v javnem repozitoriju, workflow sprejme kot
  vrstice `KLJUČ=vrednost`: `host-values` iz javnega gostitelja `PUBLIC_HOST` ([14](14-upravljanje-s-konfiguracijo.md)),
  `set-values` iz organizacijskih spremenljivk in `secret-values` iz organizacijskih skrivnosti. Vrednost skrivnosti
  je v dnevniku zamaskirana in gre v Helm kot datoteka, prazna pa ustavi namestitev. Pull request, ki skrivnosti ne
  vidi, samo opozori.
- **Predpogoji v gruči.** Repozitorij lahko našteje dele drugih proizvajalcev, ki jih njegov chart potrebuje:
  datoteke manifestov (naslov in sha256) in charte (izdaja, imenski prostor, repozitorij, chart, različica, sha256
  arhiva, datoteka vrednosti). Prehod tako namesti CRD-je Gateway API v1.6.3, nato cert-manager v1.21.3 in Traefik
  (chart 42.3.1), vsakega šele po uspehu prejšnjega, in na koncu svoj chart. CRD-je Traefika uveljavi pred vsako
  izdajo, ker jih Helm namesti le enkrat in jih nikoli ne posodobi. Pull request iste datoteke prenese, preveri njihov
  sha256 in jih preveri proti shemam, zato napačen pin pade pred združitvijo.
- **Zakaj namestitev ni uspela.** Če nadgradnja s Helmom ali preizkus po namestitvi ne uspe, korak pred povrnitvijo
  izpiše pode te izdaje z njihovimi zadnjimi dogodki, dogodke `FailedScheduling` v imenskem prostoru in za vsako
  vozlišče, koliko virov ponuja in koliko jih podi zahtevajo. Najpogostejši vzrok, vozlišče brez prostora, je tako
  viden v dnevniku zagona. Korak samo bere, nikoli skrivnosti, in sam ne more povzročiti neuspeha zagona.
- **Repozitoriji brez slike** (database, broker, observability, gateway) uporabljajo isti workflow z
  `build-image: false` in dodajo svoje preverbe (na primer gateway preizkusi delujoč prehod v Dockerju).
- **Infrastruktura** ima svoj workflow: `terraform fmt`, `validate`, `test`, TFLint in Checkov
  ([22. Terraform](22-terraform.md)).

## Analiza

- **Skupni workflow namesto kopije v vsakem repozitoriju.** Sprememba cevovoda se naredi enkrat in velja za vse
  storitve. Workflow ima oznake različic (zadnja je `v1.7.0`), da ga storitve lahko pripnejo in novo različico uvajajo
  postopoma; zaenkrat ga kličejo z `@main`. Cena: storitev, ki
  potrebuje nekaj posebnega, mora to dodati kot vhod workflowa ali kot svoje dodatno opravilo.
- **Namestitev ob vsakem pushu v `main` (continuous deployment)** namesto ročne izdaje: sprememb je veliko in so
  majhne; vsaka gre skozi teste in preizkus po namestitvi, neuspeh pa se samodejno povrne.
- **Docker Hub** je bil določen v prijavi projekta; javne slike lahko gruča potegne brez poverilnic. Cena: omejitev
  števila potegov z deljenih naslovov.
- **Pokritost 80 % kot pogoj.** Prag je v nastavitvah testov vsake storitve, zato ga cevovod uveljavi brez posebne
  logike.
- **Integracijski testi kot korak, ne kot svoje opravilo.** Zahtevani pregled pull requesta (`pipeline / test`) ostane
  isti, zato pravil repozitorijev ni bilo treba spreminjati, storitve pa jih vklapljajo postopoma. Napake v SQL,
  migracijah in dogovoru s posrednikom ali Keycloakom najdejo le ti testi. Cena je čas: pri identity približno minuta
  in pol na zagon, ker se Keycloak zaganja dlje kot baza.
- **Predpogoji prek cevovoda** namesto ročne namestitve: CRD-ji in cert-manager so skupni vsej gruči, a jih namesti
  samo cevovod prehoda, ki jih potrebuje. Drug repozitorij, ki bi jih navedel še enkrat, bi jih ob vsaki namestitvi
  spreminjal sem in tja. Pin s sha256 ustavi zagon, če se je datoteka izdaje premaknila ali je bil chart objavljen
  znova. Cena: Dependabot teh pinov ne vidi, zato novo različico in njen sha256 zamenjamo ročno; korak "Same Traefik
  version as the deploy" ustavi gradnjo, če preverjena in nameščena različica Traefika nista enaki.

## Dokazi

- Zagoni cevovoda, na primer [tenants/actions](https://github.com/RSO-ekipa10/tenants/actions): `pipeline / test`
  in `pipeline / build` uspešna, `pipeline / deploy` preskočen.
- Slike na Docker Hub z oznako `sha-<commit>`.
- identity: korak `Integration tests` v [pull requestu #11](https://github.com/RSO-ekipa10/identity/pull/11) zažene
  pravi Keycloak in v njem preveri registracijo s potrditvijo naslova, prijavo in izbiro organizacije.
- gateway: `pipeline / test` v vsakem pull requestu prenese CRD-je Gateway API, cert-manager in Traefik, preveri
  njihove sha256 in jih preveri proti shemam; `chart-rules / test` preveri, da je različica Traefika enaka v obeh
  workflowih.

## Omejitve in naslednji koraki

- Opravilo `deploy` čaka na prvi `terraform apply` (identiteta za prijavo v Azure in spremenljivke organizacije) in
  na delujočo gručo ([8. Namestitev v oblak](08-namestitev-v-oblak.md)). Prehod pred tem potrebuje še imenski prostor
  `gateway`, spremenljivko `PUBLIC_HOST` ter skrivnosti `ACME_EMAIL` in `GATEWAY_ENV`.
- Ob prvi namestitvi: izmeriti čas od pusha do delujoče storitve in pogostost namestitev.
- Diagnostični korak je preverjen z orodjem actionlint in na vzorcu izpisa vozlišč; v gruči ga bo prvič pokazala
  prva neuspela namestitev.
