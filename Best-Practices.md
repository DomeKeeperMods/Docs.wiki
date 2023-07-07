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

This way, you can easily version control each mod individually and also test them and work on them easily inside or outside Godot.

## Extend before Overwrite

## Code conventions

## Translations in Spreadsheet