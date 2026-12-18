# 8. Namestitev v oblak

| Obvezna | Točke | Stanje |
|---|---|---|
| da | 6 | ○ naslednji korak |

## Zahteva

Namestite aplikacijo v oblačnem okolju.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Oblačna platforma | ◐ | Microsoft Azure: gruča AKS `rso-cluster` v skupini virov `rso-rg` obstaja |
| Javno dostopna gruča in aplikacija | ○ | prek API prehoda s certifikatom Let's Encrypt, po prvi namestitvi |

## Kaj smo naredili

Gruča AKS je ustvarjena, vse komponente pa imajo chart in namestitveni korak v cevovodu. Aplikacija v gruči še ne
teče.

## Kako bo delovalo

- **Imenski prostori.** `prod` za storitve, bazo in posrednik; `gateway` za Traefik in oauth2-proxy; `cert-manager`
  za cert-manager; `monitoring` za opazovanje.
- **Vrstni red ni pomemben.** Storitve se zaženejo tudi brez posrednika in počakajo na bazo, zato jih lahko cevovodi
  namestijo v poljubnem vrstnem redu. Prehod si sam pripravi, kar potrebuje: njegov cevovod pred chartom namesti
  CRD-je Gateway API, cert-manager in Traefik ([6](06-cevovod-ci-cd.md)).
- **Javni dostop.** Edini javni naslov ima Traefik (Service tipa LoadBalancer). Ime `PUBLIC_HOST` mora v DNS kazati
  na ta naslov; nato cert-manager pridobi certifikat Let's Encrypt prek izziva HTTP-01, prehod pa preusmeri HTTP na
  HTTPS.
- **Stroški.** Gruča teče samo, ko jo potrebujemo; ustavimo jo z `az aks stop` in s tem ustavimo stroške vozlišč.

## Analiza

- **Azure AKS** priporoča predmet; upravljana nadzorna ravnina (control plane) pomeni, da vzdržujemo le vozlišča.
- **Majhna gruča.** Velikost vozlišč omejuje študentski kredit, zato smo izbrali lahke komponente: en strežnik
  PostgreSQL namesto sedmih, NATS namesto Kafke, Loki namesto Elasticsearch. Vsak zabojnik ima zahtevo za CPU in
  pomnilnik ter omejitev pomnilnika, zato Kubernetes ve, koliko podov gre na vozlišče.
- **Ena gruča in eno okolje.** Ločena gruča za testiranje bi podvojila stroške; razvoj in testi tečejo lokalno in v
  cevovodu.

## Dokazi

- Ob prvi namestitvi: javni naslov, posnetki zaslona aplikacije v oblaku in izpis `kubectl get pods -A`.

## Naslednji koraki

1. Prvi `terraform apply`: identiteta za namestitev in spremenljivke organizacije ([22. Terraform](22-terraform.md)).
2. Namestitev platforme: baza, posrednik, identiteta, prehod. Za prehod enkrat ročno imenski prostor `gateway`,
   spremenljivka organizacije `PUBLIC_HOST` ter skrivnosti `ACME_EMAIL` in `GATEWAY_ENV`, po prvi namestitvi pa zapis
   DNS za javni naslov.
3. Namestitev storitev prek cevovoda vsake storitve.
4. Preverjanje vsega, kar lokalno ni dokazljivo: certifikat, NetworkPolicy, sonde, `helm test`.
