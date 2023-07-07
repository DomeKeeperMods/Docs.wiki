# Modding Guide: Extending the Vanilla Script

## Table of Contents
1. [Introduction](#intro)
2. [Adding a New Script](#add-script)
3. [Extending the Vanilla Script](#extend-script)
4. [First Test Run](#test)
5. [Next Steps](#next)

## Introduction <a name="intro"></a>
Once you know which script and which part of the script you want to modify, the next step is to create a new script in your mod to extend or modify the behavior of the vanilla script.

## Adding a New Script <a name="add-script"></a>
The initial step involves creating a new script. We recommend replicating the original project's folder structure when doing so. While not technically necessary, it's good practice and makes working on more complicated mods much easier.

Let's create the new script and the necessary folders. We first need to add the `extensions > content > gadgets > drillbot` folders.

![wiki_extending_code_1](https://github.com/DomeKeeperMods/Docs/assets/9423774/d98716d5-cbcc-4993-97e5-de5499cc5621)

After this, right-click on the `drillbot` folder and click `New Script`. Let's name this script `Drillbot.gd`.

## Extending the Vanilla Script <a name="extend-script"></a>
This script will **extend** the vanilla `Drillbot.gd` script.

To instruct Godot that this extension should occur, the **first line** in our new **modded** `Drillbot.gd` should read as follows:
```GDscript
extends "res://content/gadgets/drillbot/Drillbot.gd"
```
You can find the path to the vanilla script by searching for it in the File System, right-clicking, and selecting `Copy Path`:

![wiki_extending_code_2](https://github.com/DomeKeeperMods/Docs/assets/9423774/65a6431e-4473-4c60-92be-2c93cccb5168)

To add functionality to our script, we need to *overwrite* the `goToSleep()` and `wakeUp()` functions, which are relevant to our mod:

```GDscript
extends "res://content/gadgets/drillbot/Drillbot.gd"

func goToSleep():
	print("Drillbert goes ZzZ...")

func wakeUp():
	print("Good morning Drillbert!")
```

Before we can test it in the game, we need to inform ModLoader that we have a file requiring extension. We can accomplish this by modifying some code in our `mod_main.gd`:

```GDscript
extends Node

const MYMODNAME_MOD_DIR = "Raffa-DrillbertSleepIndicator/"
const MYMODNAME_LOG = "Raffa-DrillbertSleepIndicator"

var dir = ""
var ext_dir = ""

func _init(modLoader = ModLoader):
	ModLoaderLog.info("Init", MYMODNAME_LOG)
	dir = ModLoaderMod.get_unpacked_dir() + MYMODNAME_MOD_DIR
	ext_dir = dir + "extensions/"
	
	# Add extensions
	ModLoaderMod.install_script_extension(ext_dir + "content/gadgets/drillbot/Drillbot.gd")
```

## First Test Run <a name="test"></a>
💡 **Tip:** Testing your mod in Dev Mode will save you a lot of time. [Read more about it here](https://github.com/DomeKeeperMods/Docs/wiki/Testing-your-Mod).

Upon testing it in the game, the command will print in the bottom center `Output` tab whenever Drillbert goes to sleep. But you'll also notice that Drillbert doesn't actually go to sleep because we **overwrote** the original functions from the vanilla script.

To execute the original code from the extended script, we need to call the original methods. To do this, add a super call to the original methods with a prefixed dot.

```GDScript
func goToSleep():
	.goToSleep()
	print("Drillbert goes ZzZ...")

func wakeUp():
	.wakeUp()
	print("Good morning Drillbert!")
```

Now, the original methods will be invoked by the game, following our new code. Excellent! We're all set to add a new HUD element.

## Next Step <a name="next"></a>
✨ With your mod all set up, proceed to the [next step: Adding HUD Elements](https://github.com/DomeKeeperMods/Docs/wiki/Adding-HUD-Elements).
