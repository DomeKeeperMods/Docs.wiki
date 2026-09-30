# Adding Custom Keepers

> **Requires Dome Keeper 5.1+ and Mod Loader 7.0.0.** Keepers registered with `Keepers.register_keeper` appear in the loadout screen and work in singleplayer **and** multiplayer.

If you haven't set up a modding environment yet, start with [Getting Started](https://github.com/DomeKeeperMods/Docs/wiki/Getting-Started).

## How it works

A keeper consists of:

1. **An upgrade entry** in YAML (`type: keeper`). It names the keeper scene, the gadget slots the keeper gets, and its starting stats.
2. **A scene** with a keeper script.
3. **A registration call**, `Keepers.register_keeper(...)`. It adds the keeper to the loadout, unlocks it, creates input settings, and puts your sprites, icon and input processor where the game expects them.

In multiplayer, a keeper is sent over the network as a small number instead of its name. Vanilla keepers use `1` to `4`, and modded keepers get numbers from `16` up, in the order they were registered. The game only lets players join if their mod list and versions match the host's, so every peer registers the same keepers in the same order and gets the same numbers.

## Folder structure

```

Author-Modname/
├── manifest.json
├── mod_main.gd
├── keeper/
│   └── Keeper.tscn
└── yaml/
    └── upgrades.yaml
```

## Step 1: Choose an ID

Your keeper ID is used everywhere: YAML, property names, file paths and translation keys.

> ⚠️ **Start the ID with `keeper`, followed by a name unique to your mod**, e.g. `keeperspike`. Several systems check for the `keeper` prefix. For example, properties like `keeperspike.maxSpeed` are only stored per player because the name contains `keeper`. Without the prefix, two players using your keeper would share (and overwrite) each other's upgrades.

**Don't pick a number like `keeper5`.** You don't need one, because the game gives each keeper its own network number automatically. And if two mods both choose `keeper5`, only the first one gets registered.

Use lowercase letters only. The ID is also turned into the input processor's file name (see Step 4).

## Step 2: The upgrade YAML

Create `yaml/upgrades.yaml`. The simplest start is to copy a vanilla keeper entry from the game's `upgrades.yaml` and rename the entry. This example is a reskin of the Engineer, so it keeps the Engineer's script (`Keeper1.gd`, see Step 3) and therefore the Engineer's property names:

```yaml
keeperspike:
  type: keeper
  scenes:
    keeper: mods-unpacked/Graciano-KeeperSpike/keeper/keeperspike.tscn
  addslots: [keepersuit, keepersupplement]
  unlockslimits: [keeperspike]
  propertyChanges:
    - keeper1.drillStrength = 2
    - keeper1.maxSpeed = 56
    - keeper1.speedLossPerCarry = 5.7
    - keeper1.jetpackStage = 0
    - keeper1.acceleration = 5
    - keeper1.deceleration = 4
    - keeper1.slowdownRecovery = 4
    - keeper1.tileKnockback = 7
    - keeper1.tileHitCooldown = 0.35
    - keeper1.hardtilesmodifier = 1.0
    - keeper1.destroyindestructibletiles = false/h
    - keeper.additionalupwardsspeed = 0.0
    - keeper.speedbuff = 0.0
    - keeper.drillbuff = 0.0
    - keeper.zoominmine = 0.0
```

The last four lines are **shared keeper properties**. Every keeper script and several gadgets (Lift, Orchard, Mushroom Farm) and caves read them as `keeper.*`, so keep that name. Don't rename them to `keeperspike.*`.

| Key | Meaning |
|---|---|
| `type: keeper` | Marks the entry as a keeper. |
| `scenes.keeper` | Path to your keeper scene, relative to `res://`. |
| `addslots` | Gadget slots this keeper opens (a keeper suit and a supplement here). |
| `unlockslimits` | Unlocks upgrades with `limit: [keeperspike]`, i.e. your keeper's own tech tree. |
| `propertyChanges` | Starting stats. They're applied **per player**, so `keeper1.maxSpeed` becomes `player1.keeper1.maxSpeed` and so on. Two players can both use keeper1-based keepers without overwriting each other. |

> ⚠️ **Property names must match what your script reads.** `Keeper1.gd` reads `keeper1.maxSpeed`, `keeper1.acceleration` and so on, and never looks at `keeperspike.*`. If a property it reads is missing, the keeper doesn't move and the log fills with `Tried to access unknown data player1.keeper1.…`. If you reuse a vanilla script, use **that keeper's** property names.

If you write your own script, you can give it its own properties. Add them to `propertyChanges` next to the ones the base script still needs:

```yaml
  propertyChanges:
    - keeperspike.maxSpeed = 80
    - keeper1.drillStrength = 2
    # ... the rest of the keeper1.* and keeper.* lines from above
```

```gdscript
# KeeperSpike.gd
extends "res://content/keeper/keeper1/Keeper1.gd"

func currentSpeed() -> float:
	var s = Data.of(playerId + ".keeperspike.maxSpeed")
	s += Data.ofOr(playerId + ".keeper.speedBuff", 0)
	s += Data.ofOr(playerId + ".keeper.additionalupwardsspeed", 0) * abs(move.normalized().y)
	return s
```

Tech tree upgrades for your keeper go in the same file. Give them `limit: [keeperspike]` so they only show up when your keeper is picked. See the vanilla `keeper1powerdrill` entry for an example.

## Step 3: The keeper scene

The easiest way to start is to duplicate a vanilla keeper scene, such as `res://content/keeper/keeper1/Keeper1.tscn`, into your mod folder.

> ⚠️ **Duplicate it in the Godot editor** (right-click → *Duplicate…*), not by copying the file in your file explorer. A copied `.tscn` keeps the vanilla scene's `uid="uid://…"` in its first line, and two scenes with the same UID clash. If you did copy it, delete the `uid="…"` part from the first line.

The same goes for any new PNG, CSV or other asset you add to your mod: Godot only loads it after the editor has imported it. Open the project in the editor after adding files (or run `godot --headless --import`).

Then change these on the root node:

- **`techId`**: set it to your keeper ID (`keeperspike`). The game uses `techId` to find your sprites and your input processor. If you leave it as `keeper1`, your keeper looks and controls exactly like the Engineer. 
- **`script`**: keep `Keeper1.gd` for a reskin, or attach your own script to change how the keeper plays. A custom script usually `extends "res://content/keeper/keeper1/Keeper1.gd"` (or another keeper) and overrides what you want to change.

Keep the `KeeperSynchronizer` child node. It syncs the keeper's position and state in multiplayer.

## Step 4: Register the keeper

Keepers are registered in `modInit()`. It's called from `GameWorld.init()` after the game data is loaded and **before** keeper network IDs are assigned. To get the call, add your mod node to the `mod_init` group:

```gdscript
extends Node

const MOD_DIR := "Graciano-KeeperSpike"
const LOG_NAME := "Graciano-KeeperSpike:Main"

var mod_dir_path := ""


func _init() -> void:
	mod_dir_path = ModLoaderMod.get_unpacked_dir().path_join(MOD_DIR)


func _ready() -> void:
	add_to_group("mod_init")


func modInit() -> void:
	Data.parseUpgradesYaml(mod_dir_path.path_join("yaml/upgrades.yaml"))

	Keepers.register_keeper(
		"keeperspike",
		load("res://content/keeper/keeper1/spriteframes-skin0-color0.tres"),  # sprite frames
		load("res://content/icons/loadout_keeper1-skin0.png"),               # loadout icon
		load(mod_dir_path.path_join("KeeperspikeInputProcessor.gd")),        # input processor
	)
```

`register_keeper` also unlocks your keeper. The unlock is written to the player's save file, so it stays in the save after the mod is uninstalled. That's harmless: the loadout only shows keepers that are registered.

> ⚠️ **Parse the YAML before calling `register_keeper`**, and don't register keepers anywhere except `modInit()`. A keeper registered later won't get a network ID.

### `register_keeper` parameters

```gdscript
Keepers.register_keeper(id: String, spriteframes: Resource = null, icon: Resource = null, input_processor: Script = null)
```

| Parameter | Installed at | Used for |
|---|---|---|
| `id` | – | Your keeper ID. Must match the YAML key and the scene's `techId`. |
| `spriteframes` | `res://content/keeper/<id>/spriteframes-skin0-color<0-3>.tres` | The keeper's sprite, used for all player colors (see Step 5). |
| `icon` | `res://content/icons/loadout_<id>-skin0.png` and `…-skin0-color<0-3>.png` | The keeper selection button and the per-player icons. |
| `input_processor` | `res://content/keeper/<Id>InputProcessor.gd` | Turns button presses into keeper actions. |

`<Id>` is your ID in title case with spaces removed: `keeper1` → `Keeper1InputProcessor.gd`, `keeperspike` → `KeeperspikeInputProcessor.gd`.

Once you set `techId` to your own ID, **you must pass an InputProcessor**, or the game won't find an input processor for your keeper. For a keeper that plays like the Engineer, a script that only extends the Engineer's is enough:

```gdscript
# KeeperspikeInputProcessor.gd
extends "res://content/keeper/Keeper1InputProcessor.gd"
```

## Step 5: Player colors

In multiplayer each player gets one of four colors (`0` to `3`), and every player's keeper is drawn in that color. By default, `register_keeper` uses the sprite frames and icon you pass it for **all four** colors. So every player's keeper looks the same, but nothing is missing.

To give each color its own look, call `Keepers.register_keeper_color` after `register_keeper`:

```gdscript
Keepers.register_keeper_color(id: String, color: int, spriteframes: Resource = null, icon: Resource = null)
```

| Parameter | Installed at | Used for |
|---|---|---|
| `color` | – | The player color, `0` to `3`. |
| `spriteframes` | `res://content/keeper/<id>/spriteframes-skin0-color<color>.tres` | The keeper's sprite in that color. |
| `icon` | `res://content/icons/loadout_<id>-skin0-color<color>.png` | The player's icon on the device selection screen and on the off-screen player indicator. |

Pass `null` for anything you want to keep as the default.

```gdscript
func modInit() -> void:
	Data.parseUpgradesYaml(mod_dir_path.path_join("yaml/upgrades.yaml"))

	Keepers.register_keeper(
		"keeperspike",
		load(mod_dir_path.path_join("sprites/spriteframes-skin0-color0.tres")),
		load(mod_dir_path.path_join("icons/loadout-skin0.png")),
		load(mod_dir_path.path_join("KeeperspikeInputProcessor.gd")),
	)

	for color in range(1, 4):
		Keepers.register_keeper_color(
			"keeperspike",
			color,
			load(mod_dir_path.path_join("sprites/spriteframes-skin0-color%d.tres" % color)),
			load(mod_dir_path.path_join("icons/loadout-skin0-color%d.png" % color)),
		)
```

The vanilla color variants live in `res://content/keeper/keeper1/` and `res://content/icons/` if you want to see how they're laid out.

## Step 6: Name and description

The loadout screen shows `upgrades.<id>.title` and `upgrades.<id>.desc`. Add them to a translation file and load it in `_init()`:

```
keys,en
upgrades.keeperspike.title,Spike
upgrades.keeperspike.desc,A brand new keeper.
```

```gdscript
ModLoaderMod.add_translation(mod_dir_path.path_join("translations/keeperspike.en.translation"))
```

## Testing in multiplayer

1. Install the **same version** of the mod on every machine. If mod lists or versions don't match, the joining player is turned away and shown which mods are missing, extra, or on the wrong version.
2. Host a game and have a friend join.
3. Both players pick your keeper and start a run. Check that each player sees the other's keeper with the right sprite, and that upgrades bought by one player don't change the other's keeper.

## Checklist

- [ ] The ID starts with `keeper` and is lowercase.
- [ ] The YAML key, the scene's `techId` and the `register_keeper` ID are the same.
- [ ] `propertyChanges` use the property names your script actually reads.
- [ ] `Data.parseUpgradesYaml` and `Keepers.register_keeper` are called in `modInit()`, and the mod node is in the `mod_init` group.
- [ ] An input processor is passed if `techId` isn't a vanilla keeper.
- [ ] Optional: `Keepers.register_keeper_color` is called for colors 1–3 if they should look different.
- [ ] `upgrades.<id>.title` / `.desc` translations are added.