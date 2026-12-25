# 22. Terraform

| Obvezna | Točke | Stanje |
|---|---|---|
| dodatno | 3 | ◐ prijava v Azure in nastavitve GitHub uveljavljene in v uporabi, gruča še ni prevzeta v Terraform |

## Zahteva

Uporabite Terraform za avtomatizacijo namestitve infrastrukture v oblak.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Konfiguracijske datoteke za potrebne vire | ◐ | `envs/prod` v repozitoriju [infrastructure](https://github.com/RSO-ekipa10/infrastructure): identiteta, vlogi in nastavitve GitHub; gruča je bila narejena ročno, koda za njen prevzem je pripravljena in še izklopljena |
| Moduli za ponovno uporabo | ✓ | `modules/github-oidc`, uporabljen v `envs/prod` in `envs/test` |
| `terraform plan` in `apply` za spremembe | ✓ | prvi `apply` za RSO-ekipa10 izveden 23. 12. 2026 po pregledanem načrtu |

## Kaj smo naredili

Ena korenska konfiguracija (`envs/prod`) upravlja dvoje:

1. **Azure:** identiteto, s katero se repozitorij `deployments` prijavi, da gručo vklopi, izklopi in v njej nastavi
   skrivnosti ([8. Namestitev v oblak](08-namestitev-v-oblak.md)), in njeni vlogi na gruči AKS.
2. **GitHub:** spremenljivke in skrivnosti organizacije za to prijavo, dostop ekipe `devs` do 18 repozitorijev ter za
   štirinajst repozitorijev storitev in platforme in za `deployments` nastavitve, pravila veje `main`, iskanje
   skrivnosti v kodi (secret scanning) in varnostne posodobitve odvisnosti.

Prvi `apply` je bil izveden 23. decembra 2026: 17 virov prevzetih, 75 dodanih, 15 spremenjenih, 0 izbrisanih. Od
takrat se `main` teh petnajstih repozitorijev spremeni samo s pull requestom z zelenim preverjanjem.

Druga korenska konfiguracija (`envs/test`) z istim modulom nastavi testno organizacijo.

## Kako deluje

- **Prijava brez gesla.** Modul `github-oidc` ustvari upravljano identiteto in za vsak naveden repozitorij zvezno
  poverilnico (federated credential). Ta zaupa samo kratkotrajnim žetonom GitHub za okolje `production` tega
  repozitorija; okolje dovoli samo vejo `main`. Poverilnica pozna repozitorij po številki, zato se preimenovan ali na
  novo ustvarjen repozitorij z istim imenom ne more prijaviti.
- **Ena prijava, dve vlogi.** V Azure se prijavi samo `deployments`. Vgrajena vloga mu da dostop do gruče, lastna
  vloga pa natanko dve dejanji: zagon in ustavitev. Naslednja večja vgrajena vloga bi smela gručo tudi izbrisati.
- **Pravila vej.** Združitev v `main` zahteva pull request in zelen `pipeline / test` (v `deployments` `check`),
  prepovedana sta force push in brisanje veje. Edina izjema je aplikacija GitHub, ki v `deployments` zapiše izdano
  različico ([6. Cevovod CI/CD](06-cevovod-ci-cd.md)).
- **Omejitve imenskega prostora `prod`** (ResourceQuota in LimitRange) so v mapi `cluster/` istega repozitorija,
  uveljavi pa jih Argo CD ([10. Večnajemništvo](10-vecnajemnistvo.md)).
- **Stanje** je v Azure Storage z zaklepom, različicami in mehkim brisanjem; skupino virov stanja ščiti zaklep
  `CanNotDelete`, zato nobena konfiguracija ne more izbrisati lastnega stanja.
- **Prevzem namesto ponovnega ustvarjanja.** Obstoječe repozitorije in dve spremenljivki organizacije je prvi `apply`
  prevzel z bloki `import`. Enako je pripravljen prevzem skupine virov `rso-rg` in gruče `rso-cluster`, ki sta bili
  ustvarjeni ročno; do takrat ju Terraform samo prebere.
- **Skaliranje gruče.** Pripravljena koda za prevzem že vsebuje dogovorjeno skaliranje: samodejno skaliranje
  vozlišč med enim in dvema (drugo vozlišče samo, dokler kateri pod čaka na prostor) in dodatek KEDA za storitve, ki
  se skalirajo po zaostanku dogodkov. Ker gruča še ni prevzeta, se obe spremembi naredita z enim ukazom vsaka; README
  repozitorija ima zanju postopek s stroški (drugo vozlišče približno 0,14 USD na uro, dokler teče) in vrstni red
  izklopa. Razpon vozlišč je tako že nastavljen, KEDA še ni vklopljena. V kodi je izvzeta iz sprememb (`ignore_changes`), ker
  jo vklapljamo in izklapljamo ročno.
- **Varovala.** Repozitoriji imajo `prevent_destroy` in `archive_on_destroy`; Terraform repozitorijev nikoli ne
  ustvari ali izbriše. Načrt se ustavi, če je izbrana napačna naročnina Azure.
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
  workflow `cluster`: Terraform nastavitve vklopa nima, zato ustavljene gruče ne vidi kot odstopanje.
- **Brez gesel v stanju.** Vse, kar Terraform upravlja, je zapisano v njegovem stanju; zato poverilnice (Docker Hub,
  baze) niso v Terraformu, ampak v organizacijskih skrivnostih.
- **OIDC namesto skrivnosti odjemalca.** V GitHubu ni dolgoživega gesla za Azure; zvezna poverilnica velja samo za
  določen repozitorij in okolje.
- **Nastavitve GitHub kot koda.** Pravila vej in dostopi se spremenijo s pregledanim pull requestom, ne s kliki na
  straneh z nastavitvami, ki jih nihče ne vidi.

## Dokazi

- **Prvi `apply`:** `Apply complete! Resources: 17 imported, 75 added, 15 changed, 0 destroyed.` To so natanko
  števila, ki jih README napove za prvi načrt.
- **Učinek v Azure:** [zagon `rollout`](https://github.com/RSO-ekipa10/deployments/actions/runs/51325714912) se je z
  novo identiteto prijavil in prebral stanje gruče.
- **Prijava v rabi:** [vklop](https://github.com/RSO-ekipa10/deployments/actions/runs/51820647735) je z njo v gručo namestil
  aplikacijo, [izklop](https://github.com/RSO-ekipa10/deployments/actions/runs/51827889270) je z lastno vlogo gručo ustavil
  (25. 12. 2026).
- **Učinek na GitHubu:** aktivno [pravilo veje `main`](https://github.com/RSO-ekipa10/deployments/rules) in okolje
  `production` v `deployments`.
- Zagoni workflowa [`terraform.yml`](https://github.com/RSO-ekipa10/infrastructure/actions/workflows/terraform.yml) v
  repozitoriju infrastructure.
- `terraform test` za modul `github-oidc`: predmet poverilnice, vgrajena in lastna vloga, zavrnjena vloga brez imena
  ali z dvema, zavrnjeno prazno okolje in več kot 20 repozitorijev.

## Omejitve in naslednji koraki

1. Prevzem `rso-rg` in `rso-cluster` z bloki `import`. Razpon vozlišč v kodi se z gručo že ujema, omrežje pa ne: gruča ima
   od 25. 12. 2026 Cilium, koda še prejšnje nastavitve. Popraviti jo moramo pred prevzemom, sicer bi načrt pokazal razlike.
2. Pravice za zagon workflow `cluster` še ni uporabil, ker je gruča ob prvi namestitvi že tekla.
3. Opozorilo proračuna na skupini virov, identiteta samo za branje in `plan` ob vsakem pull requestu; zdaj načrt
   naredi član ekipe lokalno.
4. Repozitoriji infrastructure, `.github`, audit-export in documentation pravil veje še nimajo.
