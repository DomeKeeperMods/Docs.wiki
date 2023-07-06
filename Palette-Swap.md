In big parts of Dome Keeper, images will be recolored to a certain color palette to fit the overall design of the world and bring more variation to the player.

When looking at art assets in the project you will notice that the colors look very weird.

As a mod developer this is something to keep in mind when creating new art assets.

## Palette Swap
Dome Keeper uses a custom solution to remap colors to another palette based on a pixels red and blue values.
We have different shaders, scripts and systems in place to take care of this.

### How does it work
Let's take a look at the following image - it will be confusing at first, but we will walk through it!

![palette_template](https://github.com/DomeKeeperMods/Docs/assets/9423774/02ad19f1-558c-440b-ab4f-a0c4d50282e1)

This explains how index colors are remapped to "normal" colors with two palettes as an example.

💡 **The 🔵 BLUE value of a pixel tells the palette swap which ROW to use.**

💡 **The 🔴 RED value of a pixel tells the palette swap which COLOR / COLUMN to use.**

There are different ways how the game handles this remapping, but what is important is to understand what is going on in a general sense. As you can see in the palette template, there are different rows of palette types. 

**Looking at one of these rows individually makes it easier to understand what is going on:**

![wiki_palette_1](https://github.com/DomeKeeperMods/Docs/assets/9423774/17f6e936-f356-45eb-b064-a12a0dd489f1)

This is the row that the Keeper is using in the game. It will be used the pixel has a blue value of `40 (0-255)`.

Each of these rows are referencing one complete palette.

The red value of the pixel will then determine which color is used.

![wiki_palette_2](https://github.com/DomeKeeperMods/Docs/assets/9423774/e3073d50-1b07-4b7a-8f57-774eab8a7b40)

The `Style` system will then take care to recolor the index color to the colors of the currently used in-game palette:

![palette_recolor_icon_to_color](https://github.com/DomeKeeperMods/Docs/assets/9423774/a74f1946-9f14-40b2-a237-ddeefc7ad161)

## How to prepare Sprites for the Swap
The easiest way is to use our [Palette Recolor tool](https://github.com/DomeKeeperMods/Docs/wiki/Palette-Recolor). All you have to know is which **palette row** you need to use.

If you are uncertain about the palette row and you plan on modding eg. a Dome, it's easiest to look into the colors of a vanilla sprite and use a color picker to check for the blue value of the pixels:

![wiki_palette_3](https://github.com/DomeKeeperMods/Docs/assets/9423774/698b0c63-62ea-44f1-bdb4-0f9bd84f5119)

## How to use it for my mod
Swapping colors is straightforward for most applications. The `Style` class / singleton takes care for 99% of the use cases. [Head over to it's wiki page](https://github.com/DomeKeeperMods/Docs/wiki/Style-class) to read a more practical documentation!