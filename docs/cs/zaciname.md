# Začínáme

[Zpět na přehled](../../README.cs.md) | [English](../en/getting-started.md)

## První spuštění

Uvítací okno nabídne šablonu (herní asset, low-poly, budovy), poslední soubory a hotové ukázky. Pro první seznámení otevři ukázku **Bedna s PBR materiálem a vrstvami**.

## Pohyb ve scéně

| Myš | Co dělá |
|---|---|
| Prostřední tlačítko a tažení | otáčí pohled |
| Shift + prostřední tlačítko | posouvá pohled |
| Kolečko | přibližuje ke kurzoru |

`Shift+Z` ukáže celou scénu. Pohledy zepředu, shora atd. jsou v liště a na osovém kříži v rohu.

## První bedna

1. Zmáčkni `R` (Obdélník), klikni do počátku a táhni. Napiš `600;400` a Enter.
2. Zmáčkni `P` (Push/Pull), klikni na plochu a táhni nahoru. Napiš `400` a Enter.
3. Mezerníkem se vrať na Výběr, trojklikem označ celé těleso a zmáčkni `G`. Vznikne skupina, tedy samostatný asset.
4. **Úpravy → Vybrat ostré hrany (pro Bevel)**, vezmi nástroj Bevel, táhni, napiš šířku a Enter.
5. `Ctrl+S` uloží soubor `.isk3d`.

Rozměr se píše kdykoli během nástroje, nikam se neklikne. Funguje i `120cm` nebo `1,2m`. Hodnota napsaná hned po dokončení operaci ještě upraví.

## Základní zkratky

| Nástroj | Klávesa | Nástroj | Klávesa |
|---|---|---|---|
| Výběr | Mezerník | Push/Pull | `P` |
| Čára | `L` | Přesun | `M` |
| Obdélník | `R` | Otočení | `Q` |
| Kruh | `C` | Měřítko | `S` |
| Oblouk | `A` | Guma | `E` |
| Odsazení | `F` | Metr / Kóta | `T` / `D` |
| Skupina | `G` | Barva | `B` |

Všechny zkratky ukáže a dovolí změnit **Zobrazení → Klávesové zkratky…**

## Import hotového modelu

Přetáhni soubor `.fbx`, `.glb`, `.obj` nebo `.stl` do okna, nebo zvol **Soubor → Importovat (fbx, glb, obj, stl)…**

FBX a glTF se načtou s rozdělením na části, UV, materiály i texturami. Obrázky textur nech ve stejné složce jako model nebo v podsložce `textures`. Když některý chybí, aplikace ho vypíše. Kostry a animace se nenačítají. OBJ přenese také UV, materiály a textury, jen u něj nech jeho soubor `.mtl`. Z STL se načte jen tvar.

## Co se hodí vědět

- **Skupina** drží tvar pohromadě. Co není ve skupině, se s okolím spojí. Dvojklikem skupinu otevřeš, `Esc` ji zavře.
- **Přichytávání:** kurzor se chytá konců, středů a hran. Šipky zamknou osu (→ X, ← Y, ↑ Z).
- **Ctrl** s Přesunem nebo Otočením vytvoří kopii. Potom `x5` udělá pět kopií v řadě.
- **Modrošedá plocha** je rub. Otočíš ji pravým tlačítkem → Obrátit plochy.
- `Ctrl+Z` vrátí všechno, i práci AI.

Dál: [Materiály](materialy.md) | [Herní export](herni-export.md) | [AI v aplikaci](ai.md)
