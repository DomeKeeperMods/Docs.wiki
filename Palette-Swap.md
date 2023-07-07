## Table of Contents
- [Introduction](#introduction)
- [Palette Swap](#palette-swap)
    - [How does it work](#how-does-it-work)
- [Preparing Sprites for the Swap](#prepare-sprites)
- [Using Color Swapping in Your Mod](#using-in-mod)

---

<a name="introduction"></a>
# Introduction

In Dome Keeper, many images are recolored to match a specific color palette. This method fits the overall design of each game world and offers a varied experience to players. 

For mod developers, it's crucial to understand this approach when creating new art assets. You might notice that the colors of art assets in the project may seem strange – this is due to the color palette swapping process.

<a name="palette-swap"></a>
# Palette Swap

Dome Keeper relies on a custom solution to remap colors to another palette based on a pixel's red and blue values. We have various shaders, scripts, and systems to manage this color remapping.

<a name="how-does-it-work"></a>
## How does it work

Let's dive into an image that represents this process. It might initially seem confusing, but we'll walk you through it!

![palette_template](https://github.com/DomeKeeperMods/Docs/assets/9423774/02ad19f1-558c-440b-ab4f-a0c4d50282e1)

The above image explains how index colors are remapped to "normal" colors, using two palettes as examples.

💡 **The 🔵 BLUE value of a pixel indicates the ROW to use in the palette swap.**

💡 **The 🔴 RED value of a pixel specifies the COLOR / COLUMN to use in the palette swap.**

The game handles this remapping in different ways, but what's important is understanding the basic concept. The palette template image showcases various rows of palette types. 

To better understand, let's look at one of these rows:

![wiki_palette_1](https://github.com/DomeKeeperMods/Docs/assets/9423774/17f6e936-f356-45eb-b064-a12a0dd489f1)

This row is used in the game for the Keeper. It comes into play when a pixel has a blue value of `40 (0-255)`.

Each row represents a complete palette. The red value of the pixel determines the color used.

![wiki_palette_2](https://github.com/DomeKeeperMods/Docs/assets/9423774/e3073d50-1b07-4b7a-8f57-774eab8a7b40)

The `Style` system then recolors the index color to the colors of the currently used in-game palette:

![palette_recolor_icon_to_color](https://github.com/DomeKeeperMods/Docs/assets/9423774/a74f1946-9f14-40b2-a237-ddeefc7ad161)

<a name="prepare-sprites"></a>
# Preparing Sprites for the Swap

The simplest way to prepare your sprites for color swapping is to use our [Palette Recolor tool](https://github.com/DomeKeeperMods/Docs/wiki/Palette-Recolor). All you need to know is which **palette row** you should use.

If you're unsure about the palette row and you're modding a Dome, for example, a good method is to analyze the colors of a vanilla sprite and use a color picker to check the blue value of the pixels:

![wiki_palette_3](https://github.com/DomeKeeperMods/Docs/assets/9423774/698b0c63-62ea-44f1-bdb4-0f9bd84f5119)

<a name="using-in-mod"></a>
# Using Color Swapping in Your Mod

Color swapping is generally straightforward. The `Style` class or singleton handles most applications. For more practical documentation, [check out the wiki page for the Style class](https://github.com/DomeKeeperMods/Docs/wiki/Style-class).