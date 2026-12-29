# 22. Terraform

| Obvezna | Točke | Stanje |
|---|---|---|
| dodatno | 3 | ✓ gruča, prijava v Azure in nastavitve GitHub so v Terraformu |

## Zahteva

Uporabite Terraform za avtomatizacijo namestitve infrastrukture v oblak.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Konfiguracijske datoteke za potrebne vire | ✓ | `envs/prod` v repozitoriju [infrastructure](https://github.com/RSO-ekipa10/infrastructure): skupina virov in gruča AKS (`cluster.tf`), identiteta in vlogi (`azure.tf`), aplikacija funkcij za izvoz (`functions.tf`), mesečni proračun (`budget.tf`), nastavitve GitHub (`github.tf`) |
| Moduli za ponovno uporabo | ✓ | `modules/github-oidc`, uporabljen v `envs/prod` in `envs/test` |
| `terraform plan` in `apply` za spremembe | ✓ | prvi `apply` za RSO-ekipa10 izveden 23. 12. 2026, prevzem gruče in aplikacija funkcij 26. 12. 2026, proračun in obvezna preverjanja 29. 12. 2026, vsi po pregledanem načrtu |

## Kaj smo naredili

Ena korenska konfiguracija (`envs/prod`) upravlja dvoje:

1. **Azure:** skupino virov in gručo AKS ter identiteto, s katero se repozitorij `deployments` prijavi, da gručo vklopi,
   izklopi in v njej nastavi skrivnosti ([8. Namestitev v oblak](08-namestitev-v-oblak.md)), in njene tri vloge.
2. **GitHub:** spremenljivke in skrivnosti organizacije za to prijavo, dostop ekipe `devs` do 19 repozitorijev ter za
   štirinajst repozitorijev storitev in platforme in za `deployments` nastavitve, pravila veje `main`, iskanje
   skrivnosti v kodi (secret scanning) in varnostne posodobitve odvisnosti.

Prvi `apply` je bil izveden 23. decembra 2026: 17 virov prevzetih, 75 dodanih, 15 spremenjenih, 0 izbrisanih. Od
takrat se `main` teh petnajstih repozitorijev spremeni samo s pull requestom z zelenim preverjanjem. 26. decembra 2026 je
Terraform prevzel še skupino virov in gručo, ki smo ju na začetku projekta naredili ročno: 2 vira prevzeta, nič dodanega,
spremenjenega ali izbrisanega. Aplikacija je medtem delovala. Isti dan je Terraform iz nič naredil še vse, kar potrebuje
[izvoz revizijske sledi](16-serverless-funkcija.md) zunaj gruče: skupino virov, aplikacijo funkcij z načrtom Flex Consumption,
shrambo, identiteto in dnevnike z dnevno omejitvijo.

Druga korenska konfiguracija (`envs/test`) z istim modulom nastavi testno organizacijo.

## Kako deluje

- **Prijava brez gesla.** Modul `github-oidc` ustvari upravljano identiteto in za vsak naveden repozitorij zvezno
  poverilnico (federated credential). Ta zaupa samo kratkotrajnim žetonom GitHub za okolje `production` tega
  repozitorija; okolje dovoli samo vejo `main`. Poverilnica pozna repozitorij po številki, zato se preimenovan ali na
  novo ustvarjen repozitorij z istim imenom ne more prijaviti.
- **Ena prijava, tri vloge.** V Azure se prijavi samo `deployments`. Vgrajena vloga mu da dostop do gruče, lastna
  vloga pa na njej natanko dve dejanji: zagon in ustavitev. Naslednja večja vgrajena vloga bi smela gručo tudi izbrisati. Tretja
  velja samo za aplikacijo s funkcijo ([16](16-serverless-funkcija.md)), da jo sme namestiti.
- **Pravila vej.** Združitev v `main` zahteva pull request in zelen `pipeline / test` (v `deployments` `check`),
  prepovedana sta force push in brisanje veje. Edina izjema je aplikacija GitHub, ki v `deployments` zapiše izdano
  različico ([6. Cevovod CI/CD](06-cevovod-ci-cd.md)). Enako velja za `.github`, `audit-export` in `infrastructure`, vsak s
  preverjanjem svojega workflowa; oznak izdaj skupnega cevovoda (`v*`) ni mogoče premakniti ali izbrisati.
- **Tudi lastna preverjanja repozitorija so obvezna** (od 29. 12. 2026). Osem repozitorijev ima ob skupnem cevovodu še svoja, na
  primer integracijske teste ali pravila charta. Prej je bilo mogoče združiti tudi, ko je tako preverjanje padlo. Imena so v kodi na
  enem mestu (`further_checks`); kdor preverjanje preimenuje samo v workflowu, s tem ustavi vse združitve.
- **Omejitve imenskega prostora `prod`** (ResourceQuota in LimitRange) so v mapi `cluster/` istega repozitorija,
  uveljavi pa jih Argo CD ([10. Večnajemništvo](10-vecnajemnistvo.md)).
- **Stanje** je v Azure Storage z zaklepom, različicami in mehkim brisanjem; skupino virov stanja ščiti zaklep
  `CanNotDelete`, zato nobena konfiguracija ne more izbrisati lastnega stanja.
- **Prevzem namesto ponovnega ustvarjanja.** Kar je že obstajalo, je prišlo v stanje z bloki `import`: repozitoriji in dve
  spremenljivki organizacije s prvim `apply`, skupina virov `rso-rg` in gruča `rso-cluster` pozneje. V kodi gruče je vsaka
  vrednost natanko takšna, kot jo ima Azure. Zato je bil načrt prevzema prazen in vsaka razlika v poznejšem načrtu pomeni, da je
  nekdo gručo spremenil mimo Terraforma.
- **Skaliranje gruče** je v kodi: samodejno med enim in dvema vozliščema (drugo samo, dokler kateri pod čaka na prostor;
  stane približno 0,14 USD na uro). Število vozlišč je izvzeto iz sprememb (`ignore_changes`), ker ga določa samodejno
  skaliranje, dodatek KEDA pa zato, ker ga vklopimo samo za prikaz skaliranja po zaostanku dogodkov. README ima zanj postopek.
- **Mesečni proračun** v višini 40, v valuti računa, velja za celo naročnino. Lastnikoma pošlje e-pošto, ko poraba doseže polovico,
  ko doseže celoto in ko Azure napove, da jo bo mesec presegel. Proračun samo na `rso-rg` bi večino stroška spregledal, ker so
  vozlišča v skupini virov, ki jo naredi AKS sam.
- **Varovala.** Gruča, njena skupina virov in repozitoriji imajo `prevent_destroy`, repozitoriji še `archive_on_destroy`;
  Terraform repozitorijev nikoli ne ustvari ali izbriše. Ob vrednostih gruče, ki bi ob spremembi zahtevale novo gručo, to
  piše v kodi. Načrt se ustavi, če je izbrana napačna naročnina Azure.
- **Postopek.** `terraform plan -out`, pregled načrta (ustavimo se pri vsakem `destroy` ali `replace`), `apply`
  natanko pregledanega načrta. README vnaprej našteje, kaj sme biti v prvem načrtu.
- **Cevovod** ob vsakem pull requestu požene `terraform fmt -check`, `validate`, `terraform test` (testi modula),
  TFLint, Checkov in preverjanje omejitev `prod` proti shemam Kubernetes.

## Analiza

- **Ena prijava namesto štirinajstih.** Prva zasnova je dala prijavo vsakemu repozitoriju, ki namešča. Vloga za dostop
  do gruče je znotraj nje v resnici skrbniška, zato bi bilo skrbnikov štirinajst. Odkar različice prinese Argo CD,
  storitve prijave ne potrebujejo; skrčili smo jo pred prvim `apply`, zato odvečnih pravic nikoli ni bilo. Cena: tudi
  ta ena vloga je v gruči skrbniška; ožja bi zahtevala povezavo gruče z Entra ID.
- **Kaj v Terraform in kaj ne.** Terraform upravlja dolgožive vire in nastavitve, ki se spreminjajo redko in morajo
  biti pregledane. Objekte Kubernetes upravlja Argo CD, ker se spremenijo ob vsaki izdaji. Vklop in izklop gruče dela
  workflow `cluster`: Terraform nastavitve vklopa nima, zato ustavljene gruče ne vidi kot odstopanje. Dokler je
  ustavljena, Azure ne izda poverilnic zanjo, zato gre načrt za druge vire takrat brez osvežitve (`-refresh=false`).
- **Kaj je v stanju.** Vse, kar Terraform upravlja, je zapisano v njegovem stanju; zato poverilnice (Docker Hub,
  baze) niso v Terraformu, ampak v organizacijskih skrivnostih. Cena prevzema gruče je ena izjema: ponudnik `azurerm` v stanje
  zapiše njeno skrbniško poverilnico. Kdor bere stanje, bi torej lahko upravljal gručo, zato je branje dovoljeno samo z
  vlogo Storage Blob Data Contributor na računu stanja.
- **Najprej prevzem, potem spremembe.** Prevzem in prva prava sprememba gruče sta ločena pull requesta. Če bi bila skupaj, v
  načrtu ne bi ločili, kaj smo hoteli spremeniti in kaj je ročno narejena gruča imela drugače, kot smo mislili.
- **OIDC namesto skrivnosti odjemalca.** V GitHubu ni dolgoživega gesla za Azure; zvezna poverilnica velja samo za
  določen repozitorij in okolje.
- **Nastavitve GitHub kot koda.** Pravila vej in dostopi se spremenijo s pregledanim pull requestom, ne s kliki na
  straneh z nastavitvami, ki jih nihče ne vidi.

## Dokazi

- **Prvi `apply`:** `Apply complete! Resources: 17 imported, 75 added, 15 changed, 0 destroyed.` To so natanko
  števila, ki jih README napove za prvi načrt.
- **Prevzem gruče**, 26. 12. 2026: `Apply complete! Resources: 2 imported, 0 added, 0 changed, 0 destroyed.` Pred tem je
  načrt pokazal enaka števila ([infrastructure #8](https://github.com/RSO-ekipa10/infrastructure/pull/8)).
- **Aplikacija funkcij**, 26. 12. 2026: `Apply complete! Resources: 11 added, 0 changed, 0 destroyed.` Dvajset minut pozneje je
  `deployments` vanjo [namestil kodo](https://github.com/RSO-ekipa10/deployments/actions/runs/51989786536) in izvoz je deloval.
- **Pravila za zadnje tri repozitorije**, 28. 12. 2026: `Apply complete! Resources: 4 added, 0 changed, 0 destroyed.`
- **Primer načrta in izvedbe**, 26. 12. 2026: okolje `stop-later`, po katerem se gruča štiri ure po vklopu sama izklopi
  ([8](08-namestitev-v-oblak.md)). Izpis je skrajšan, izpuščeno je označeno s tremi pikami.

  ```text
  $ terraform plan -out wait.tfplan
  Terraform will perform the following actions:

    # github_repository_environment.stop_later will be created
    + resource "github_repository_environment" "stop_later" {
        + environment         = "stop-later"
        + repository          = "deployments"
        + wait_timer          = 240
        ...
    # github_repository_environment_deployment_policy.stop_later_main will be created
    + resource "github_repository_environment_deployment_policy" "stop_later_main" {
        + branch_pattern = "main"
        ...
  Plan: 2 to add, 0 to change, 0 to destroy.

  $ terraform apply wait.tfplan
  Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
  ```

- **Učinek v Azure:** [zagon `rollout`](https://github.com/RSO-ekipa10/deployments/actions/runs/51325714912) se je z
  novo identiteto prijavil in prebral stanje gruče.
- **Prijava v rabi:** [vklop](https://github.com/RSO-ekipa10/deployments/actions/runs/51820647735) je z njo v gručo namestil
  aplikacijo, [izklop](https://github.com/RSO-ekipa10/deployments/actions/runs/51827889270) jo je z lastno vlogo ustavil
  (25. 12. 2026), [vklop naslednjega dne](https://github.com/RSO-ekipa10/deployments/actions/runs/51931161384) pa zagnal.
- **Učinek na GitHubu:** aktivno [pravilo veje `main`](https://github.com/RSO-ekipa10/deployments/rules) in okolje
  `production` v `deployments`.
- Zagoni workflowa [`terraform.yml`](https://github.com/RSO-ekipa10/infrastructure/actions/workflows/terraform.yml) v
  repozitoriju infrastructure.
- `terraform test` za modul `github-oidc`: predmet poverilnice, vgrajena in lastna vloga, zavrnjena vloga brez imena
  ali z dvema, zavrnjeno prazno okolje in več kot 20 repozitorijev.

## Omejitve in naslednji koraki

1. Identiteta samo za branje in `plan` ob vsakem pull requestu; zdaj načrt naredi član ekipe lokalno.
2. V repozitoriju documentation pravilo veje prepove samo force push in brisanje, ker nima preverjanj, ki bi jih lahko
   zahtevalo.
