# Troubleshooting

[Back to overview](../../README.md) | [Česky](../cs/problemy.md)

## Installing and starting

| Problem | Solution |
|---|---|
| “Windows protected your PC” | The program has no paid certificate. Click **More info → Run anyway**. Download only from [Releases](https://github.com/Jaczkulinek/isketch3d-download/releases). |
| Antivirus deleted the file | New programs without a certificate are sometimes flagged by mistake. Check that it is from Releases and add an exception. |
| The program does not start | Update your graphics driver (NVIDIA, AMD or Intel). DirectX 12 or Vulkan is required. |
| The view stutters | Turn on **Faster view** in the **Light** section. |

## Modeling and materials

| Problem | Solution |
|---|---|
| A face is blue-gray | You see its back. Right-click → Reverse Faces. |
| Bevel cannot go wider | The edges would cross. Use a smaller width or fewer edges. |
| A boolean operation fails | The solid is not closed. **Edit → Solid Inspector…** helps. |
| A material shows only one color | Switch the view to **Materials (PBR)**. |
| A texture is stretched | Turn on the UV checker view and unwrap the UVs again. |

## Export

| Problem | Solution |
|---|---|
| Wear is missing in the engine | Turn on **Bake textures** in Game Export. |
| The surface is too shiny in Unreal | Turn off **sRGB** for the `_ORM` texture. |
| The object is offset in the game | Set the pivot, usually to **Bottom**. |

## AI

| Problem | Solution |
|---|---|
| The assistant is not signed in | Click **Sign in** in the chat and finish in the browser. |
| The program cannot be found | Click `?` in the chat → Manual / advanced. |
| Claude Desktop does not see Isketch3D | Quit it completely, also next to the clock, and start it again. |
| Usage limit reached | It is the limit of your subscription. Wait, or switch to the other assistant. |

## How to report a bug

Open an [Issue](https://github.com/Jaczkulinek/isketch3d-download/issues) and write:

1. what you do and what happens,
2. your Isketch3D version (Help menu) and graphics card,
3. a screenshot.

If the program crashed, add the newest file from **Help → Open Log Folder**. Issues are public, so look through the log first, it may contain names of your folders.
