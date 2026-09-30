# Adding Custom Monsters

> **Requires Dome Keeper 5.1+ and Mod Loader 7.0.0.** This replaces the old approach of overwriting `MonsterSynchronizer.monster_scenes`. Monsters added this way work in singleplayer **and** multiplayer.

If you haven't set up a modding environment yet, start with [Getting Started](https://github.com/DomeKeeperMods/Docs/wiki/Getting-Started).

## How it works

Every monster type (a *breed*) is registered with `MonsterSynchronizer` under a string ID such as `"walker"` or `"newmonster"`. When a level starts, the game gives every registered breed a numeric network ID. The host sends its list of IDs to every client, so everyone agrees on which number means which monster, even if mods registered them in a different order.

To spawn your monster over the network, the game needs two things from your script:

| Method | Runs on | Purpose |
|---|---|---|
| `static func get_spawn_data(variant, teamId, ...) -> PackedByteArray` | Host | Packs everything a client needs to spawn the monster into bytes. |
| `func set_spawn_data(buffer: PackedByteArray)` | Everyone | Unpacks those bytes on the new monster instance. |

`register_monster` refuses to register a breed whose script doesn't declare `get_spawn_data` itself, and prints an error. (`set_spawn_data` has an empty default in `Monster`, so leaving it out isn't caught. Your monster just won't get its spawn data.)

## Folder structure

```
Test-Monster/
├── manifest.json
├── mod_main.gd
├── TestMonster.gd
├── TestMonster.tscn
└── extensions/
    └── WaveGenerator.gd
```

## Step 1: The monster scene

Create a scene whose root node is an `Area2D` with your monster script attached. Use `Walker.tscn` as a template.

> ⚠️ **Duplicate vanilla scenes in the Godot editor** (right-click → *Duplicate…*), not by copying the file in your file explorer. A copied `.tscn` keeps the vanilla scene's `uid="uid://…"` in its first line, and two scenes with the same UID clash. If you did copy it, delete the `uid="…"` part from the first line.
>
> New PNGs, sprite sheets and other assets only load after the editor has imported them. Open the project in the editor after adding files (or run `godot --headless --import`).

| Setting | Value | Why |
|---|---|---|
| Groups | `monster` | Weapons and gadgets find targets through this group. |
| `collision_layer` | `128` | The monster collision layer. |
| `collision_mask` | `0` | Monsters don't detect anything themselves. |
| `techId` | your breed ID, e.g. `newmonster` | Must match the ID you register. |
| `sprite` | path to your `AnimatedSprite2D` | Used by `animation()`, flipping and the hit flash. |

Children:

- **`Sprite2D`**: an `AnimatedSprite2D`. Give it `res://content/monster/FlashMaterial.tres` as its material so it flashes when hit.
- **`HitboxDefault`**: a `CollisionShape2D`, disabled by default. Nodes whose names start with `Hitbox` are collected automatically. The digits are stripped from the name to group them, so `Hitbox1` and `Hitbox2` belong to the same set.
- **`HitPosition`**: a `Marker2D` where the monster deals its melee damage.
- **`DieSound`** (optional): a sound played on death. You can leave it out.

## Step 2: The monster script

Your script must `extend Monster`. The base class handles health, stun, hit flashes and syncing. You override the hooks you need:

> ⚠️ **Build a new monster; don't extend a vanilla one** (e.g. `extends Flyer`). Vanilla monsters rely on their own breed's properties and network phases, and `register_monster` only sees a `get_spawn_data` that is declared in your script itself, not one inherited from a vanilla monster. Copy the code you need into your own script instead.

| Hook | When it's called |
|---|---|
| `init()` | After the monster is added to the tree and `set_spawn_data` has run. Set the start position here. |
| `subProcess(delta)` | Every physics frame while the monster is alive and not stunned. Put movement and attack logic here. |
| `leave(delta)` | Every frame after the game is lost and `leaving` is `true`. |
| `onGameLost()` | Once, when the dome is destroyed. |
| `animateDeath()` | When health reaches 0. Call `removeFreeBlocker()` when your death animation is finished so the monster can be freed. |
| `resumeAnimation()` | After a stun or stagger ends. |

### Spawn data

This is the part that makes multiplayer work. `get_spawn_data` is **static**: the host calls it before the monster exists and sends the result to every peer. Each peer then creates the monster and passes the bytes to `set_spawn_data`.

Encode the minimum you need to rebuild the monster's starting state. The example walker encodes which side it comes from, which path it uses, and how far along that path it is:

```gdscript
static func get_spawn_data(variant: String, teamId: String, pathIndex: int = -1, progress: float = -1.0, damageSource: int = -1) -> PackedByteArray:
	var stream := PackedByteStream.new()

	# Encode our variant (side)
	stream.encode_bool(Utils.get_side_bool_from_string(variant))

	# Pick a path on the host, so every peer uses the same one
	if pathIndex == -1:
		pathIndex = Level.worldsByTeamId[teamId].getPathIndex(moveType, variant)
	stream.encode_u32(pathIndex)

	stream.encode_float(progress)
	stream.encode_u8(damageSource)
	return stream.data


func set_spawn_data(buffer: PackedByteArray):
	var stream := PackedByteStream.from_bytes(buffer)

	# Decode in exactly the same order as we encoded
	variant = Utils.get_side_string_from_bool(stream.decode_bool())

	meleeTarget = Level.domesByTeamId[teamId].getMeleeTarget(variant)
	pathIndex = stream.decode_u32()
	path = Level.worldsByTeamId[teamId].getPaths(moveType, variant)[pathIndex]
	Level.worldsByTeamId[teamId].assignPathOccupation(moveType, path, self)

	var incomingProgress := stream.decode_float()
	if incomingProgress != -1:
		progress = incomingProgress
	var incomingDamageSource := stream.decode_u8()
	if incomingDamageSource != -1:
		damageSource = "bloater" if incomingDamageSource == Monster.Type.BLOATER else ""
```

Rules to follow:

- **Decode in the same order you encode.**
- **Make random choices in `get_spawn_data`, not in `set_spawn_data`.** If each peer rolls its own random number, the monster ends up in a different place on each screen.
- The game always calls `get_spawn_data(variant, teamId)` with just those two arguments. Any extra parameters need default values.
- `register_monster` creates a throwaway instance with `YourScript.new()` to check for `set_spawn_data`. Don't give `_init()` any required parameters.


## Step 3: Register the monster

In `mod_main.gd`, call `MonsterSynchronizer.register_monster` with your breed ID, the scene and the script:

```gdscript
extends Node

const MOD_DIR := "Test-Monster"
const LOG_NAME := "Test-Monster:Main"

var mod_dir_path := ""


func _init() -> void:
	mod_dir_path = ModLoaderMod.get_unpacked_dir().path_join(MOD_DIR)
	ModLoaderMod.install_script_extension(mod_dir_path.path_join("extensions/WaveGenerator.gd"))


func _ready() -> void:
	MonsterSynchronizer.register_monster(
		"newmonster",
		load(mod_dir_path.path_join("TestMonster.tscn")),
		load(mod_dir_path.path_join("TestMonster.gd"))
	)
	await Data.ready
	add_monster_properties()
	update_monster_worlds()
```

> ⚠️ **Register in `_init()` or `_ready()`.** Network IDs are assigned once, the first time a level loads. A monster registered after that won't get an ID and can't be spawned.

## Step 4: Monster properties

The wave system reads each breed's stats from `Data.gameProperties`, using the breed ID as a prefix:

```gdscript
func add_monster_properties():
	Data.gameProperties["newmonster.weight"] = 10
	Data.gameProperties["newmonster.tier"] = 1
	Data.gameProperties["newmonster.size"] = "medium"
	Data.gameProperties["newmonster.health"] = 40
	Data.gameProperties["newmonster.fullstunthreshold"] = 1.0
	Data.gameProperties["newmonster.stunpriority"] = 2
	Data.gameProperties["newmonster.variants"] = ["left", "right"]
	Data.gameProperties["newmonster.minrunweight"] = 0
	Data.gameProperties["newmonster.repeatable"] = true
```

| Property | Meaning |
|---|---|
| `weight` | How much of a wave's budget one monster uses. Higher means fewer spawn per wave. |
| `minrunweight` | The wave budget needed before snippets containing this monster can be used. `0` means from the first wave. |
| `repeatable` | If `false`, the monster can't appear in two waves in a row. |
| `health` | Starting health. |
| `tier` | The monster's tier, stored on the instance as `tier`. |
| `size` | `"small"`, `"medium"` or `"large"`. Some gadgets only affect certain sizes. |
| `fullstunthreshold` | How much stun the monster takes before it's fully stunned. |
| `stunpriority` | The Stun Laser targets higher values first. `0` means it's never targeted. |
| `variants` | The valid variants passed to `get_spawn_data`, e.g. which side it spawns from. |

You can add your own keys too. `TestMonster.gd` reuses `walker.damage` for its attack, but your monster could read `Data.of("newmonster.damage")` instead.

The vanilla values live in the game's `properties.yaml` (e.g. `walker: weight: 20, health: 40`). Use them to calibrate your numbers.

## Step 5: Allow the monster in worlds

`monstersbyworld.world1` through `monstersbyworld.world7` list which breeds may appear on each map. The wave generator only uses a snippet if **every** monster in it is on the current map's list. The example **replaces** these lists so that only the new monster spawns, which is handy for testing:

```gdscript
func update_monster_worlds():
	for i in range(1, 8):
		Data.gameProperties["monstersbyworld.world%d" % i] = ["newmonster"]
```

For a real mod, **add** your breed to the existing lists instead, so vanilla monsters still appear:

```gdscript
func update_monster_worlds():
	for i in range(1, 8):
		var key := "monstersbyworld.world%d" % i
		var breeds: Array = Data.gameProperties.get(key, []).duplicate()
		if not breeds.has("newmonster"):
			breeds.append("newmonster")
		Data.gameProperties[key] = breeds
```

## Step 6: Add the monster to waves

Waves are built from *snippets*, which are short scripted sequences of spawns and pauses. Extend `WaveGenerator.gd` and add at least one snippet that uses your monster:

```gdscript
# extensions/WaveGenerator.gd
extends "res://content/monster/WaveGenerator.gd"

func _ready():
	super()
	var snippet = WaveSnippet.new()
	snippet.teamId = teamId
	snippet.addEntry(WaveEntry.new("add.newmonster.left"))
	snippet.addEntry(WaveEntry.new("wait.2"))
	allSnippets.append(snippet)
```

Entry formats:

- `add.<breed>.<variant>`: spawn one monster of that breed and variant.
- `wait.<seconds>`: pause before the next entry.

Script extensions must be installed in `_init()`, as shown in Step 3.

## Checklist

- [ ] The script `extends Monster` and has a static `get_spawn_data` and an instance `set_spawn_data`.
- [ ] `techId` in the scene matches the registered breed ID.
- [ ] `register_monster` is called in `_init()` or `_ready()`.
- [ ] `<breed>.*` properties are set in `Data.gameProperties`.
- [ ] The breed is listed in `monstersbyworld.worldN`.
- [ ] At least one wave snippet spawns it.
- [ ] `animateDeath()` calls `removeFreeBlocker()`.
