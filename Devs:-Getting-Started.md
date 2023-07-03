# Getting Started as a Mod Developer

## Prerequisites
- Own Dome Keeper on Steam.
- Download [GodotSteam 3.5.1](https://github.com/CoaguCo-Industries/GodotSteam/releases/tag/g351-s155-gs3184).
- Download the latest version of [GDRETools](https://github.com/bruvzg/gdsdecomp/releases) in the releases section of their GitHub repo.
- Read through the [Guide for Players](https://github.com/DomeKeeperMods/Docs/wiki/For-Players) to understand how mods are used.

***

## ⚠ Rules

⚠ **You are allowed to use the decompiled project for developing your mods if you follow the following rules** ⚠

❌ Do not distribute Dome Keeper in binary or in decompiled form - this includes the pck!

❌ When using version control (GitHub, GitLab, etc.), use a private repository or only add your modded files to it (or create a fitting .gitignore file).

❌ Do not use Dome Keeper source code and/or assets for anything other than creating Dome Keeper mods.

❌ Do not distribute versions of Dome Keeper built for other platforms (homebrew, mobile, etc.)

❌ Do not implement malware in your mods.


***


## Decompiling using GDRETools

The first step is to decompile the game using [GDRETools](https://github.com/bruvzg/gdsdecomp/releases).
1. Start **GDRETools**
2. Select `RE Tools > Recover Project`.

![wiki_decompile_1](https://github.com/DomeKeeperMods/Docs/assets/9423774/1bf116e6-db37-4b4e-98e4-20b5747da8d4)

3. Find the Dome Keeper folder and select the `domekeeper.pck` file (`...\Steam\steamapps\common\Dome Keeper\domekeeper.pck`)
4. After a short loading bar, you will see a PCK Explorer popup. Make sure to have a checkbox checked at `res://`, `Full Recovery` selected and select a destination folder.

![wiki_decompile_2](https://github.com/DomeKeeperMods/Docs/assets/9423774/e8d1509c-d5c1-4fa1-bcb9-06280c6a62f2)

5. After a longer loading bar, the decompilation is completed and you can close GDRETools and the final report.

## Opening the Project in Godot

After decompilation, launch the Godot Engine and import the decompiled game to start developing a mod.

### Godot Engine and GodotSteam
**Dome Keeper** is developed in [GodotSteam](https://godotsteam.com/), an forked version of the Godot Engine that supports the Steam API. If you use the regular Godot Engine, it lacks the neccessary tools for interfacing with Steam. Trying to run the game from the regular Godot Engine build produces an Error message.