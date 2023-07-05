## Modding Intro and Rules

**Welcome, Mod Developer!**

Your creativity adds a vibrant dimension to Dome Keeper. By decompiling the game and using it to develop a mod, you are agreeing to our [Modding End User License Agreement (EULA)](https://github.com/DomeKeeperMods/Docs/tree/main/Dome%20Keeper%20UGC) and the following guidelines. Let's cultivate a thriving and safe modding community together.

⚠ **You are allowed to use the decompiled project for developing your mods if you accept the following rules** ⚠

❗ The distribution of Dome Keeper in its binary or decompiled forms, including the pck, is prohibited.

❗ When using version control systems (like GitHub, GitLab, etc.), you are required to use a private repository or add only your modded files. Utilize an appropriate .gitignore file to assist with this.

❗ The Dome Keeper source code and/or assets are to be used exclusively for creating mods for Dome Keeper.

❗ Creation of Dome Keeper versions for other platforms, such as homebrew, mobile, etc., is not allowed.

❗ Your mods should be free from any form of malware, hacks, or advertisements.

❗ While we encourage creativity, remember that mods must not be commercialized or used for financial gain. However, you are allowed to accept donations for your time through platforms like Patreon, or through sponsorships.

❗ If you do not want to aggree to our [Modding End User License Agreement (EULA)](https://github.com/DomeKeeperMods/Docs/tree/main/Dome%20Keeper%20UGC) or the guidelines above, decompiling or modding Dome Keeper is now allowed.

By adhering to these guidelines, we can ensure a respectful and enjoyable modding experience for all Dome Keeper fans.

Thank you, and happy modding!


***

## Prerequisites
- Own Dome Keeper on Steam.
- Download [GodotSteam 3.5.1](https://github.com/CoaguCo-Industries/GodotSteam/releases/tag/g351-s155-gs3184).
- Download the latest version of [GDRETools](https://github.com/bruvzg/gdsdecomp/releases) in the releases section of their GitHub repo.
- Read through the [Guide for Players](https://github.com/DomeKeeperMods/Docs/wiki/For-Players) to understand how mods are used.

## 🔧 Decompiling using GDRETools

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
**🚨 Important:** Dome Keeper is developed in [GodotSteam](https://godotsteam.com/), an forked version of the Godot Engine that supports the Steam API. If you use the regular Godot Engine, it lacks the neccessary tools for interfacing with Steam. Trying to run the game from the regular Godot Engine build produces an Error message.

To open your freshly decompiled project, open GodotSteam and click `Import`.

![wiki_open_project_1](https://github.com/DomeKeeperMods/Docs/assets/9423774/e9ce7af6-5dce-4ec2-99a9-74bca7b5e374)

Next, find the `project.godot` file in the destination folder where you decompiled the pck file to. Click `Open` and `Import & Edit`.

![wiki_open_project_2](https://github.com/DomeKeeperMods/Docs/assets/9423774/87cbc56f-eab3-48ed-b4c1-bf631bd6208f)

The project will open now. On the first time, **this can take a little while**.

## Starting the Game

When the project is opened in Godot, you can run the project at any time by clicking the arrow in the top right corner.

![wiki_open_project_3](https://github.com/DomeKeeperMods/Docs/assets/9423774/1ce088ed-005e-4584-9a42-732eae0018f5)

Alternatively you can press `F5` to run the project.

## Translation Server fix

There can be issues with the projects translation files after decompilation, you will notice it by errors in the console or when the game has text that looks like this:

![wiki_open_project_4](https://github.com/DomeKeeperMods/Docs/assets/9423774/adc907ac-ec35-4fbf-84d4-afd04f03ad3d)

To fix this, find the `FixCsv.tscn` file in Godot's File System (by default it is located in the lower right of the Godot Engine window).

![wiki_fix_translation_1](https://github.com/DomeKeeperMods/Docs/assets/9423774/51b2baa4-cd09-43d4-b723-a8b48cf20b1c)

Open the scene by double clicking and run it by either clicking the `Play Scene` button in the top right or by pressing `F6`.

![wiki_fix_translation_2](https://github.com/DomeKeeperMods/Docs/assets/9423774/90e32847-fd74-4a7c-84cd-a78b0d5b5095)

After a short while, everything should be done and the translations are fixed.

**✨ Next Step: [Your first Mod](https://github.com/DomeKeeperMods/Docs/wiki/Your-first-Mod)**