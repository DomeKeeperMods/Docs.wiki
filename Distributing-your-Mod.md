To bring your mod into the hands of players there are a couple of steps you have to follow.

## Legal
⚠️ Make sure to read the TOS/Mod Policy carefully before publishing mods. ⚠️

[You can find them here](https://github.com/DomeKeeperMods/Docs/wiki/Legal)

## Code
We already put those in the very beginning, but it's a good time to remind you again on how to handle the games code and assets.

[Read about it here](https://github.com/DomeKeeperMods/Docs/wiki/Getting-Started#-rules)

## Zipping your mod
Before we can upload the mod to the Steam Workshop, we have to create a zip file with its contents.
There is a good guide on what belongs in the zip and in which structure over at the [Mod Loader docs](https://github.com/GodotModding/godot-mod-loader/wiki/Mod-Structure#zips)

The content of your zip file should look like this:
```
Author-ModName-VersionNumber.zip
├───.import
└───mods-unpacked
    └───Author-ModName
        ├───mod_main.gd
        └───manifest.json
```
If you have more folders like `extensions`, `overwrites`, scripts or assets. They must also be included in the zip.

Also make sure that you only add files in `.import` that were **created by your mod**. That means that if you use images or sounds that are already in the vanilla game, you must NOT include those files in your mod.

More about this can be read [here](https://github.com/GodotModding/godot-mod-loader/wiki/Mod-Structure#import).

In our example, we have **three new image files for our mod**:
- drillbertsleepindicator_awake.png
- drillbertsleepindicator_sleeping.png
- drillbertsleepindicator_sleeping_zzz.png

By searching the `.import` folder of the project by the prefix we used for those files, it's easy to find the three `.stex` files that we need to add to the `.import` folder in the zip file.

If you want to have a look at how a finished zip file for a mod should look before upload, check out the zip files provided in the [releases section](https://github.com/DomeKeeperMods/Docs-ExampleMod-DrillbertSleepIndicator/releases) of the example mod.

## Preparing the images
When uploading a Mod to Steam Workshop, you will need at least one image as the cover. This image should be a 512x512 pixel PNG file.

## Uploading the Mod zip to Steam Workshop.
To upload your mod, you need to switch your game to the modding branch in your Steam Library.

Right Click on "Dome Keeper" in your Steam Library and select `Properties`.
In the "Betas" section, select "modding" in the dropdown.

Your game will need to change some files, this can take a couple of seconds.

Next, you have to start your game and a new popup will come up:

![wiki_upload_1](https://github.com/DomeKeeperMods/Docs/assets/9423774/aad61414-ff62-4ed4-a635-db2ba369b650)

Select "Launch Game Editor" and press "Play".

![wiki_upload_2](https://github.com/DomeKeeperMods/Docs/assets/9423774/d166f6a2-75de-436e-849b-ada64e83fd7e)

The Mod Uploader will open and you need to:
- Select the mods zip file
- Select the mods preview image
- Read and Accept the EULA

And finally, press Upload 🎉

Your mod will upload to the Steam Workshop and after getting the message "Item successfully uploaded" in the mini console, you can close the Mod Uploader.

## Edit your Mod
Before your mod will appear in the Workshop, you need to set it to visible.

To edit your Mod description, name and change the visibility, you need to visit the [Workshop page of Dome Keeper](https://steamcommunity.com/app/1637320/workshop/) and click on   "Your Files" > "Files you've posted".

![wiki_upload_3](https://github.com/DomeKeeperMods/Docs/assets/9423774/e340c9bb-821d-4f07-b710-c2104b83127a)

You can edit your mods on the following page.

![wiki_upload_4](https://github.com/DomeKeeperMods/Docs/assets/9423774/6c1c04fb-0baa-4753-a4f0-c1cdd46c1b92)

🚨 **Important:** To make your mod appear in public, you need to set this to public!

## Update your Mod
To re-upload your zip, eg. if you want to update it, just follow the above steps and enter your **workshop item ID** in the Mod Uploader.

To find your item ID, visit the store page of your mod. The number after ?id= is your item ID.
For our example, this is the URL:
`https://steamcommunity.com/sharedfiles/filedetails/?id=2996273695`
The item ID would be:
`2996273695`

## Finalize
After you finished uploading your mod, editing the title and description and setting it to public, we recommend giving your mod one last try.
Press the `Subscribe` button, start the game and enjoy your mod!

And of course, let us know and [join the community](https://github.com/DomeKeeperMods/Docs/wiki/Community-and-Feedback)!