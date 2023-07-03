`Data` is one of the most important systems in Dome Keeper.

## Summary
The `Data` class / singleton acts as a core data handler, managing many game properties, including loading various elements, parsing YAML files, applying upgrades, and managing gadgets, listeners, and more.

One of the main functionalities of `Data` is to act as a variable storage and notification service.
Any script can add and listen to any property stored in `Data` and will then receive notifications when properties change.

This setup makes it very easy to connect various game systems in a decoupled way.

# Properties
Properties in Data are, simply put, variables that are saved in the `values` dictionary in `Data`. `Data` acts as layer between those variables and other systems and offers additional functionality and utility.

**Properties follow a simple naming pattern:**

`parentName.propertyName`

**❗ Examples:**

`dome.health`, `laser.dps` or `keeper1.drillStrength`

💡 **Tip:** Even if some properties are written in camelCase, you should stick to lower case property names when writing code.

In the following sections, we introduce you to some of the most important ways of interacting with properties.

## Getting Property values
To get the current value of a property in `Data`, you can use the `Data.of(property:String)` method.

**❗ Example:**

`Data.of("dome.health")`

If you are not sure if a property exists, you can also use `Data.ofOr(property:String, default)`. This will return the default parameter that you set if the property is not yet in `Data`.

**❗ Example:**

`Data.ofOr("multiplayer.releasedate", "soon")`

## Adding new Properties
Properties can be added to `Data` using the `Data.apply(property:String, value)` method.

**❗ Examples:**

`Data.apply("hydraLauncher.projectileDamage", 10)` or `Data.apply("domeKeeper.isAwesome", true)`

## Changing Properties
Properties can be changed using `Data.changeByInt(property:String, change)` for numerical values:

**❗ Example:**

```GDScript
# dome.health: 100
Data.changeByInt("dome.health", -20)
# dome.health: 80
```
💡 **Tip:** This also works with `float` values

Properties can also be changed using `Data.apply(property:String, value)`.

**❗ Example:**

```GDScript
# dome.health: 100
Data.apply("dome.health", Data.of("dome.health")-20)
# dome.health: 80
```

# Listening to Properties
The true power of `Data` comes with the property listeners. This will notify any listener about property changes.

## Adding a listener
To listen to a property from a script, use `Data.listen(listener, property:String)`.

**❗ Example:**

```GDScript
func _ready():
   Data.listen(self, "dome.health")
```

Part of this "contract" is, to add a new `propertyChanged` function to the script that listens to `Data` property changes. You can find the boilerplate code above the `listen()` function in `Data`.

**❗ Example:**

```GDScript
func propertyChanged(property:String, oldValue, newValue):
   match property:
      # ONLY LOWERCASE HERE
      "dome.health":
         # do things
         if newValue <= 0:
            print("GitGud")
```

## Removing a listener
To stop listening to a certain property change, you can call `Data.unlisten(listener, property:String)`.

# Registering Elements
`Data` also offers a set of functions to "register" new "things" to the game.

- `registerDome(domeId:String)`
- `registerKeeper(keeperId:String)`
- `registerGameMode(gameModeId:String)`
- `registerGadget(gadgetId:String)`
- `registerRunModifier(runModifierId:String)`
- `registerPet(petId:String)`
- `registerSkin(keeperId:String, skinId:String)`

Ideally use these to add you mod content to the game.

**❗ Example:**

`Data.registerGameMode("Deathmatch")`

# Parse YAML files to Add/Update Upgrades and Properties
`Data` has two functions that parse YAML files and add or update the games gadgets/upgrades.
It's the same function that Dome Keeper uses to initially add all the upgrades and properties to the game.

This can also be used to change properties via a YAML file or to add your own things to the game.

Most commonly, `parseUpgradesYaml` will be used by mods.

## parseUpgradesYaml
Using `Data.parseUpgradesYaml(upgradesPath:String)`, you can parse a `.yaml` file that has a similar format to the original `upgrades.yaml`.

🚨 **Important:** these yaml parsing functions do NOT support the complete yaml syntax! Make sure to look into the original `upgrades.yaml` file to see what can be used and what can't!

**❗ Example:**

Have a look in the `upgrades.yaml` in the [Hydra Launcher mod](https://github.com/DomeKeeperMods/DomeKeeper-HydraLauncher/blob/main/src/mods-unpacked/Raffa-HydraLauncher/yaml/upgrades.yaml) to understand how new properties and upgrades are defined.

This file is then parsed in the mod's `modInit()` function:
`Data.parseUpgradesYaml("path/to/upgrades.yaml")`

`Data` then parses the new gadget, it's upgrades and the properties and sets everything up.