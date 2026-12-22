# Herní export

[Zpět na přehled](../../README.cs.md) | [English](../en/game-export.md)

Každá skupina ve scéně je jeden asset a uloží se do vlastního souboru.

## Postup

1. Pojmenuj skupiny tak, jak se mají jmenovat ve hře, například `SM_Bedna`.
2. Otevři **Soubor → Herní export**.
3. Vyber engine a složku. Pro Unreal vyber složku uvnitř `Content` svého projektu.
4. Zapni **Zapéct textury**, pokud mají materiály vrstvy.
5. Klikni na **Zkontrolovat assety** a oprav, co hlásí.
6. Klikni na **Exportovat assety**.

Příště stačí `Ctrl+Shift+E`, použije stejné nastavení.

## Co který engine dostane

| | Unreal | Unity | Godot |
|---|---|---|---|
| Model | FBX | FBX | glTF (`.glb`) |
| Normálová mapa | DirectX | OpenGL | OpenGL |
| Drsnost, kov, zastínění | `_ORM` | `_MaskMap` | uvnitř souboru |
| Kolize | `UCX_` | `_Collider_` | `-convcolonly` |

Textury pro Unreal a Unity leží vedle modelu: `T_Název_BaseColor`, `T_Název_Normal` atd.

**V Unrealu** u textur `_ORM` a `_Height` vypni **sRGB**.

## LODy a kolize

- **LODy:** vyber skupinu, v jejích vlastnostech klikni na **+ Přidat LOD**. Godot si LODy dělá sám při importu.
- **Kolize:** **Kvádr** pro krabice, **Obálka** pro jednoduché tvary, **Části** pro židle, oblouky a tvary L nebo U.

## Než exportuješ

- Pivot dej tam, za co se předmět ve hře umisťuje, většinou dolů doprostřed.
- Velikosti jsou skutečné, metr v editoru je metr ve hře.
- Po změně modelu exportuj znovu do stejné složky, engine nabídne reimport.
