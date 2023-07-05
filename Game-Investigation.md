When you want to mod the base game, the first step should be to investigate the vanilla game for a good place to "hook" into.

## Searching code
A very powerful tool for finding the right code snippets is `Find in Files`.
You can find this in the Script Editor (top center or `CTRL+F3`), `Search > Find in Files`. Alternatively, you can use `CTRL+Shift+F` to open the same `Find in Files` dialog.

Let's search for `Drillbert` as this is what we want to mod.

![wiki_investigate_1](https://github.com/DomeKeeperMods/Docs/assets/9423774/f4f2a5f8-529f-4d97-aa26-44dd10ee9a22)

The results of the search are presented in the bottom center of the Godot Engine.

💡 **Tip:** You can click on results to jump to this code.

In the list of results, one entry is the script we are looking for: `Drillbot.gd`

## Searching in the File System
An alternative way of finding certain Dome Keeper content is using the File System tab.
The Dome Keeper project is structured in a way that makes it relatively easy to find certain content you may want to mod.

in the `res://content` folder you will find different content categories. In our case we are looking for the **Gadget** : **Drillbert**.

![wiki_investigate_2](https://github.com/DomeKeeperMods/Docs/assets/9423774/45131015-9f45-4480-ad8a-42dee77d0d03)

We *almost* got a hit. `drillbert` is called `drillbot` in the projects folder structure!

🦖 **Fun Fact:** *Drillbert was planned to be a drilling robot (Drillbot). Anne had the idea to make it a living being as it would be more sympathic. Renè's and Anne's kid was in a dinosaur phase at that moment. So Drillbot became Drillbert, a dinosaur-like being that loves to drill.*

💡 **Tip:** You can also search in the File System tab for keywords that you are looking for.

## Finding a good hook
It's very common that a mod needs to "hook" into already existing code. It could be that you want to know when certain things happen, wait for changes or display already existing data.

Dome Keeper has some very specific systems that are driving a lot of the game's logic. You can find more information about them in the Dome Keeper Systems part of the wiki.

So, back to our Drillbert mod.
In the `drillbot` folder, we need to open the `Drillbot.gd` and look for a good place to hook our mod into. Let's open the script and investigate further.
A good way to find what we need is to search the script for certain keywords. Press `CTRL+F` or `Search > Find` and enter `sleep`.

Parsing through the resulting lines, we can quickly find the jackpot: A method named `goToSleep`.
```GDscript
func goToSleep():
	setState(State.SLEEPING)
	normalMode()
	animation("liedown")
	remainingSleepTime = Data.of("drillbot.sleeptime") * GameWorld.getTimeBetweenWaves()
```

In here, Drillbert is set into the sleep state and it would be the perfect place for our mod to get this information.


## Conclusion
There are different ways of looking through the games code and assets to find what you need.
It's often the first step of working on a mod and also the part of the work that takes a lot of time.

**✨ Next Step: [Extending Code](https://github.com/DomeKeeperMods/Docs/wiki/Extending-Code)**