# Chance: tehnična dokumentacija

Tehnična dokumentacija in poročilo projekta **Chance**, večnajemniške oblačne platforme za zasebne napovedne trge
(predmet Računalniške storitve v oblaku, 2026/27). Koda je v ostalih repozitorijih organizacije
[RSO-ekipa10](https://github.com/RSO-ekipa10); tu je opisano, kaj sistem dela, kako je zgrajen in zakaj tako.

Začnite s [pregledom sistema](porocilo/00-uvod.md): kaj je Chance, arhitektura, storitve in repozitoriji.

## Zahteve

Oznake stanja: ✓ narejeno in preizkušeno, ◐ delno narejeno, ○ načrtovano. Stanje na dan 28. 12. 2026.

Aplikacija je 25. 12. 2026 prvič tekla v oblaku (Azure AKS), dan pozneje pa smo v brskalniku preizkusili vse njene glavne
tokove. Od 26. 12. 2026 v AKS tečeta tudi market-data in observability; metrike, dnevnike in sledi, ki se tam zbirajo, smo
isti dan pregledali. 27. 12. 2026 smo v AKS dodali še preizkuse z obremenitvijo in izpadi.
✓ pomeni, da so minimalne zahteve izpolnjene in preizkušene: v AKS, kjer poglavje to navede, sicer s testi, v Docker
Compose ali v lokalnem Kubernetesu. Javni naslov odgovarja samo, ko je gruča vklopljena. Kaj v AKS še ni preizkušeno, je
našteto v poglavju [8. Namestitev v oblak](porocilo/08-namestitev-v-oblak.md) in v omejitvah posameznih poglavij.

| # | Zahteva | Obvezna | Točke | Stanje |
|---|---|---|---|---|
| 1 | [Repozitorij](porocilo/01-repozitorij.md) | da | 2 | ✓ |
| 2 | [Mikrostoritve in cloud-native aplikacija](porocilo/02-mikrostoritve-in-cloud-native.md) | da | 5 | ✓ |
| 3 | [Podatkovna baza za vsako mikrostoritev](porocilo/03-podatkovna-baza-za-vsako-mikrostoritev.md) | da | 3 | ✓ |
| 4 | [Dokumentacija](porocilo/04-dokumentacija.md) | da | 3 | ✓ |
| 5 | [Dokumentacija API](porocilo/05-dokumentacija-api.md) | ne | 4 | ✓ |
| 6 | [Cevovod CI/CD](porocilo/06-cevovod-ci-cd.md) | ne | 6 | ✓ |
| 7 | [Helm charts](porocilo/07-helm-charts.md) | ne | 5 | ✓ |
| 8 | [Namestitev v oblak](porocilo/08-namestitev-v-oblak.md) | da | 6 | ✓ |
| 9 | [Zunanji API](porocilo/09-zunanji-api.md) | ne | 4 | ✓ |
| 10 | [Večnajemništvo](porocilo/10-vecnajemnistvo.md) | ne | 6 | ✓ |
| 11 | [Preverjanje zdravja](porocilo/11-preverjanje-zdravja.md) | ne | 5 | ✓ |
| 12 | [Event sourcing in CQRS](porocilo/12-event-sourcing-in-cqrs.md) | ne | 6 | ✓ |
| 13 | [Izolacija in toleranca napak](porocilo/13-izolacija-in-toleranca-napak.md) | ne | 6 | ✓ |
| 14 | [Upravljanje s konfiguracijo](porocilo/14-upravljanje-s-konfiguracijo.md) | ne | 5 | ✓ |
| 15 | [Grafični vmesnik](porocilo/15-graficni-vmesnik.md) | da | 5 | ✓ |
| 16 | [Serverless funkcija](porocilo/16-serverless-funkcija.md) | ne | 6 | ✓ |
| 17 | [GraphQL in gRPC](porocilo/17-graphql-in-grpc.md) | ne | 5 | ✓ |
| 18 | [Event streaming](porocilo/18-event-streaming.md) | ne | 6 | ✓ |
| 19 | [Centralizirano beleženje dnevnikov](porocilo/19-centralizirano-belezenje.md) | ne | 6 | ✓ |
| 20 | [Zbiranje metrik](porocilo/20-zbiranje-metrik.md) | ne | 6 | ✓ |
| 21 | [Vmesna predstavitev](porocilo/21-vmesna-predstavitev.md) | dodatno | 10 | ✓ predstavljeno |
| 22 | [Terraform](porocilo/22-terraform.md) | dodatno | 3 | ✓ |
| 23 | [API Gateway](porocilo/23-api-gateway.md) | dodatno | 8 | ✓ |
| 24 | [IAM, OAuth2, OIDC](porocilo/24-iam-oauth2-oidc.md) | dodatno | 4 | ✓ |

V točkah osnovnih zahtev (100): ✓ 100, ◐ 0, ○ 0. Dodatne točke (do 25): ✓ 25, ◐ 0, ○ 0; za vmesno predstavitev je mogočih do 10.

Prilogi: [A. Podatki in poslovni tokovi](porocilo/priloga-a-podatki-in-tokovi.md) in
[B. Nastavitve vseh storitev](porocilo/priloga-b-nastavitve.md).

## Zgradba poročila

Vsaka zahteva ima svojo datoteko z enakimi razdelki:

1. **Zahteva**: naloga in njene minimalne zahteve, vsaka s stanjem in mestom, kjer je izpolnjena.
2. **Kaj smo naredili**: rešitev v nekaj stavkih.
3. **Kako deluje**: potek, sestavni deli in podrobnosti, ki so pomembne za razumevanje.
4. **Analiza**: zakaj tako, katere možnosti smo zavrnili in kaj nas izbira stane.
5. **Dokazi**: testi, ukazi in posnetki zaslona.
6. **Omejitve in naslednji koraki**.

Dokumentacija nastaja sproti: sprememba, ki vpliva na zahtevo, posodobi tudi njeno datoteko in vrstico v tabeli
zgoraj.
