# 22. Terraform

| Obvezna | Točke | Stanje |
|---|---|---|
| dodatno | 3 | ◐ napisano in preizkušeno, prvi `apply` še ni izveden |

## Zahteva

Uporabite Terraform za avtomatizacijo namestitve infrastrukture v oblak.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Konfiguracijske datoteke za potrebne vire | ✓ | `envs/prod` v repozitoriju [infrastructure](https://github.com/RSO-ekipa10/infrastructure) |
| Moduli za ponovno uporabo | ✓ | `modules/github-oidc`, uporabljen v `envs/prod` in `envs/test` |
| `terraform plan` in `apply` za spremembe | ◐ | postopek plan, pregled, apply je opisan; prvi `apply` za RSO-ekipa10 še ni izveden |

## Kaj smo naredili

Ena korenska konfiguracija (`envs/prod`) upravlja dvoje:

1. **Azure:** uporabniško dodeljeno upravljano identiteto `rso-github-deploy`, s katero se cevovodi prijavijo pri
   namestitvi, z eno zvezno poverilnico (federated credential) za vsak repozitorij, ki namešča, in njeno vlogo na
   gruči AKS.
2. **GitHub:** spremenljivke in skrivnosti organizacije za prijavo v Azure, dostop ekipe `devs` do repozitorijev ter
   nastavitve, okolje `production` in pravila veje `main` za vsak repozitorij, ki namešča.

Druga korenska konfiguracija (`envs/test`) z istim modulom nastavi testno organizacijo.

## Kako deluje

- **Modul `github-oidc`** iz seznama repozitorijev ustvari identiteto in za vsak repozitorij zvezno poverilnico, ki
  zaupa samo žetonom GitHub za vejo `main` in okolje `production` tega repozitorija. Nov repozitorij je ena vrstica.
- **Stanje** je v Azure Storage z zaklepom, različicami in mehkim brisanjem; skupino virov stanja ščiti zaklep
  `CanNotDelete`, zato nobena konfiguracija ne more izbrisati lastnega stanja.
- **Prevzem namesto ponovnega ustvarjanja.** Skupina virov `rso-rg` in gruča `rso-cluster` sta bili ustvarjeni ročno;
  prevzem v Terraform je pripravljen z bloki `import`, ne z brisanjem in ponovnim ustvarjanjem.
- **Skaliranje gruče.** Pripravljena koda za prevzem že vsebuje dogovorjeno skaliranje: samodejno skaliranje
  vozlišč med enim in dvema (drugo vozlišče samo, dokler kateri pod čaka na prostor) in dodatek KEDA za storitve, ki
  se skalirajo po zaostanku dogodkov. Ker gruča še ni prevzeta, se obe spremembi naredita z enim ukazom vsaka; README
  repozitorija ima zanju postopek s stroški (drugo vozlišče približno 0,14 USD na uro, dokler teče) in vrstni red
  izklopa. KEDA je v kodi izvzeta iz sprememb (`ignore_changes`), ker jo vklapljamo in izklapljamo ročno.
- **Varovala.** Repozitoriji imajo `prevent_destroy` in `archive_on_destroy`; Terraform repozitorijev nikoli ne
  ustvari ali izbriše.
- **Postopek.** `terraform plan -out`, pregled načrta (ustavimo se pri vsakem `destroy` ali `replace`), `apply`
  natanko pregledanega načrta.
- **Cevovod** ob vsakem pull requestu požene `terraform fmt -check`, `validate`, `terraform test` (testi modula),
  TFLint in Checkov.

## Analiza

- **Kaj v Terraform in kaj ne.** Terraform upravlja dolgožive vire in nastavitve, ki se spreminjajo redko in morajo
  biti pregledane. Objekti Kubernetes ostanejo Helmu (vsaka storitev jih namesti iz svojega cevovoda), zagon in
  ustavitev gruče pa ukazom `az aks start` in `stop`, ker Terraform ne pozna stanja vklopa.
- **Brez gesel v stanju.** Vse, kar Terraform upravlja, je zapisano v njegovem stanju; zato poverilnice (Docker Hub,
  baze) niso v Terraformu, ampak v organizacijskih skrivnostih.
- **OIDC namesto skrivnosti odjemalca.** Cevovodi nimajo dolgoživega gesla za Azure; zvezna poverilnica velja samo za
  določen repozitorij, vejo in okolje.
- **Nastavitve GitHub kot koda.** Pravila vej in dostopi se spremenijo s pregledanim pull requestom, ne s kliki na
  straneh z nastavitvami, ki jih nihče ne vidi.

## Dokazi

- Zagoni workflowa `terraform.yml` v repozitoriju infrastructure.
- `terraform test` za modul `github-oidc`.

## Omejitve in naslednji koraki

1. Prvi `apply` za RSO-ekipa10 (identiteta, spremenljivke, okolja, pravila vej).
2. Prevzem `rso-rg` in `rso-cluster` z bloki `import`, šele po ukazu za razpon samodejnega skaliranja, da načrt
   prevzema ne pokaže razlik v številu vozlišč. Ukaza za skaliranje še nista bila izvedena.
3. Opozorilo proračuna na skupini virov, identiteta samo za branje in `plan` ob vsakem pull requestu.
