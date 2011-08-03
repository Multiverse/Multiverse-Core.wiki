# Multiverse Command Reference


[an example][id]


If you're looking for the [Multiverse-Portals](https://github.com/Herocraft/Multiverse-Portals/wiki/Command-Reference) or [Multiverse-NetherPortals](https://github.com/Herocraft/Multiverse-NetherPortals/wiki/Command-Reference) Command References, click the links!

## [](#top)Index
1. [[Introduction|Command-Reference#intro]]
1. [[Help Command|Command-Reference#help]]
1. [[List Command|Command-Reference#list]]
1. [[Information Command|Command-Reference#info]]
1. [[Create Command|Command-Reference#create]]
1. [[Import Command|Command-Reference#import]]
1. [[Reload Command|Command-Reference#reload]]
1. [[Set Spawn Command|Command-Reference#setspawn]]
1. [[Coordinate Command|Command-Reference#coord]]
1. [[Teleport Command|Command-Reference#teleport]]
1. [[Who Command|Command-Reference#who]]
1. [[Spawn Command|Command-Reference#spawn]]
1. [[Unload Command|Command-Reference#unload]]
1. [[Remove Command|Command-Reference#remove]]
1. [[Delete Command|Command-Reference#delete]]
1. [[Confirm Command|Command-Reference#confirm]]
1. [[Purge Command|Command-Reference#purge]]
1. [[Modify Command|Command-Reference#modify]]
  * [[Set|Command-Reference#modify_set]]
  * [[Add|Command-Reference#modify_addremove]]
  * [[Remove|Command-Reference#modify_addremove]]
  * [[Clear|Command-Reference#modify_clear]]
1. [[Environment Command|Command-Reference#env]]
1. [[Sleep Command\(DISABLED\)|Command-Reference#sleep]]

## <a name="intro"></a>Introduction
In Multiverse 2, we have included a handy new help system. To access this help, simply type:

`[[/mv|Command-Reference#help]]`

In order to properly read this command reference, we'll walk through reading the "usage" of a command. 
#### Command Case
Whenever reading this wiki or the in game `/mv` help, you should remember that items in __ALL CAPPS__ should be replaced with a variable. Items in lowercase should be typed exactly how they appear. 
#### Optional vs. Required Params
Items inside square braces (`[]`) are __OPTIONAL__ where items inside curly braces (`{}`) are __REQUIRED__ 
#### Simple command example
Let's look at a simple one first:

`[[/mvinfo [WORLD]|Command-Reference#info]]`

This means that this command has one optional parameter, meaning you could type [`/mvinfo`](#info) __or__ [`/mvinfo world`](#info). Obviously the command will do different things with or without it's params. You can tell what those effects are by reading this wiki. 
#### Complex command example
Let's look at the most complex example:   
_NOTE: This is the most complex command in MV2 and in order to use it correctly, please refer to it's [[actual documentation|Command-Reference#create]]._

[[ ```/mvcreate {NAME} {ENV} -s [SEED] -g [GENERATOR[:ID]]``` |Command-Reference#create]]


At first you will notice that there are 2 required params, __NAME__ and __ENV__. Then you will see the flags afterwards. If you want to use a [[seed|World-Properties#seed]] you must add `-s gargamel` to the command string. If you want a [[generator|World-Properties#generator]] the same principle applies: `-g BukkitFullOfMoon`. Full examples of this command are located at the [[Create Command reference|Command-Reference#create]]

## [](#list)List Command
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
`multiverse.core.list`   
Does **NOT** require OP
#### Details:
The list command will only show you the worlds that you have access to enter. For example, if you are blacklisted in `sky` but not in `world` and `world_nether`, when you type `/mvlist` you would see:

    Worlds which you can view:
    world - NORMAL
    world_nether - NETHER

This allows you to have worlds that are completely unknown to people. Keep in mind though, if you're in a world that someone else cannot view, and you chat from it, your chat prefix would be of that world.

[[Back to Top|Command-Reference#top]]

## <a name="help"></a>Help Command
#### Description:
Displays the Multiverse help pages
#### Usage:
`/mv [FILTER] [PAGE #]`
#### Examples:
`/mv`   
`/mv 3`   
`/mvh del`   
`/mvh mod 2`
#### Aliases:
`/mv`   
`/mvh`   
`/mvhelp`   
`/mv help`   
`/mvsearch`   
`/mv search`
#### Permission:
`multiverse.help`   
Does **NOT** require OP
#### Details:
Displays an in game help menu for Multiverse. This will only show users commands they have access to. Use the optional integer parameter to indicate which page you would like to view. The total number of pages will be displayed once you use `/mv` for the first time.

The help command now supports searching! This means if you type `/mvh del` you will see a list of all commands whose `name`, `description`, `alias(s)` or `usage` contain 'del'. These results may be paged, depending on how long your search string, so  to see another page of a search simply do: `/mvh del 2`.

__NOTE:__ When searching, if you try: `/mv delete` you will see the help for the __Delete Command__. This is because you have hit the nail on the head with your search: you typed the exact name of a command! If you wish to __search__ for any commands that contain the word 'delete', use any of the other help aliases: `/mvh delete`, `/mvhelp delete`, `/mv help delete`...

The items in this Wiki are organized in the order they will appear in the help pages, except for the Help Command. It is assumed that you understand the usage of the command since you will have had to use it to show the help menu...

[[Back to Top|Command-Reference#top]]

## <a name="info"></a>Information Command
#### Description:
Displays information about the world you're in or the world you pass in.
#### Usage:
`/mvinfo [WORLD] [PAGE #]`
#### Examples:
`/mvinfo`   
`/mvinfo 2`   
`/mvinfo world`   
`/mvinfo world 2`
#### Aliases:
`/mvinfo ...`   
`/mvi ...`   
`/mv info ...`
#### Permission:
`multiverse.core.info`   
Does **NOT** require OP
#### Details:
The info command is currently __UNFINISHED__ it is primarily used so that you can tell the developers exactly how MV knows your world is configured. You can also use it to ensure that the world is behaving the way you want it to. Please consider this a debug command for right now.

__NOTE:__ This command has been finished. @fernferret will remove that message when he posts a screenshot of this in action.

[[Back to Top|Command-Reference#top]]

## <a name="create"></a>Create Command
#### Description:
Creates a new world and loads it.
#### Usage:
`/mvcreate {NAME} {ENV} -s [SEED] -g [GENERATOR[:ID]]`
#### Examples:
`/mvcreate my_world NORMAL`
`/mvcreate my_hell NETHER`
`/mvcreate my_cloud_world SKYLANDS`   
`/mvcreate "My World with spaces in the name" NORMAL`[[\*\*\*|Command-Reference#spacesnote]]   
`/mvcreate "My Seed World" NORMAL -s gargamel`[[\*\*\*|Command-Reference#spacesnote]]   
`/mvcreate "My Seed World" NORMAL -s "Seed With Spaces!"`[[\*\*\*|Command-Reference#spacesnote]]   
`/mvcreate moon NORMAL -g BukkitFullOfMoon`   
`/mvcreate "Custom world with a generator and an ID" NORMAL -g BukkitFullOfMoon:Dinnerbone`[[\*\*\*|Command-Reference#spacesnote]]   
`/mvcreate "Custom generator world with seed" NORMAL -g BukkitFullOfMoon:Dinnerbone -s gargamel`[[\*\*\*|Command-Reference#spacesnote]]   
#### Aliases:
`/mvcreate ...`   
`/mvc ...`   
`/mv create ...`
#### Permission:
`multiverse.core.create`   
**DOES** require OP
#### Details:
The create command allows you to add new worlds to your server thus allowing many different worlds of many different types. Each world has many properties that you can edit and tweak. Please see the [[World Properties]] page for information on each of these settings. In addition, you can modify worlds **in game** by using the [[`/mvmodify`|Command-Reference#modify]] command. Please see the appropriate section below for [[Seeds|World-Properties#seeds]] or [[Custom Generators|World-Properties#generators].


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

[[Back to Top|Command-Reference#top]]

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
`multiverse.core.import`   
**DOES** require OP
#### Details:
The import command is almost identical to the create command apart from the fact that it is used to import a world folder that already exists. Since the world already exists, you cannot apply a new seed to it, however currently you **MUST** provide the correct environment **AND** Generator for the imported world. If you do not, bad things will happen to your world. We are working to remove these requirements. For this command you do NOT need the `-g GENERATOR` and in fact you will receive an error message if you provide the `-g`.

Worlds in folders are a [todo item](https://github.com/Herocraft/Multiverse-Core/issues/34). When that item gets completed, this message should be removed.

[[Back to Top|Command-Reference#top]]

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

[[Back to Top|Command-Reference#top]]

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
`multiverse.core.spawn.set`   
**DOES** require OP
#### Details:
The set spawn command does exactly what it sounds like. You can walk to where you want players to spawn, type `/mvsetspawn` and it's set. To go to the spawn you can use `/mvspawn`.

[[Back to Top|Command-Reference#top]]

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
`multiverse.core.coord`   
Does **NOT** require OP
#### Details:
This command simply displays where you are and where you're looking. Useful for debugging.

[[Back to Top|Command-Reference#top]]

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
`multiverse.core.tp.self`   
`multiverse.core.tp.other`      
**DOES** require OP (for both self and other)
#### Details:
The teleport command allows you to teleport yourself or others to a specified world. There are 2 different permissions associated with this command, `self` and `other` allowing you to teleport yourself and others, respectively. Even if you have the `tp.other` permission, you can only teleport people to worlds where **YOU** can go yourself. This will allow you to teleport a player to a world that they themselves cannot go to, as long as you have the permission to do so.

[[Back to Top|Command-Reference#top]]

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
`multiverse.core.list.who`         
Does **NOT** require OP
#### Details:
Displays who is currently in which worlds. If you want to see who is in a specific world, pass the world name in as the only parameter.

[[Back to Top|Command-Reference#top]]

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
`multiverse.core.spawn.self`   
`multiverse.core.spawn.other`   
**DOES** require OP (for both self and other)
#### Details:
Allows you to teleport yourself (or another player) to the current world's spawn. If you want to teleport a player to a different world please see [`/mvtp`](#teleport). This command does tell the teleportee who teleported them, even if it was the console. This is done to prevent admin abuse.

[[Back to Top|Command-Reference#top]]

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
`multiverse.core.unload`   
**DOES** require OP
#### Details:
This command will **ONLY** unload the world from the server. It does **NOT** remove it from the Multiverse Configs OR delete the world folder.

See also: [`/mvremove`](#remove) and [`/mvdelete`](#delete)

[[Back to Top|Command-Reference#top]]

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
`multiverse.core.remove`   
**DOES** require OP
#### Details:
This command will unload the world from the server **AND** remove it from the Multiverse Configs. It will **NOT** delete the world folder.

See also: [`/mvunload`](#unload) and [`/mvdelete`](#delete)

[[Back to Top|Command-Reference#top]]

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
`multiverse.core.delete`   
**DOES** require OP
#### Details:
This command will destroy the life, universe and everything associated with the world you pass as a parameter. For this reason, this command requires [`/mvconfirm`](#confirm). Here is an example usage of `/mvdelete`

`/mvdelete world`

\*You now have 10 seconds to type [`/mvconfirm`](#confirm) or the world will **NOT** be deleted.\*

See also: [`/mvconfirm`](#confirm), [`/mvunload`](#unload) and [`/mvremove`](#remove)

[[Back to Top|Command-Reference#top]]

## <a name="confirm"></a>Confirm Command
#### Description:
Confirms an action that could destroy the life, the universe and everything.
#### Usage:
`/mvconfirm`
#### Examples:
`/mvconfirm`
#### Aliases:
`/mvconfirm`
#### Permission:
`multiverse.core.confirm`   
**DOES** require OP
#### Details:
This command will confirm a requested action. See the [`/mvdelete`](#delete) command for an example use. If you fire up your server and type `/mvconfirm`, nothing will happen.

See also: [`/mvdelete`](#delete)

[[Back to Top|Command-Reference#top]]

## <a name="purge"></a>Purge Command
#### Description:
Removes the specified entities from the specified worlds
#### Usage:
`/mvpurge [WORLD|all] {all|animals|monsters|MOBNAME}`
#### Examples:
`/mvpurge all`   
`/mvpurge world all`   
`/mvpurge all all`   
`/mvpurge world CREEPER`
`/mvpurge world CREEPER,PIG,ZOMBIE`      
`/mvpurge all monsters`
#### Aliases:
`/mvpurge`
`/mv purge`
#### Permission:
`multiverse.core.purge`   
**DOES** require OP
#### Details:
The Purge command allows you to remove all of a specified type of entity from a world. Understand that if the spawn rules allow the purged type of mob to spawn, they'll populate almost instantly after the purge. This is used to clear out any remaining mobs from a setting change or if a user abuses a mob spawn command (Like the `/adopt` command from the awesome WolfPound plugin).

If you specify the first parameter as `all` All worlds will be purged of the specified mob type. You are allowed to specify multiple mob types. Feel free to mix monsters and animals.

[[Back to Top|Command-Reference#top]]

## <a name="modify"></a>Modify Command
#### Description:
The modify command has been documented as 4 separate commands. Please see the links below.
#### Usage:
[`/mvmodify set ...`](#modify_set)   
[`/mvmodify add ...`](#modify_addremove)   
[`/mvmodify remove ...`](#modify_addremove)   
[`/mvmodify clear ...`](#modify_clear)

[[Back to Top|Command-Reference#top]]

## <a name="modify_set"></a>Modify Command (Set)
#### Description:
Modifies a world's variable
#### Usage:
`/mvmodify set {PROPERTY} {VALUE} [WORLD]`
#### Examples:
`/mvmodify set animals false`   
`/mvmodify set pvp true world`
#### Aliases:
`/mvmodify set ...`   
`/mv modify set ...`   
`/mvm set ...`   
`/mvmset ...`
#### Permission:
`multiverse.core.modify`   
**DOES** require OP
#### Details:
The modify command lets you set the variables for your Multiverse worlds in game without needing to ever edit a config file. The `set` command sets a non-array value. An example would be turning animal spawning on, or setting the world scale to 2. The PROPERTY value that is required for this command must be one of the values listed below. If you do not specify a world, the current world will be used. A world is __required__ from the console.

##### Variables you can set:

* alias - String
* color - String
  - Must be one of these: `AQUA, BLACK, BLUE, DARKAQUA, DARKBLUE, DARKGRAY, DARKGREEN, DARKPURPLE, DARKRED, GOLD, GRAY, GREEN, LIGHTPURPLE, RED, YELLOW, WHITE`
* animals - Boolean
* monsters - Boolean
* pvp - Boolean
* scale/scaling - Double
* price - How much it costs to enter the world. Enter 0 for free
* currency/curr - What it costs to enter the world in the form of an Item ID (-1 to use the econ plugin you have installed)
* respawn - String
  - This value can either be the Name of a world or the Alias of that world. Space CAN be used.

See the [[World Properties]] page for more detail on these variables.

The second item is the type required. This means you cannot do `/mvmodify set scale fish` or `/mvmodify set animals 7`

#####A note about animals and monsters:
The `animals` and `monsters` values when used with `set` will set the overall spawn behavior of animals/monsters. If you have any monsters in the `monsters` list and you `/mvmodify set monsters true` you're saying:   "I want monsters to spawn, __except__ the ones in the monsters list"

See also: [`/mvmodify {add|remove}`](#modify_addremove) and [`/mvmodify clear`](#mvmodify_clear)

[[Back to Top|Command-Reference#top]]

## <a name="modify_addremove"></a>Modify Command (Add/Remove)
#### Description:
Adds or Removes a value to a world's property
#### Usage:
`/mvmodify {add|remove} {VALUE} {PROPERTY} [WORLD]`
#### Examples:
`/mvmodify add creeper monsters`   
`/mvmodify remove sheep animals world_nether`
#### Aliases:
`/mvmodify {add|remove} ...`   
`/mv modify {add|remove} ...`   
`/mvm add|remove} ...`   
`/mvmadd ...`   
`/mvmremove ...`
#### Permission:
`multiverse.core.modify`   
**DOES** require OP
#### Details:
The modify command lets you add or remove values in each world without needing to ever edit a config file. The `add` and `remove` sub-commands allow you to add and remove values from variables that contain lists, such as player white lists or which animals are allowed to spawn. If you do not specify a world, the current world will be used. A world is __required__ from the console.

##### Variables you can add to or remove from:

* worldblacklist - String: What worlds can you not go to from here.
* animals - String
* monsters - String

See the [[World Properties]] page for more detail on these variables.

The second item is the type required. This means you cannot do `/mvmodify add fernferret blockblacklist

#####A note about animals and monsters:
The `animals` and `monsters` values when used with `add` or `remove` will add or remove __specific__ animals/monsters. If you have the monsters (the boolean one that you can use `set` with) set to true and then add monsters to the list using `/mvmodify add` You are saying "I want monsters to spawn, __except__ the ones in the monsters list"

See also: [`/mvmodify set`](#modify_set) and [`/mvmodify clear`](#modify_clear)

[[Back to Top|Command-Reference#top]]

## <a name="modify_clear"></a>Modify Command (Clear)
#### Description:
Clears all values from a list property
#### Usage:
`/mvmodify clear {PROPERTY} [WORLD]`
#### Examples:
`/mvmodify clear playerwhitelist`   
`/mvmodify clear monsters world_nether`
#### Aliases:
`/mvmodify clear ...`   
`/mv modify clear ...`   
`/mvm clear ...`   
`/mvmclear ...`
#### Permission:
`multiverse.core.modify`   
**DOES** require OP
#### Details:
The modify command lets you clear an entire list without having to use a bunch of `/mvmremove ...` commands. If you do not specify a world, the current world will be used. A world is __required__ from the console.

##### Variables you can clear:

* worldblacklist
* animals
* monsters

See the [[World Properties]] page for more detail on these variables.

See also: [`/mvmodify set`](#modify_set) and [`/mvmodify {add|remove}`](#modify_addremove)

[[Back to Top|Command-Reference#top]]

## <a name="env"></a>Environment Command
#### Description:
Displays the valid environments.
#### Usage:
`/mvenv`
#### Examples:
`/mvenv`
#### Aliases:
`/mvenv`   
`/mv env`
#### Permission:
`multiverse.core.list.environments`   
Does **NOT** require OP
#### Details:
Displays all valid environments that this Bukkit server knows about.

[[Back to Top|Command-Reference#top]]

## <a name="sleep"></a>Sleep Command \*\*WARNING: THIS COMMAND MAY GO AWAY!!!\*\*
#### Description:
Takes you to the last bed you slept in.
#### Usage:
`/mv sleep`
#### Examples:
`/mv sleep`
#### Aliases:
`/mv sleep`
#### Permission:
`multiverse.sleep`   
**DOES** require OP
#### Details:
Takes you to the last bed you slept in.

[[Back to Top|Command-Reference#top]]