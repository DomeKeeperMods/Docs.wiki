## Table of Contents
- [Introduction](#intro)
- [Adding a New Script](#add-script)
- [Extending the Vanilla Script](#extend-script)
- [First Test Run](#test)
- [Next Steps](#next)

---

# Introduction <a name="intro"></a>
Once you know which script and which part of the script you want to modify, the next step is to create a new script in your mod to extend or modify the behavior of the vanilla script.

# Adding a New Script <a name="add-script"></a>
The initial step involves creating a new script. We recommend replicating the original project's folder structure when doing so. While not technically necessary, it's good practice and makes working on more complicated mods much easier.

Let's create the new script and the necessary folders. We first need to add the `extensions > content > gadgets > drillbot` folders.

![wiki_extending_code_1](https://github.com/DomeKeeperMods/Docs/assets/9423774/d98716d5-cbcc-4993-97e5-de5499cc5621)

After this, right-click on the `drillbot` folder and click `New Script`. Let's name this script `Drillbot.gd`.

# Extending the Vanilla Script <a name="extend-script"></a>
You can extend a vanilla script in two ways; either with [Script Hooks](https://wiki.godotmodding.com/guides/modding/script_hooks/) or with [Script Extensions](https://wiki.godotmodding.com/guides/modding/script_extensions/). Generally the latter is the better approach, but it's not possible to extend scripts that have a global class name.

As the vanilla `Drillbot.gd` has a global class name, we can not extend the script but add hooks for it's functions that get called whenever the base function is called. You can add as many hooks to a function as you like. They get called one after another.

Any class that shall contain script hooks need to extend `Object`, so the **first line** in our new **modded** `Drillbot.gd` should read as follows:
```GDscript
extends Object
```

To add functionality to our script, we need to add the functions we want to hook onto. The funktions need to take in the `chain: ModLoaderHookChain` parameter, followed by all the same parameters the base function receives. Also the functions should always call `chain.execute_next()` for all hooked scripts to work.
We aim to add hooks for `goToSleep()` and `wakeUp()`, which are relevant to our mod:

```GDscript
extends Object

func goToSleep(chain: ModLoaderHookChain):
	print("Drillbert goes ZzZ...")
        chain.execute_next()

func wakeUp(chain: ModLoaderHookChain):
	print("Good morning Drillbert!")
        chain.execute_next()
```

Before we can test it in the game, we need to inform ModLoader that we have a file requiring extension. Hooks can either be registered one by one or a whole file can be registered at once. For the latter it is important, that the functions in the file match the vanilla function names. We can accomplish this by modifying some code in our `mod_main.gd`:

```GDscript
extends Node

const MYMODNAME_MOD_DIR = "Raffa-DrillbertSleepIndicator/"
const MYMODNAME_LOG = "Raffa-DrillbertSleepIndicator"

var dir = ""
var ext_dir = ""

func _init():
	ModLoaderLog.info("Init", MYMODNAME_LOG)
	dir = ModLoaderMod.get_unpacked_dir() + MYMODNAME_MOD_DIR
	ext_dir = dir + "extensions/"
	
	# Add hooks
	ModLoaderMod.install_script_hooks("res://content/gadgets/drillbot/Drillbot.gd", ext_dir + "content/gadgets/drillbot/Drillbot.gd")
```

# First Test Run <a name="test"></a>
💡 **Tip:** Testing your mod in Dev Mode will save you a lot of time. [Read more about it here](https://github.com/DomeKeeperMods/Docs/wiki/Testing-your-Mod).

Unfortunately our newly added hooks do not work out of the box in the editor. To work around this issue, you can use the [mod tool file system context menu](https://wiki.godotmodding.com/guides/modding/tools/mod_tool/#file-system-context-menu) and convert the vanilla file once. Afterward you will be able to test mod hooks as if there were no differences.

⚠️  **Note:** Currently the Mod Loader Mod Development Tool is not included in the current engine build. We will add it in our next release

Now, the original methods will be invoked by the game, following our new code. Excellent! We're all set to add a new HUD element.

## Next Step <a name="next"></a>
✨ With your mod all set up, proceed to the [next step: Adding HUD Elements](https://github.com/DomeKeeperMods/Docs/wiki/Adding-HUD-Elements).
