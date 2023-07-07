## Code / Naming conventions
Dome Keeper's source code differes from the [GDScript Style Guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html) in a few key aspects-

- Use **camelCase** (lower-case beginning) instead of snake_case for non-virtual functions (unlockGadget instead of unlock_gadget)
- Some signals use camelCase, some use snake_case. Choose your style on related precedent for your use case, or use snake_case if you're unsure
For everything else, use the GDScript Style Guide.

## Project Setup for a Mod
After decompiling the project there are different ways of using it to develop your mods.

### Recommendation: Symbolic Links
An easy way to manage development and version control of multiple mods is to use symbolic links to link your mods directory in your decompiled project directory.

For Windows there is even an [easy-to-use shell extension](https://schinagl.priv.at/nt/hardlinkshellext/linkshellextension.html) that helps you to setup such links. Of course you can also use the commandline tool and the `mklink` command to do so.

**A good setup is the following:**
1. Create a `mods-unpacked` folder in a good place *outside* of your Godot project.
2. Create a symbolic link for each of the mods that you want to work on in this `mods-unpacked` folder.
3. Link this `mods-unpacked` folder to the Godot project.

**Why such a complicated setup?**
- You can easily version control each mod individually.
- Test and work on them easily inside the Godot project.
- Remove or add mods very easily in development.
- You can update the project with a new version without having to setup the whole mods-unpacked again.

## Extend before Overwrite
Always try to extend scripts and resources instead of overwriting vanilla resources.
Other mods could stop working if you overwrite key scripts or vanilla game code could stop working if the base game is updated at the place that your mod overwrites.

For scripts, you can easily extend functions and still call the original function with using a super call:
```GDScript
extends "res://stages/level/LevelStage.gd"

func landDome():
   .landDome()
   # do additional mod stuff
```

For scenes, it's better to "extend" the scene by adding new child nodes to it with the things you need or eg. hide original nodes.

### Only use extensions and overwrites while you need them
For some use cases, your mod can just use it's overrides as soon as it is initialized, eg. for icons.
Other elements may only be needed at certain times. A good example would be a new game mode.

Adding a game mode can eventually make it neccessary to overwrite and extend a lot of the core systems of Dome Keeper.
If you want to make a minimum impact on the base game, only load your extensions and overrides when they are needed. Using a game mode as an example, you could do so when the game is started in your modded game mode.

## Translations in Spreadsheet
If your mod only uses a few [translations](https://github.com/DomeKeeperMods/Docs/wiki/Translations) it can be fine to just keep the `translations.csv` file and work in there.

But as a project grows, oftentimes there are more and more texts added and eventually you will even add more languages.
Keeping your translation in a spreadsheet, eventually even in a "cloud storage" provider - eg. Google Sheets, can make it much easier for you or your team to keep track and add new translations.

Exporting to csv format is something that most spreadsheet tools support.