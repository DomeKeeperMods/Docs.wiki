<a name="l10n-error"></a>

# A few common errors with simple workarounds

Also see: [known issues](Known-Issues.md)

## Localization Error Messages
After running `FixCsv.tscn`, you will still intermittently receive the error message `Error importing CSV translation: 'description' is not a valid locale.`. This is because the description file is a template file used for new languages. To fix this, select `localization.csv` in the file explorer, and reimport it as a file. (This will require an editor restart.)

![grafik](https://github.com/DomeKeeperMods/Docs/assets/69637995/d0e54a2f-7868-4db4-af99-3d1bb729de12)

<a name="steam-not-launching"></a>
## Mod doesn't launch from Steam
If you've successfully [uploaded your mod to Steam](https://github.com/DomeKeeperMods/Docs/wiki/Distributing-your-Mod#uploading-your-mod-to-steam-workshop) but still cannot access it in-game, there are two probable and potential causes:
1. You didn't include the `mods-unpacked` root folder in the zip.
1. (If you have assets/images), you didn't include the `.import` folder next to it? Remember to _only_ include your own assets in it, as outlined [here](https://github.com/DomeKeeperMods/Docs/wiki/Distributing-your-Mod#zipping-your-mod).

For quicker iterating, you can also test the mod locally after it has been zipped, as outlined [here](https://github.com/DomeKeeperMods/Docs/wiki/Testing-your-Mod#testing-your-mod-in-steam).

If you've made sure that the mod is set up correctly, there is another cause for the issue. If you're stuck, feel free to reach out to the modding community in the `#modding` channel on our [Discord](https://discord.gg/AxYpX7AaFP).

## Editor Crashes on Mac

Please downlo
