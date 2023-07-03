# Getting Started as a Mod Developer

## Prerequisites
- Own Dome Keeper on Steam.
- Download [GodotSteam 3.5.1](https://github.com/CoaguCo-Industries/GodotSteam/releases/tag/g351-s155-gs3184).
- Download the latest version of [GDRETools](https://github.com/bruvzg/gdsdecomp/releases) in the releases section of their GitHub repo.
- Read through the [Guide for Players](https://github.com/DomeKeeperMods/Docs/wiki/For-Players) to understand how mods are used.

## Decompiling and Running
**Dome Keeper** is developed in [GodotSteam](https://godotsteam.com/), an forked version of the Godot Engine that supports the Steam API. If you use the regular Godot Engine, it lacks the neccessary tools for interfacing with Steam. Trying to run the game from the regular Godot Engine build produces an Error message.

Decompile the game from your install location (`...\Steam\steamapps\common\Dome Keeper`) using **GDRETools **by selecting `RE Tools > Recover Project`. After decompilation, launch the Godot Engine and import the decompiled game to start developing a mod.

## ⚠ Rules

⚠ **You are allowed to use the decompiled project for developing your mods if you follow the following rules** ⚠

❌ Do not distribute Dome Keeper in binary or in decompiled form - this includes the pck!

❌ When using version control (GitHub, GitLab, etc.), use a private repository or only add your modded files to it (or create a fitting .gitignore file).

❌ Do not use Dome Keeper source code and/or assets for anything other than creating Dome Keeper mods.

❌ Do not distribute versions of Dome Keeper built for other platforms (homebrew, mobile, etc.)

❌ Do not implement malware in your mods.
