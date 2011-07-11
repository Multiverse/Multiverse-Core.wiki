## <a name="top"></a>Index
1. [Introduction](#intro)
2. [List Command](#list)
3. [Information Command](#info)
4. [Create Command](#create)
5. [Import Command](#import)
6. [Reload Command](#reload)
7. [Set Spawn Command](#setspawn)
8. [Coordinate Command](#coord)
9. [Teleport Command](#teleport)
10. [Who Command](#who)
11. [Spawn Command](#spawn)
11. [Unload Command](#unload)
11. [Remove Command](#remove)
11. [Delete Command](#delete)

## <a name="intro"></a>Introduction
In Multiverse 2, we have included a handy new help system. To access this help, simply type:

[`/mv`](#help)

In order to properly read this command reference, we'll walk through reading the "usage" of a command. 
#### Command Case
Whenever reading this wiki or the in game `/mv` help, you should remember that items in __ALL CAPPS__ should be replaced with a variable. Items in lowercase should be typed exactly how they appear. 
#### Optional vs. Required Params
Items inside square braces (`[]`) are __OPTIONAL__ where items inside curly braces (`{}`) are __REQUIRED__ 
#### Simple command example
Let's look at a simple one first:

[`/mvinfo [WORLD]`](#info)

This means that this command has one optional parameter, meaning you could type [`/mvinfo`](#info) __or__ [`/mvinfo world`](#info). Obviously the command will do different things with or without it's params. You can tell what those effects are by reading this wiki. 
#### Complex command example
Let's look at the most complex example:   
_NOTE: This is the most complex command in MV2 and in order to use it correctly, please refer to it's [actual documentation](#create)._

[`/mvcreate {NAME} {ENV} -s [SEED] -g [GENERATOR[:ID]]`](#create)

At first you will notice that there are 2 required params, __NAME__ and __ENV__. Then you will see the flags afterwards. If you want to use a [seed](#seed) you must add `-s gargamel` to the command string. If you want a [generator](#generator) the same principle applies: `-g BukkitFullOfMoon`. Full examples of this command are located at the [Create Command reference](#create)

## <a name="list"></a>List Command
#### Description:
Displays a listing of all worlds that you can enter.
#### Usage:
`/mvlist`
#### Example:
`/mvlist`
#### Aliases:
`/mvlist ...`   
`/mvl ...`   
`/mv list ...`
#### Permission:
`multiverse.world.list`   
Does **NOT** require OP
#### Details:
The list command will only show you the worlds that you have access to enter. For example, if you are blacklisted in `sky` but not in `world` and `world_nether`, when you type `/mvlist` you would see:

    Worlds which you can view:
    world - NORMAL
    world_nether - NETHER

This allows you to have worlds that are completely unknown to people. Keep in mind though, if you're in a world that someone else cannot view, and you chat from it, your chat prefix would be of that world.

[Back to Top](#top)

## <a name="info"></a>Information Command
#### Description:
Displays information about the world you're in or the world you pass in.
#### Usage:
`/mvinfo [WORLD]`
#### Examples:
`/mvinfo`   
`/mvinfo world`
#### Aliases:
`/mvinfo ...`   
`/mvi ...`   
`/mv info ...`
#### Permission:
`multiverse.world.info`   
Does **NOT** require OP
#### Details:
The info command is currently __UNFINISHED__ it is primarily used so that you can tell the developers exactly how MV knows your world is configured. You can also use it to ensure that the world is behaving the way you want it to. Please consider this a debug command for right now.

[Back to Top](#top)

## <a name="create"></a>Create Command
#### Description:
Creates a new world and loads it.
#### Usage:
`/mvcreate {NAME} {ENV} -s [SEED] -g [GENERATOR[:ID]]`
#### Examples:
`/mvcreate my_world NORMAL`
`/mvcreate my_hell NETHER`
`/mvcreate my_cloud_world SKYLANDS`   
`/mvcreate "My World with spaces in the name" NORMAL`[\*\*\*](#spacesnote)   
`/mvcreate "My Seed World" NORMAL -s gargamel`[\*\*\*](#spacesnote)   
`/mvcreate "My Seed World" NORMAL -s "Seed With Spaces!"`[\*\*\*](#spacesnote)   
`/mvcreate moon NORMAL -g BukkitFullOfMoon`   
`/mvcreate "Custom world with a generator and an ID" NORMAL -g BukkitFullOfMoon:Dinnerbone`[\*\*\*](#spacesnote)   
`/mvcreate "Custom generator world with seed" NORMAL -g BukkitFullOfMoon:Dinnerbone -s gargamel`[\*\*\*](#spacesnote)   
#### Aliases:
`/mvcreate ...`   
`/mvc ...`   
`/mv create ...`
#### Permission:
`multiverse.world.create`   
**DOES** require OP
#### Details:
The create command allows you to add new worlds to your server thus allowing many different worlds of many different types. Each world has many properties that you can edit and tweak. Please see the [[World Properties]] page for information on each of these settings. In addition, you can modify worlds **in game** by using the [`/mvmodify`](#modify) command. Please see the appropriate section below for [Seeds](#seeds) or [Custom Generators](#generators).


##### World Name and Environment
When you are going to create a new world you MUST specify a name and environment. Valid environments can be seen by using `/mvenv`. Your world names **CAN** have spaces.[\*\*\*](#spacesnote)

##### <a name="seeds"></a>Seeds
You can create a world with a custom seed by adding `-s SEEDNAME` after the 2 required params. Here is an example that creates the famed gargamel world and names it mountain\_world:

`/mvcreate mountain_world NORMAL -s gargamel`

You can use spaces in your seeds as long as you surround them with quotes. You cannot use a seed name with quotes in it


##### <a name="generators"></a>Generators

Multiverse 2 supports Custom Generators. What does this mean? We support any plugin that makes use of the Bukkit custom generator feature. If an author has implemented their own style that does NOT use the custom generator method [described here](http://forums.bukkit.org/threads/chunkgenerators-blockpopulators-faq.22795/), it may not work with MV. We will try and keep an updated page of [[Custom Generator Plugins]].

Once you've found a plugin you want to use, copy the jar of that plugin to your plugins folder. Then all that's left to do is type a single command:   
(For this example I've decided to use [BukkitFullOfMoon](https://github.com/Dinnerbone/BukkitFullOfMoon) which will generate a cratered moon world by @Dinnerbone).

`/mvcreate moon NORMAL -g BukkitFullOfMoon`

The `BukkitFullOfMoon` above is the plugin name. This plugin only has one generator, and it's defined correctly, so no `:GENID` is needed. Some plugins may contain multiple generators, in which case you would type this: (This next one I'm making up entirely...)

`/mvcreate land_lake NORMAL -g WaterWorlds:Lakes`

OR

`/mvcreate hell_lake NORMAL -g WaterWorlds:LavaLakes`

#### <a name="spacesnote"></a>\*\*\*A note about spaces in world names:
You should know that if you decide to use spaces in your world name that whenever people want to use `/mvtp`, `/mvmodify` or any command that takes the world name as a param, they will have to surround the name in quotes, like so:

`/mvtp "My world name with spaces"`

`/mvtp My world name with spaces` will NOT work.

[Back to Top](#top)

## <a name="import"></a>Import Command
#### Description:
Imports an existing world folder.
#### Usage:
`/mvimport {NAME} {ENV} [GENERATOR[:ID]]`
#### Examples:
`/mvimport my_world NORMAL`
`/mvimport my_hell NETHER`
`/mvimport my_cloud_world SKYLANDS`   
`/mvimport "My World with spaces in the name" NORMAL`[\*\*\*](#spacesnote)   
`/mvimport moon NORMAL -g BukkitFullOfMoon`
#### Aliases:
`/mvimport ...`   
`/mvi ...`   
`/mv import ...`
#### Permission:
`multiverse.world.import`   
**DOES** require OP
#### Details:
The import command is almost identical to the create command apart from the fact that it is used to import a world folder that already exists. Since the world already exists, you cannot apply a new seed to it, however currently you **MUST** provide the correct environment **AND** Generator for the imported world. If you do not, bad things will happen to your world. We are working to remove these requirements. For this command you do NOT need the `-g GENERATOR` and in fact you will receive an error message if you provide the `-g`.

Worlds in folders are a [todo item](https://github.com/Herocraft/Multiverse-Core/issues/34). When that item gets completed, this message should be removed.

[Back to Top](#top)

## <a name="reload"></a>Reload Command
#### Description:
Reloads worlds.yml and config.yml.
#### Usage:
`/mvreload`
#### Examples:
`/mvreload`
#### Aliases:
`/mvreload`   
`/mvr`   
`/mv reload`
#### Permission:
`multiverse.reload`   
**DOES** require OP
#### Details:
The reload command simply reads your `worlds.yml` and `config.yml` files. Any values currently loaded into memory will be replaced with the config values. These configs also get reloaded on plugin load/server restart, so there is no need to use if after one of those. Any value in `worlds.yml` can be modified in game by using the [`/mvmodify`](#modify) command

[Back to Top](#top)

## <a name="setspawn"></a>Set Spawn Command
#### Description:
Sets the respawn point for the current world.
#### Usage:
`/mvsetspawn`
#### Examples:
`/mvsetspawn`
#### Aliases:
`/mvsetspawn`   
`/mvss`   
`/mv set spawn`
#### Permission:
`multiverse.world.spawn.set`   
**DOES** require OP
#### Details:
The set spawn command does exactly what it sounds like. You can walk to where you want players to spawn, type `/mvsetspawn` and it's set. To go to the spawn you can use `/mvspawn`.

[Back to Top](#top)

## <a name="coord"></a>Coordinate Command
#### Description:
Displays your current coordinates.
#### Usage:
`/mvcoord`
#### Examples:
`/mvcoord`
#### Aliases:
`/mvcoord`   
`/mv coord`
#### Permission:
`multiverse.world.coord`   
Does **NOT** require OP
#### Details:
This command simply displays where you are and where you're looking. Useful for debugging.

[Back to Top](#top)

## <a name="teleport"></a>Teleport Command
#### Description:
Allows you to teleport to a different world.
#### Usage:
`/mvtp [PLAYER] {WORLD}`
#### Examples:
`/mvtp world`   
`/mvtp Rigby90 world_nether`
#### Aliases:
`/mvtp ...`   
`/mv tp ...`
#### Permission:
`multiverse.world.tp.self`   
`multiverse.world.tp.other`      
**DOES** require OP (for both self and other)
#### Details:
The teleport command allows you to teleport yourself or others to a specified world. There are 2 different permissions associated with this command, `self` and `other` allowing you to teleport yourself and others, respectively. Even if you have the `tp.other` permission, you can only teleport people to worlds where **YOU** can go yourself. This will allow you to teleport a player to a world that they themselves cannot go to, as long as you have the permission to do so.

[Back to Top](#top)

## <a name="who"></a>Who Command
#### Description:
Displays who is in which world(s).
#### Usage:
`/mvwho [WORLD]`
#### Examples:
`/mvwho`   
`/mvwho world_nether`
#### Aliases:
`/mvwho ...`   
`/mvw ...`   
`/mv who ...`
#### Permission:
`multiverse.world.list.who`         
Does **NOT** require OP
#### Details:
Displays who is currently in which worlds. If you want to see who is in a specific world, pass the world name in as the only parameter.

[Back to Top](#top)

## <a name="spawn"></a>Spawn Command
#### Description:
Teleports you to the spawn.
#### Usage:
`/mvspawn [PLAYER]`
#### Examples:
`/mvspawn`   
`/mvspawn lithium3141`
#### Aliases:
`/mvspawn ...`   
`/mvs ...`   
`/mv spawn ...`
#### Permission:
`multiverse.world.spawn.self`   
`multiverse.world.spawn.other`   
**DOES** require OP (for both self and other)
#### Details:
Allows you to teleport yourself (or another player) to the current world's spawn. If you want to teleport a player to a different world please see [`/mvtp`](#teleport). This command does tell the teleportee who teleported them, even if it was the console. This is done to prevent admin abuse.

[Back to Top](#top)

## <a name="unload"></a>Unload Command
#### Description:
Unloads a world from the Bukkit server.
#### Usage:
`/mvunload {WORLD}`
#### Examples:
`/mvunload world`
#### Aliases:
`/mvunload ...`   
`/mv unload ...`
#### Permission:
`multiverse.world.unload`   
**DOES** require OP
#### Details:
This command will **ONLY** unload the world from the server. It does **NOT** remove it from the Multiverse Configs OR delete the world folder.

See also: [`/mvremove`](#remove) and [`/mvdelete`](#delete)

[Back to Top](#top)

## <a name="remove"></a>Remove Command
#### Description:
Unloads a world from the Bukkit server and removes it from the MV configs.
#### Usage:
`/mvremove {WORLD}`
#### Examples:
`/mvremove world`
#### Aliases:
`/mvremove ...`   
`/mv remove ...`
#### Permission:
`multiverse.world.remove`   
**DOES** require OP
#### Details:
This command will unload the world from the server **AND** remove it from the Multiverse Configs. It will **NOT** delete the world folder.

See also: [`/mvunload`](#unload) and [`/mvdelete`](#delete)

[Back to Top](#top)

## <a name="delete"></a>Delete Command
#### Description:
Unloads a world from the Bukkit server, removes it from the MV configs **AND** _DELETES_ the world folder.
#### Usage:
`/mvdelete {WORLD}`
#### Examples:
`/mvdelete world`
#### Aliases:
`/mvdelete ...`   
`/mv delete ...`
#### Permission:
`multiverse.world.delete`   
**DOES** require OP
#### Details:
This command will destroy the life, universe and everything associated with the world you pass as a parameter. For this reason, this command requires `/mvconfirm`. Here is an example usage of `/mvdelete`

`/mvdelete world`

\*You now have 10 seconds to type `/mvconform` or the world will **NOT** be deleted.\*

See also: [`/mvunload`](#unload) and [`/mvremove`](#remove)

[Back to Top](#top)