# Materials and a shared library

[Back to overview](../../README.md) | [Česky](../cs/materialy.md)

Materials are in the right panel. To see them fully, switch the view to **Materials (PBR)**. The shaded view shows only the base color.

## Quick start

1. In the Materials panel open **Library**.
2. Click a material, or drag it onto an object.
3. Adjust it in the **In model** tab: color, roughness, surface, layers.

You paint with the Paint tool (`B`). To paint single faces, open the group first with a double-click.

## Layers

A layer is another coat. Its **mask** says where it appears:

| Mask | What it is for |
|---|---|
| Edges | worn edges and corners |
| Cavities, Occlusion | dirt and dust |
| Noise | stains, rust, peeled paint |
| Cracks | cracked paint and wood |
| Direction, Height | dust on top, mud below |

For worn objects, start with a ready material from **Painted wood** or **Painted metal**. It looks best on rounded edges, so use Bevel first.

For a layer with cracks, turn on **Clip to below** to show it only where the layer below it is.

## Low-poly palette

**+ Palette** makes one small texture of color swatches. Click a swatch and paint faces. UVs are set for you and a whole game can share one texture.

## Baking

A game does not know layers, it needs textures. Select a group and click **Bake** at the bottom of the panel. You get color, ORM, normal and height maps. [Game export](game-export.md) can do it for you too.

The model needs UVs for this: **UV editor → Unwrap (Smart)**, then **Pack**. Details such as rivets can be baked from a detailed model into a simple one.

## Light

The **Light** section offers a studio, sun, sunset and your own `.hdr` panorama. It changes only the preview, not the model.

## Sharing with colleagues

- **One material:** **Export…** saves an `.iskmat` file with its textures. A colleague drags it into the window.
- **A shared library:** in **My library** click **Folder…** and pick a folder on OneDrive, Dropbox, a network drive or in git. Everyone who picks the same folder sees the same materials. Add to it with **Save to library**.
