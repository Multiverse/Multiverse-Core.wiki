## <a name="top"></a>Index
1. [Introduction](#intro)
2. [List Command](#list)
2. [Information Command](#info)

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

At first you will notice that there are 2 required params, __NAME__ and __ENV__. Then you will see the flags afterwards. If you want to use a seed you must add `-s gargamel` to the command string. If you want a generator the same principle applies: `-g BukkitFullOfMoon`. Full examples of this command are located within it's reference

## <a name="list"></a>List Command
#### Description:
Displays a listing of all worlds that you can enter.
#### Usage:
`/mvlist`
#### Example:
`/mvlist`
#### Aliases:
`/mvlist`   
`/mvl`   
`/mv list`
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
`/mvinfo`   
`/mvi`   
`/mv info`
#### Permission:
`multiverse.world.info`   
Does **NOT** require OP
#### Details:
The info command is currently __UNFINISHED__ it is primarily used so that you can tell the developers exactly how MV knows your world is configured. You can also use it to ensure that the world is behaving the way you want it to. Please consider this a debug command for right now.

[Back to Top](#top)