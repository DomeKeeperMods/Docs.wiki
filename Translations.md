## Table of Contents

- [Introduction](#intro)
- [Preparing a Translations.csv File](#preparing-csv)
- [Adding Text Translations](#text-translations)
- [Integrating Your Mod's Translations into the Game](#integrating-translations)
- [Utilizing Translations](#utilizing-translations)

---

# <a name="intro"></a>Introduction

ModLoader provides an API function for adding custom translations to your mod. If your mod contains any text content, we strongly advise adding a translation file.

The process for adding translations to your mod aligns closely with [how translations function in Godot](https://docs.godotengine.org/en/3.6/tutorials/assets_pipeline/importing_translations.html), with a bit of additional work.

# <a name="preparing-csv"></a>Preparing a Translations.csv File

In your mod's folder (`res://mods-unpacked/Your-Mod/`), create a new folder labeled `translations`. In this folder, create a new, blank text file named `yourmodname_text.csv` (though you can choose a different name if you prefer).

The first line of this file must contain:

`keys,en`

If you wish to include additional languages, append their country codes to this line.

`keys,en,de`

# <a name="text-translations"></a>Adding Text Translations

Most of Dome Keeper's texts are generated through scripts. When creating a mod, you'll likely encounter UI elements that feature your mod's name/ID along with some supplementary text.

For example, `upgrades.hydralauncherdamage1.title` or `upgrades.hydralauncherdamage1.desc`. These texts are automatically resolved if a matching translation key is available.

To resolve these example keys, your csv file should look like this:

```
keys,en,de
upgrades.hydralauncherdamage1.title,Missile Damage 1,Raketenschaden 1
upgrades.hydralauncherdamage1.desc,Increases the Damage of each Missile.,Erhöht den Schaden jeder Rakete.
```

| keys | en | de |
| --- | --- | --- |
| `upgrades.hydralauncherdamage1.title` | Missile Damage 1 | Raketenschaden 1 |
| `upgrades.hydralauncherdamage1.desc` | Increases the Damage of each Missile. | Erhöht den Schaden jeder Rakete. |

The translation csv file is automatically imported by Godot in the editor and will subsequently add a file for each language in your `translations` folder.

# <a name="integrating-translations"></a>Integrating Your Mod's Translations into the Game

To incorporate these translations into the game, they must be added via the ModLoader API. This should occur in the mod's `_init()` function in your `mod_main.gd` script.

`ModLoaderMod.add_translation("res://mods-unpacked/Author-Modname/translations/yourmodname_text.en.translation")`

# <a name="utilizing-translations"></a>Utilizing Translations

💡 UI elements such as Labels and Buttons will **automatically resolve translations** when the corresponding `key` is used.

Alternatively, you can call `tr(keyName:String)` to obtain the resolved text for the currently selected language.

**❗ Example:**

```GDScript
var key = "upgrades.hydralauncherdamage1.title"
prints("Translation for key:", key, "->", tr(key))
# prints: "Translation for key: upgrades.hydralauncherdamage1.title -> Increases the Damage of each Missile.
```