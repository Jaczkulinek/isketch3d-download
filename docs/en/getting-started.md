# Getting started

[Back to overview](../../README.md) | [Česky](../cs/zaciname.md)

## First start

The welcome window offers a template (game asset, low-poly, buildings), recent files and ready examples. For a first look, open the example **Crate with a layered PBR material**.

## Moving around

| Mouse | What it does |
|---|---|
| Middle button and drag | orbits the view |
| Shift + middle button | pans the view |
| Wheel | zooms to the cursor |

`Shift+Z` shows the whole scene. Front, top and other views are in the toolbar and on the axis gizmo in the corner.

## Your first crate

1. Press `R` (Rectangle), click the origin and drag. Type `600;400` and Enter.
2. Press `P` (Push/Pull), click the face and drag up. Type `400` and Enter.
3. Press Space for Select, triple-click the solid and press `G`. This makes a group, a separate asset.
4. Choose **Edit → Select Sharp Edges (for Bevel)**, take the Bevel tool, drag, type a width and press Enter.
5. `Ctrl+S` saves the `.isk3d` file.

Type a dimension any time while using a tool, with no need to click anywhere. `120cm` or `1.2m` work too. A value typed right after finishing still adjusts the operation.

## Basic shortcuts

| Tool | Key | Tool | Key |
|---|---|---|---|
| Select | Space | Push/Pull | `P` |
| Line | `L` | Move | `M` |
| Rectangle | `R` | Rotate | `Q` |
| Circle | `C` | Scale | `S` |
| Arc | `A` | Eraser | `E` |
| Offset | `F` | Tape / Dimension | `T` / `D` |
| Group | `G` | Paint | `B` |

See and change all of them in **View → Keyboard Shortcuts…**

## Importing a model

Drag a `.fbx`, `.glb`, `.obj` or `.stl` file into the window, or choose **File → Import (fbx, glb, obj, stl)…**

FBX and glTF come in with their parts, UVs, materials and textures. Keep the texture images in the same folder as the model or in a `textures` subfolder. If one is missing, the app names it. Skeletons and animation are not imported. OBJ also brings UVs, materials and textures; keep its `.mtl` file next to it. From STL only the shape is imported.

## Good to know

- **A group** keeps a shape together. Anything outside a group merges with its surroundings. Double-click opens a group, `Esc` closes it.
- **Snapping:** the cursor catches end points, midpoints and edges. Arrow keys lock an axis (→ X, ← Y, ↑ Z).
- **Ctrl** with Move or Rotate makes a copy. Then `x5` makes five copies in a row.
- **A blue-gray face** is a back face. Flip it with right-click → Reverse Faces.
- `Ctrl+Z` undoes everything, including the work of the AI.

Next: [Materials](materials.md) | [Game export](game-export.md) | [AI in the app](ai.md)
