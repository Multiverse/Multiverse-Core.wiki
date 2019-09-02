## Backup Warning.
Before reading any further, __PLEASE__ backup all of your files. We will not be responsible for ANYTHING Multiverse-Core or its plugins do to your server.

## Welcome to Multiverse 2
Hello there. Looks like you've gotten to this page because you want to upgrade to Multiverse 2! Thanks for being a super cool Multiverse user!

## Prerequisites 

### Required:
Multiverse 2 requires that you have __at least CraftBukkit 1060__ installed. To find out your version, go to your console (or in-game) and type `version` (or `/version` if in-game). You will see something similar to this:

    08:37:23 [INFO] This server is running Craftbukkit version git-Bukkit-0.0.0-985-g2cc4221-b1064jnks (MC: 1.7.3)
    08:37:23 [INFO] This server is also sporting some funky dev build of Bukkit!

Look closely at the first line, near the end you can see __`b1064jnks`__ which can easily be translated to __1064__. There you have it, that's your CraftBukkit version. If that number is any less than __1060__ Multiverse 2 will basically explode.

## Step 1

Ensure that your plugins folder looks similar to this:
[[images/upgrade/step1.png]]

Make sure you leave your `MultiVerse.jar` and `MultiVerse/` folder in place for now.

## Step 2

Download the Multiverse-Core JAR from [The Multiverse 2 Jenkins](http://ci.onarandombox.com/job/Multiverse-Core/)

*__NOTE:__ We are working on getting a stable download for MV2 and CB 1.0.1-R1!*

Place it in your plugins folder like so:
[[images/upgrade/step2_fixed.png]]

## Step 3

Start your server. You should see something similar to this:   
_**NOTE:** Your lines will __NOT__ be colored. I have colored them for reference._
[[images/upgrade/step3_fixed.png]]
You should see all of the green lines and the yellow line. If your green lines do __NOT__ match. Hop into our IRC (`#multiverse` on esper.net) channel for help.

## Step 4

Stop your server.

Not sure why you need a picture of this, but here it is:
[[images/upgrade/step4.png]]

## Step 5

 * If you do not have backups yet, make a backup of `MultiVerse/`.
 * Remove `MultiVerse.jar` and the `MultiVerse/` folder.

Your plugins folder should look similar to this:   
[[images/upgrade/step5.png]]

## Step 6

Start your server! Everything should look good!


[[images/upgrade/step6.png]]

## What's next?

Now that you've successfully migrated to the Multiverse 2 system, you may want to install the [[Plugins of Multiverse 2]] or check out some very cool [[Custom Generator Plugins]].

## Why is there more than 1 plugin for Multiverse?
We decided to break Multiverse up for many reasons, the simplest being for development. It's a lot easier to pin down issues with portals since there's enough code for that to be its own plugin.

## [Multiverse-Core](https://github.com/Multiverse/Multiverse-Core/wiki)
This is the base plugin. All the other plugins below require Core.   

__Core allows you to:__

 * Create/Modify/Delete worlds
 * Teleport to/from worlds
 * Restrict access to worlds via permissions
 * See who's in a world

## [Multiverse-Portals](https://github.com/Multiverse/Multiverse-Portals/wiki)
Multiverse-Portals is a new implementation of the MultiVerse 1 style portals. If you used those, you'll most likely want this one. It's the same apart from a few new features.

__Portals allows you to:__

 * Create/Modify/Delete Multiverse Style Portals
 * Restrict portal usage based on permission
 * Travel through Multiverse worlds on foot or in a vehicle

## [Multiverse-NetherPortals](https://github.com/Multiverse/Multiverse-NetherPortals/wiki)
NetherPortals plays off of the variable `splike` from MultiVerse 1, but improves on it a lot. This plugin is for those of you who want a more authentic feeling experience, by allowing players to create Nether Portals that will take them to given worlds. All of the portals in X world will go to Y world, but that is configurable from in-game.

__NetherPortals allows you to:__

 * Customize where the NetherPortals in a world go.
 * Auto link worlds that have a specified naming pattern (ex: WORLD and WORLD_nether)

## [Multiverse-SignPortals](https://github.com/Multiverse/Multiverse-SignPortals/wiki)
Multiverse-SignPortals gives you the ability to link signs to destinations and link portals to destinations using a sign!

__SignPortals allows you to:__

 * Slap a sign on a standard Nether Portal and it [goes where the sign says!](https://github.com/Multiverse/Multiverse-SignPortals/wiki/Portal-style)
 * Place a sign anywhere else and users can [right click to go to the destination!](https://github.com/Multiverse/Multiverse-SignPortals/wiki/Sign-style)

## [Multiverse-Inventories](https://github.com/Multiverse/Multiverse-Inventories/wiki)
Multiverse-Inventories lets you have different inventories and statistics per world!

__Inventories allows you to:__

 * Have separated players stats and inventories per world or per group of worlds.
 * Choose what each group of worlds share: Inventories, Hunger, Health, Exp, and Bed Spawns
 * Import your data from WorldInventories 1.0.2+ and MultiInv 3.0.0.
<!--
## Multiverse-Layers - Coming Soon!-->