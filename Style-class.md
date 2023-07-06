Dome Keeper uses a system to replace colors on sprites, effects, particles and UI elements with palettes. It is managed in the `Style` autoload / class and is a very important class to understand if you want to create mods.

Each world has different palettes that are responsible for the final look of the game and which colors are used for which elements.

![palette_recolor_icon_to_color](https://github.com/DomeKeeperMods/Docs/assets/9423774/d2377950-e569-4795-a7c4-03f12cb78131)

## How color swapping works
To get a deep understanding how the color swapping works, head over the the more theoretical [page over here](https://github.com/DomeKeeperMods/Docs/wiki/Palette-Swap).

## How to use
To initialize a visual element in the Style singleton, use:
```GDScript
Style.init($Node)
```
$Node is a node reference, e.g. `$Sprite` or `self`. When a node is initialized using this function, it will also initialize **all of its children nodes recursively**.

You will notice this function call is used extensively in Dome Keeper's code base.