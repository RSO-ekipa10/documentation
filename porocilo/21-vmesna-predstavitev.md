# 21. Vmesna predstavitev

| Obvezna | Točke | Stanje |
|---|---|---|
| dodatno | do 10 | ✓ predstavljeno na vajah 16. 12. 2026 |

## Zahteva

Kratek javni pitch projekta na vajah: predstavitev arhitekturne zasnove in že razvitih delov.

## Kaj smo predstavili

1. **Problem in ideja.** Zasebni napovedni trgi znotraj organizacije: cena delnice DA pove, kako verjeten se izid zdi
   skupini.
2. **Arhitektura.** Sedem mikrostoritev, prehod, identiteta, posrednik in baza ([pregled](00-uvod.md#arhitektura)).
3. **Prikaz** v lokalnem Docker Compose. Dve organizaciji; skrbnik povabi člana; polog prek plačilnega ponudnika; skrbnik
   ustvari in odpre trg, bot postavi ponudbe; član kupi delnice DA; trg se razreši in izplača.
4. **Kaj je narejeno in kaj sledi** ([tabela zahtev](../README.md#zahteve)).

## Omejitve in naslednji koraki

- Od predstavitve se je spremenilo: isti tok teče v Azure na javnem naslovu in je tam v celoti preizkušen v brskalniku
  ([8](08-namestitev-v-oblak.md), [15](15-graficni-vmesnik.md)), uporabnik si račun ustvari sam in potrdi naslov po pošti.
