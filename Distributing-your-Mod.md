## Table of Contents

- [Introduction](#anchor-intro)
- [Legal Considerations](#anchor-legal)
- [Zipping Your Mod](#anchor-zip)
- [Preparing Images](#anchor-images)
- [Uploading Your Mod to Steam Workshop](#anchor-upload)
- [Editing Your Mod](#anchor-edit)
- [Updating Your Mod](#anchor-update)
- [Final Steps](#anchor-finalize)

---

<a name="anchor-intro"></a>

# Introduction

To ensure your mod is successfully delivered to players, there are several steps you need to complete.

<a name="anchor-legal"></a>

# Legal Considerations

⚠️ Be sure to thoroughly review the TOS/Mod Policy before publishing your mods.

[You can find them here](https://github.com/DomeKeeperMods/Docs/wiki/Legal)

⚠️ Though we mentioned this at the outset, it's worth reminding you again about the correct handling of the game's code and assets.

[You can read about it here](https://github.com/DomeKeeperMods/Docs/wiki/Getting-Started#-rules)

<a name="anchor-zip"></a>

# Zipping Your Mod

Before uploading your mod to the Steam Workshop, it's essential to create a zip file containing its content. You'll find a comprehensive guide detailing what should be included in the zip file and its structure at the [Mod Loader docs](https://wiki.godotmodding.com/guides/modding/mod_structure/#zips).

⚠️ It is highly recommended to use the [Godot Mod Tool](https://github.com/GodotModding/godot-mod-tool/tree/4.x) which does the zipping with the `.godot/imported/` files just for you. It also adds an interface to modify your manifest.json.
The Mod Tool is included in the project files since Dome Keeper 4.2.1, you can enable it in the top menu bar -> Project -> Project settings -> Tab: Plugins. A new main screen will appear in the top center of the Godot window, next to the 2D and 3D views where you can access it and export your mod.

The content of your zip file should resemble the following structure:

```
Author-ModName-VersionNumber.zip/
├── .godot/
│   └── imported/
└── mods-unpacked/
    └── Author-ModName/
        ├── mod_main.gd
        └── manifest.json
```

If your mod includes additional folders like `extensions`, `overwrites`, scripts, or assets, ensure they're also incorporated in the zip.

Please only include files in `.godot/imported/` that your mod has **specifically created**. If you're using images or sounds already present in the base game, do NOT include these files in your mod.

You can find more information [here](https://wiki.godotmodding.com/guides/modding/mod_structure/#the-import-folder).

In our demonstration, we have **three new image files for our mod**:

- drillbertsleepindicator_awake.png
- drillbertsleepindicator_sleeping.png
- drillbertsleepindicator_sleeping_zzz.png

By searching the project's `.godot/imported/` folder using these files' prefixes, you can easily locate the three `.stex` files that need to be added to the `.godot/imported/` folder in the zip file.

If you'd like to see an example of a completed zip file for a mod before uploading, check out the zip files provided in the [releases section](https://github.com/DomeKeeperMods/Docs-ExampleMod-DrillbertSleepIndicator/releases) of the example mod.

<a name="anchor-images"></a>

# Preparing Images

When uploading a mod to the Steam Workshop, you'll need at least one image to serve as the cover. This image should be a 512x512 pixel PNG file.

<a name="anchor-upload"></a>

# Uploading Your Mod to Steam Workshop

To upload your mod, find the `ModUploader.tscn` scene inside the game files, open it and run the scene alone by using 
the "Run Current Scene" button in the top right.

![uploader_run.png](img/uploader_run.png)

The Mod Uploader will open. You need to:

- Select the mod's zip file
- Select the mod's preview image (512 x 512px png or jpg)
- Read and accept the Steam EULA if you are redirected
- _Paste your workshop item ID if you're updating a mod you already created before_

Finally, press Upload 🎉

Once you see the message "Item successfully uploaded" in the mini console, you can close the Mod Uploader.

![uploader.png](img/uploader.png)

<a name="anchor-edit"></a>

# Editing Your Mod

Before your mod appears in the Workshop, you must set it to visible.

To edit your mod's description, name, and visibility settings, visit the [Workshop page of Dome Keeper](https://steamcommunity.com/app/1637320/workshop/) and click on "Your Files" > "Files you've posted".

![wiki_upload_3](https://github.com/DomeKeeperMods/Docs/assets/9423774/e340c9bb-821d-4f07-b710-c2104b83127a)

You can make changes to your mods on the following page.

![wiki_upload_4](https://github.com/DomeKeeperMods/Docs/assets/9423774/6c1c04fb-0baa-4753-a4f0-c1cdd46c1b92)

🚨 **Important:** Set this to public to make your mod visible to the public!

<a name="anchor-update"></a>

# Updating Your Mod

To re-upload your zip file, for example, if you need to update it, follow the previous steps and enter your **workshop item ID** in the Mod Uploader.

To locate your item ID, visit your mod's store page. The number following ?id= is your item ID.
For instance, if this is the URL:
`https://steamcommunity.com/sharedfiles/filedetails/?id=2996273695`
The item ID would be:
`2996273695`

<a name="anchor-finalize"></a>

# Final Steps

After you've finished uploading your mod, editing the title and description, and setting it to public, we recommend you test your mod one last time. Click the `Subscribe` button, start the game, and enjoy your mod!

And of course, we'd love to hear from you! [Join the community](https://github.com/DomeKeeperMods/Docs/wiki/Community-and-Feedback) and let us know how it goes!
