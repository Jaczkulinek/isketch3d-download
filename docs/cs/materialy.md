# Materiály a sdílená knihovna

[Zpět na přehled](../../README.cs.md) | [English](../en/materials.md)

Materiály jsou v pravém panelu. Aby byly vidět celé, přepni zobrazení na **Materiály (PBR)**. Stínované zobrazení ukazuje jen základní barvu.

## Rychlý začátek

1. V panelu Materiály otevři **Knihovna**.
2. Klikni na materiál, nebo ho přetáhni na objekt.
3. V záložce **V modelu** ho uprav: barva, drsnost, povrch, vrstvy.

Natíráš nástrojem Barva (`B`). Jednotlivé plochy natřeš, když skupinu nejdřív otevřeš dvojklikem.

## Vrstvy

Vrstva je další nátěr. **Maska** říká, kde se objeví:

| Maska | K čemu je |
|---|---|
| Hrany | odřené hrany a rohy |
| Kouty, Zastínění | špína a prach |
| Šum | skvrny, rez, odloupaná barva |
| Praskliny | popraskaný lak a dřevo |
| Směr, Výška | prach nahoře, bláto dole |

Pro opotřebené předměty začni hotovým materiálem z kategorie **Malované dřevo** nebo **Lakovaný kov**. Nejvíc vynikne na zaoblených hranách, takže nejdřív použij Bevel.

U vrstvy s prasklinami zapni **Jen na vrstvě pod**, když mají být vidět jen tam, kde je vrstva pod ní.

## Low-poly paleta

**+ Paleta** vytvoří jednu malou texturu s políčky barev. Klikni na políčko a natírej plochy. UV se nastaví samo a celá hra může sdílet jednu texturu.

## Zapečení

Hra vrstvy nezná, potřebuje textury. Vyber skupinu a dole v panelu klikni na **Zapéct**. Vznikne barva, ORM, normálová a výšková mapa. Umí to i [herní export](herni-export.md) sám.

Model k tomu potřebuje UV: **UV editor → Rozbalit (Smart)**, potom **Zabalit**. Detaily jako nýty jde zapéct z podrobného modelu do jednoduchého.

## Světlo

Sekce **Světlo** nabízí studio, slunce, západ i vlastní panorama `.hdr`. Mění jen náhled, ne model.

## Sdílení s kolegy

- **Jeden materiál:** **Exportovat…** uloží soubor `.iskmat` i s texturami. Kolega ho přetáhne do okna.
- **Společná knihovna:** v části **Moje knihovna** klikni na **Složka…** a vyber složku na OneDrivu, Dropboxu, síťovém disku nebo v gitu. Každý, kdo zvolí stejnou složku, vidí stejné materiály. Přidáváš tlačítkem **Uložit do knihovny**.
