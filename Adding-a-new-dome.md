# Adding Custom Domes

> **Requires Dome Keeper 5.1+ and Mod Loader 7.0.0.** Domes added this way appear in the loadout screen and work in singleplayer **and** multiplayer.

If you haven't set up a modding environment yet, start with [Getting Started](https://github.com/DomeKeeperMods/Docs/wiki/Getting-Started).

## How it works

A dome consists of:

1. **An upgrade entry** in YAML (`type: dome`). It names the dome scene, its primary weapon, its gadget slots and its starting stats.
2. **A scene** with the `Dome.gd` script (or a script that extends it).
3. **A registration call**, `Data.registerDome(id)`, which adds the dome to the loadout screen.
4. **A loadout icon**.

## Step 1: Choose an ID

> ⚠️ **Your dome ID must be `dome` followed by a number**, e.g. `dome12`. In multiplayer, the host sends each team's dome to the clients as just that number. An ID like `domecrystal` can't be sent and breaks the lobby.

- `dome1` to `dome4` are the vanilla domes. Pick a number from **5 to 255**.
- Two mods using the same number will clash. Choose an unusual number and mention it in your mod's description so other modders can avoid it.

The rest of this page uses `dome12`.

## Folder structure

```
Author-CustomDome/
├── manifest.json
├── mod_main.gd
├── dome/
│   └── Dome12.tscn
├── icons/
│   └── loadout_dome12.png
├── translations/
│   └── dome12.en.translation
└── yaml/
    └── upgrades.yaml
```

## Step 2: The upgrade YAML

Copy a vanilla dome entry from the game's `upgrades.yaml` and change it:

```yaml
dome12:
  type: dome
  scenes:
    dome: mods-unpacked/Author-CustomDome/dome/Dome12.tscn
  unlockslimits: [dome12]
  addslots: [primary, cellar, cellar, mineshaft, domesurface, domebackside, domesupplement, activegadget]
  propertyChanges:
    - dome.maxhealth = 1000
    - dome.cellars = 1/h
  primaryWeapon: laser

dome12health1:
  limit: [dome12, domehealth]
  cost: iron=5
  propertyChanges:
    - dome.maxhealth += 300
    - dome.health += 300
    - dome.healthbar += 1
  predecessors: [domesandrepair]
```

| Key | Meaning |
|---|---|
| `type: dome` | Marks the entry as a dome. |
| `scenes.dome` | Path to your dome scene, relative to `res://`. |
| `unlockslimits` | Unlocks upgrades with `limit: [dome12]`, i.e. your dome's own tech tree. |
| `addslots` | Gadget slots the dome opens. Copy them from the vanilla dome closest to yours. |
| `propertyChanges` | Starting stats such as health. |
| `primaryWeapon` | The weapon mounted on the dome: `laser`, `sword`, `artillery` or `tesla`. |

Upgrades that use `limit: [dome12, ...]` make up your dome's tech tree, like `dome12health1` above.

> A custom primary weapon is a larger project of its own. The game loads it from `res://content/weapons/<id>/<Id>.tscn`. See the [HydraLauncher example](https://github.com/DomeKeeperMods/DomeKeeper-HydraLauncher) for how to build one.

## Step 3: The dome scene

Duplicate the vanilla dome scene closest to what you want, such as `res://content/dome/dome1/Dome1.tscn`, into your mod folder.

Then change these:

- **`techId`** on the root node: set it to your dome ID (`dome12`). The dome looks up its YAML entry by `techId`, including its primary weapon.
- **Visuals**: swap the sprites for your own.
- **Leave the structure alone**: keep the named nodes the dome script relies on, such as `CupolaPath`, `WeaponContainer`, `Station` and `Cellar`. The weapon moves along `CupolaPath`, so if you change the cupola's shape, edit that curve to match.

To change how the dome behaves, attach a script that `extends "res://content/dome/Dome.gd"` and override what you need.

## Step 4: Register the dome

Register the dome in `modInit()`, which runs after the game data is loaded. Add your mod node to the `mod_init` group to get the call:

```gdscript
extends Node

const MOD_DIR := "Author-CustomDome"
const DOME_ID := "dome12"

var mod_dir_path := ""
var _kept_resources: Array = []


func _init() -> void:
	mod_dir_path = ModLoaderMod.get_unpacked_dir().path_join(MOD_DIR)
	ModLoaderMod.add_translation(mod_dir_path.path_join("translations/dome12.en.translation"))


func _ready() -> void:
	add_to_group("mod_init")


func modInit() -> void:
	Data.parseUpgradesYaml(mod_dir_path.path_join("yaml/upgrades.yaml"))

	# Loadout icon, installed where the loadout screen looks for it
	var icon: Resource = load(mod_dir_path.path_join("icons/loadout_dome12.png")).duplicate()
	icon.take_over_path("res://content/icons/loadout_%s.png" % DOME_ID)
	_kept_resources.append(icon)

	Data.registerDome(DOME_ID)
	GameWorld.unlockElement(DOME_ID)
```

What each call does:

- `Data.parseUpgradesYaml` loads your dome and its tech tree.
- `take_over_path` puts your icon where the loadout screen looks for it. Keep a reference to the resource (here in `_kept_resources`) so it isn't freed.
- `Data.registerDome` adds the dome to the loadout screen.
- `GameWorld.unlockElement` unlocks it. Without this call the dome shows up locked.

## Step 5: Name and description

The loadout screen shows `upgrades.<id>.title` and `upgrades.<id>.desc`:

```
keys,en
upgrades.dome12.title,Crystal Dome
upgrades.dome12.desc,A dome made of pure crystal.
```

Import the CSV in Godot to create the `.translation` file, then load it with `ModLoaderMod.add_translation` as shown above.

## Checklist

- [ ] The ID is `dome<number>`, with a number from 5 to 255 that other mods are unlikely to use.
- [ ] The YAML key, the scene's `techId` and the registered ID are the same.
- [ ] `primaryWeapon` is set.
- [ ] `Data.parseUpgradesYaml`, `Data.registerDome` and `GameWorld.unlockElement` are called in `modInit()`, and the mod node is in the `mod_init` group.
- [ ] The loadout icon is installed at `res://content/icons/loadout_<id>.png`.
- [ ] `upgrades.<id>.title` / `.desc` translations are added.
