# Game export

[Back to overview](../../README.md) | [Česky](../cs/herni-export.md)

Each group in the scene is one asset and is saved to its own file.

## Steps

1. Name the groups the way they should be called in the game, for example `SM_Crate`.
2. Open **File → Game Export**.
3. Choose an engine and a folder. For Unreal, pick a folder inside your project's `Content`.
4. Turn on **Bake textures** if the materials have layers.
5. Click **Check Assets** and fix what it reports.
6. Click **Export Assets**.

Next time press `Ctrl+Shift+E`, it uses the same settings.

## What each engine gets

| | Unreal | Unity | Godot |
|---|---|---|---|
| Model | FBX | FBX | glTF (`.glb`) |
| Normal map | DirectX | OpenGL | OpenGL |
| Roughness, metal, occlusion | `_ORM` | `_MaskMap` | inside the file |
| Collision | `UCX_` | `_Collider_` | `-convcolonly` |

Textures for Unreal and Unity are next to the model: `T_Name_BaseColor`, `T_Name_Normal` and so on.

**In Unreal**, turn off **sRGB** for `_ORM` and `_Height` textures.

## LODs and collisions

- **LODs:** select a group and click **+ Add LOD** in its properties. Godot makes its own LODs on import.
- **Collision:** **Box** for crates, **Hull** for simple shapes, **Parts** for chairs, arches and L or U shapes.

## Before you export

- Put the pivot where the object is placed from in the game, usually bottom center.
- Sizes are real, a meter in the editor is a meter in the game.
- After changing the model, export again to the same folder and the engine offers a reimport.
