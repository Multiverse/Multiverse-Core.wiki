## <a name="top"></a>Index
1. [Introduction](#intro)
2. [List Command](#list)
3. [Information Command](#info)
4. [Create Command](#create)

## <a name="intro"></a>Introduction
In Multiverse 2, we have included a handy new help system. To access this help, simply type:

`/mv`

In order to properly read this command reference, we'll walk through reading the "usage" of a command. 
#### Command Case
Whenever reading this wiki or the ingame `/mv` help, you should remember that items in __ALL CAPPS__ should be replaced with a variable. Items in lowercase should be typed exactly how they appear. 
#### Optional vs. Required Params
Items inside square braces (`[]`) are __OPTIONAL__ where items inside curly braces (`{}`) are __REQUIRED__ 
#### Simple command example
Let's look at a simple one first:

`/mvinfo [WORLD]`

This means that this command has one optional parameter, meaning you could type `/mvinfo` __or__ `/mvinfo world`. Obviously the command will do different things with or without it's params. You can tell what those effects are by reading this wiki. 
#### Complex command example
Let's look at the most complex example:   
_NOTE: This is the most complex command in MV2 and in order to use it correctly, please refer to it's actual documentation._

`/mvcreate {NAME} {ENV} -s [SEED] -g [GENERATOR[:ID]]`

At first you will notice that there are 2 required params, __NAME__ and __ENV__. Then you will see the flags afterwards. If you want to use a seed you must add `-s gargamel` to the command string. If you want a generator the same principle applies: `-g BukkitFullOfMoon`. Full examples of this command are located at the [Create Command reference](#create)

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
`/mvcreate "My World with spaces in the name" NORMAL`[*](#spacesnote)   
`/mvcreate "My Seed World" NORMAL -s gargamel`[*](#spacesnote)   
`/mvcreate "My Seed World" NORMAL -s "Seed With Spaces!"`[*](#spacesnote)   
`/mvcreate moon NORMAL -g BukkitFullOfMoon`   
`/mvcreate "Custom world with a generator and an ID" NORMAL -g BukkitFullOfMoon:Dinnerbone`   
`/mvcreate "Custom generator world with seed" NORMAL -g BukkitFullOfMoon:Dinnerbone -s gargamel`   
#### Aliases:
`/mvcreate ...`   
`/mvc ...`   
`/mv create ...`
#### Permission:
`multiverse.world.create`   
**DOES** require OP
#### Details:
The create command allows you to add new worlds to your server thus allowing many different worlds of many different types. Each world has many properties that you can edit and tweak. Please see the [[World Properties]] page for information on each of these settings. In addition, you can modify worlds **ingame** by using the `/mvmodify` command. Please see the appropreate section below for [Seeds](#seeds) or [Custom Generators](#generators).


##### Required Params
When you are going to create a new world you MUST specify a name and environment. Valid environments can be seen by using `/mvenv`. Your world names CAN have spaces.[*](#spacesnote)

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

#### <a name="spacesnote"></a>A note about spaces in world names:
You should know that if you decide to use spaces in your world name that whenever people want to use `/mvtp`, `/mvmodify` or any command that takes the world name as a param, they will have to surround the name in quotes, like so:

`/mvtp "My world name with spaces"`

`/mvtp My world name with spaces` will NOT work.

[Back to Top](#top)