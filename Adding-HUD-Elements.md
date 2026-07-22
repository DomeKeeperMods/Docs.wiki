## Table of Contents
- [Introduction](#introduction)
- [Creating a New HUD Element](#creating-hud)
- [Adding the HUD Element to the Game](#adding-hud)
- [Connecting the HUD Element](#connecting-hud)
   - [Adding a New Data Property](#adding-data)
   - [Listening to Data Changes](#listening-data)
- [Supporting Game Loading](#supporting-loading)
- [Showing HUD Element Only When Drillbert Is Available](#showing-drillbert)
- [Making It Work with Drilliam](#working-drilliam)
- [Next Step](#next)

---

<a name="introduction"></a>
# Introduction
In this part, we will learn how to add HUD elements and how to interact with the `Data` system of Dome Keeper.

<a name="creating-hud"></a>
# Creating a New HUD Element
When planning to add a new HUD element, it's recommended to check out how the original HUD elements work.

💡 **Tip:** As always when creating new mod content, it's best to look into the content that is already in the game. You can find some of the HUD elements in `res://content/hud`.

For this tutorial, we won't go into too much detail on how Godot's UI system works or how the new HUD scene is created. If you are interested in a deep dive into nodes of the `Control` class, make sure to check out the [official documentation](https://docs.godotengine.org/en/3.6/tutorials/ui/index.html).

🚨 **If this seems a bit overwhelming**, feel free to copy the `content/hud/DrillbertSleepingIndicator.tscn` scene/file from the [Example Mod](https://github.com/DomeKeeperMods/Docs-ExampleMod-DrillbertSleepIndicator) to your first mod.

Let's assume you created the new HUD elements scene, added a script extending `HudElement` ([more about this here](https://github.com/DomeKeeperMods/Docs/wiki/HudElement-class)) and set up working values for the HudElement properties.

The new scene is saved at `res://mods-unpacked/Raffa-DrillbertSleepIndicator/extensions/content/hud/DrillbertSleepingIndicator.tscn` - now let's add it to the game!

<a name="adding-hud"></a>
# Adding the HUD Element to the Game

To do this, we need to add some code to our `mod_main.gd` file:
```GDScript
func _ready():
	ModLoaderLog.info("Done", MYMODNAME_LOG)
	add_to_group("mod_init")
	StageManager.level_ready.connect(addDrillbertHud)

func addDrillbertHud():
	var scene = load("res://mods-unpacked/Raffa-DrillbertSleepIndicator/extensions/content/hud/DrillbertSleepingIndicator.tscn")
	Level.addHudElement(scene, "team1")
```

Hud elements can easily be added to a player or a whole team using `Level.addHudElement(scene, teamOrPlayerId)`. We just need to wait until the level is ready.

To do this we connect our script to the `level_ready` signal of the `StageManager`. This is signal is emitted when the level is ready. We recommend checking out the [official docs about signals](https://docs.godotengine.org/en/3.6/getting_started/step_by_step/signals.html).

With this code, our new `addDrillbertHud()` method will be called each time a new level is ready. When we start the game and start a new game, we can see that the HUD element is added to the game's interface.

⚠️ **Note:** You may notice, that we hard coded the teamId 'team1' into `Level.addHudElement(scene, "team1")`. This way, the hud is only added to all players of team1. We will fix that in a later step.

![wiki_tut_hud_element_1](https://github.com/DomeKeeperMods/Docs/assets/9423774/17ba7a08-4fb2-4732-a127-9eede39ffc3d)

<a name="connecting-hud"></a>
# Connecting the HUD Element
There are a lot of ways to communicate between the extended `Drillbot.gd` script and our user interface.
One of the easiest ways to do this is by making use of the `Data` singleton / class. You can read more about `Data` [here](https://github.com/DomeKeeperMods/Docs/wiki/Data-class).


<a name="adding-data"></a>
## Adding a New Data Property
Let's create a new property in Data with this code in our `Drillbot.gd`:

`res://mods-unpacked/Raffa-DrillbertSleepIndicator/extensions/content/gadgets/drillbot/Drillbot.gd`
```GDScript
func _ready():
	var drillbot = chain.reference_object as Drillbot
	Data.apply(drillbot.teamId + ".drillbert.sleeping", false)
	chain.execute_next()
```
This will add a new property to `Data` and set it's value to false. 
Since the multiplayer update, most nodes and most properties belong to a team or a player. So we usually can use the nodes teamId or playerId to write the correct data property. In this case we get the teamId from the Drillbot that we are modifying.

To change this value, we also add new code to the other two functions and replace our `print` lines:

`res://mods-unpacked/Raffa-DrillbertSleepIndicator/extensions/content/gadgets/drillbot/Drillbot.gd`
```GDScript
func goToSleep(chain: ModLoaderHookChain):
	var drillbot = chain.reference_object as Drillbot
	Data.apply(drillbot.teamId + ".drillbert.sleeping", true)
	chain.execute_next()

func wakeUp(chain: ModLoaderHookChain):
	var drillbot = chain.reference_object as Drillbot
	Data.apply(drillbot.teamId + ".drillbert.sleeping", false)
	chain.execute_next()
```

<a name="listening-data"></a>
## Listening to Data Changes

The next step is to listen to changes of this property. As the HUD element is the place where we want to react to a change to this property, this is also where we need to add the following code:

`res://mods-unpacked/Raffa-DrillbertSleepIndicator/extensions/content/hud/DrillbertSleepingIndicator.gd`
```GDScript
func _ready():
	Data.listen(self, teamId + ".drillbert.sleeping", true)
```

💡 **Tip:** By holding `CTRL` and left clicking on highlighted function names, you will jump to the corresponding function. Try it with `listen` in `Data.listen`

Above the `listen` function in `Data.gd` you will find boilerplate code on how to implement the function. We will use this template to build the code to react to the change of the property in our HUD Element script:
```GDScript
func propertyChanged(property:String, oldValue, newValue):
	# ONLY LOWERCASE HERE
	if property == teamId + ".drillbert.sleeping":
		if newValue == true:
			$Sleeping.show()
			$Awake.hide()
		elif newValue == false:
			$Sleeping.hide()
			$Awake.show()
```

This code will hide and show certain nodes, based on the value of a teams `drillbert.sleeping`.

The mod is now working and pretty much "feature complete".

But there are a couple of things we can do to improve it and make it work nicer.

<a name="supporting-loading"></a>
# Supporting Game Loading
A lot of nodes have `serialize` and `deserialize` functions that are used to save and load the element.
We can also find those in the vanilla `Drillbot.gd`. To support loading games and update our mod correctly, we can extend this function:
```GDScript
func deserialize(chain: ModLoaderHookChain, data: Dictionary):
	var drillbot = chain.reference_object as Drillbot
	if drillbot.state == Drillbot.State.SLEEPING:
		Data.apply(drillbot.teamId + ".drillbert.sleeping", true)
	chain.execute_next([data])
```

This will apply the correct value to our new `Data` property and like this, also update the HUD element.

<a name="showing-drillbert"></a>
# Showing HUD Element Only When Drillbert Is Available
We only want to show the new HUD element if the player unlocked Drillbert as a gadget!

Knowing how `Data` works, we can listen to the property `TEAMID.drillbot.headcount` as this will change when a team gets the Drillbert gadget. `TEAMID` needs to be replaced with the actual teamId so that we can add the hud for the correct team. For that to happen we get a list of all teams and listen to when that team gets the Drillbert gadget.

Let's change some code in our `mod_main.gd`:

```GDScript
func _ready():
	ModLoaderLog.info("Done", MYMODNAME_LOG)
	add_to_group("mod_init")
	StageManager.connect("level_ready", self, "listenToDrillbot")

func listenToDrillbot():
	for team in Keepers.all.getRelatedTeams():
		Data.listen(self, "%s.drillbot.headcount" % team, true)

func propertyChanged(property:String, oldValue, newValue):
	# ONLY LOWERCASE HERE
	if property.contains("drillbot.headcount") and newValue >= 1:
		var team = property.split(".")[0]
		addDrillbertHud(team)

func addDrillbertHud(teamId):
	var scene = load("res://mods-unpacked/Raffa-DrillbertSleepIndicator/extensions/content/hud/DrillbertSleepingIndicator.tscn")
	Level.addHudElement(scene, teamId)
```

<a name="working-drilliam"></a>
# Making It Work with Drilliam
Drillbert comes with an upgrade to add Drilliam, his sibling. Now we have a new scenario: two sleeping little "Drillberts", one wakes up, the other one is still sleeping. The HUD will update for waking up one of them, but the other is still asleep. This is a bit problematic. So let's update our code to take this into account.

We should change the code in the `Drillbot.gd`:
```GDScript
func _ready(chain: ModLoaderHookChain):
	var drillbot = chain.reference_object as Drillbot
	for drillbert in drillbot.get_tree().get_nodes_in_group("drillbots"):
		if drillbert.state == Drillbot.State.SLEEPING:
			return
	Data.apply(drillbot.teamId + ".drillbert.sleeping", false)
	chain.execute_next()

func deserialize(chain: ModLoaderHookChain, data: Dictionary):
	var drillbot = chain.reference_object as Drillbot
	if drillbot.state == Drillbot.State.SLEEPING:
		Data.apply(drillbot.teamId + ".drillbert.sleeping", true)
	chain.execute_next([data])

func setState(chain: ModLoaderHookChain, to):
	var drillbot = chain.reference_object as Drillbot
	if to == Drillbot.State.SLEEPING:
		Data.apply(drillbot.teamId + ".drillbert.sleeping", true)
	else:
		for drillbert in drillbot.get_tree().get_nodes_in_group("drillbots"):
			if drillbert.state == Drillbot.State.SLEEPING:
				return
		Data.apply(drillbot.teamId + ".drillbert.sleeping", false)
	chain.execute_next([to])
```

This way, the icon will only display Drillbert being awake when all of the siblings are awake.

With this change, the mod is complete and we can upload it to the Steam Workshop!
We always recommend testing a few different scenarios with a new mod, like saving & loading. Different maps, modes etc.
The [tips over here](https://github.com/DomeKeeperMods/Docs/wiki/Testing-your-Mod) can really help you to speed up the process!

![domekeeper_mod_drillbert_sleep_indicator](https://github.com/DomeKeeperMods/Docs/assets/9423774/9bd9ae77-c98f-44d3-962e-4af71f93dc45)

## Next Step
**✨ Next Step: [Distributing your Mod](https://github.com/DomeKeeperMods/Docs/wiki/Distributing-your-Mod)**