# 4. Dokumentacija

| Obvezna | Točke | Stanje |
|---|---|---|
| da | 3 | ✓ narejeno; dopolnjuje se z vsako spremembo |

## Zahteva

Ustvarite tehnično dokumentacijo za projekt.

| Minimalna zahteva | Stanje | Kje |
|---|---|---|
| Vse relevantne informacije o aplikaciji po dobrih praksah | ✓ | ta repozitorij s prilogama, README vsakega repozitorija, pogodbe API in dogodkov |
| Markdown ali drugo orodje za jasno organizacijo | ✓ | Markdown na GitHubu, diagrami Mermaid |

## Kaj smo naredili

Začetna točka je [stran organizacije](https://github.com/RSO-ekipa10): kaj je Chance, kje začeti in po ena vrstica o vsakem
repozitoriju. Dokumentacija je na treh ravneh:

| Raven | Kje | Za koga |
|---|---|---|
| Sistem | ta repozitorij: pregled, arhitektura, ena datoteka za vsako zahtevo, prilogi o podatkih in tokovih ter o nastavitvah | kdor želi razumeti celoto |
| Repozitorij | README vsakega repozitorija: kaj vsebuje, konfiguracija, zagon, testi, namestitev, omejitve | razvijalec, ki dela na eni storitvi |
| Pogodbe | `contracts/` vsake storitve: OpenAPI za API, AsyncAPI za dogodke | kdor kliče storitev ali bere njene dogodke |

## Kako deluje

- **Dokumentacija ob kodi.** README in pogodbe so v istem repozitoriju kot koda in se spremenijo v istem pull
  requestu, zato opisujejo kodo, ki je v `main`. Testi pogodb preverijo, da se poti in odgovori ujemajo z OpenAPI.
- **Enaka zgradba README.** Vsaka storitev opiše: kaj dela, API, dogodke, konfiguracijo (ime, privzeta vrednost,
  pomen), zaustavitev, lokalni zagon, teste, zgradbo kode in namestitev.
- **Poročilo po zahtevah.** Vsaka zahteva ima datoteko z istimi razdelki (zahteva, kaj, kako, analiza, dokazi,
  omejitve), tako da je pri vsaki jasno, ali je izpolnjena in kje.

## Analiza

- **Markdown na GitHubu namesto wikija ali ločenega orodja.** Dokumentacija je različicirana s kodo, gre skozi pull
  request in se bere tam, kjer je koda. GitHub izriše tabele in diagrame Mermaid brez dodatnega orodja.
- **Ločen repozitorij za poročilo.** Opis sistema sega čez vse repozitorije, zato ni v nobenem od njih. README
  posamezne storitve ostane kratek in praktičen.
- **Sproti, ne na koncu.** Datoteka zahteve se posodobi s spremembo, ki zahtevo spremeni. Poročilo na koncu bi
  zahtevalo rekonstrukcijo odločitev, ko se razlogov ne spomnimo več natančno.

## Dokazi

- [Pregled sistema](00-uvod.md) in tabela zahtev v [README](../README.md).
- [Priloga A](priloga-a-podatki-in-tokovi.md): kdo je lastnik katerih podatkov ter potek pologa, dviga in trga, tudi ko gre kaj narobe.
- [Priloga B](priloga-b-nastavitve.md): vse nastavitve vseh storitev. Imena smo s programom primerjali s
  seznami v README storitev; v tabelah manjkajo samo tri nastavitve za lokalni zagon, ki jih priloga omeni.
- README vsakega repozitorija v organizaciji [RSO-ekipa10](https://github.com/RSO-ekipa10).

## Omejitve in naslednji koraki

- README storitev in prilogi so ločeni zapisi istih nastavitev, zato jih je treba ob novi nastavitvi dopolniti na obeh mestih.
