## What is Multiverse-Core?
Multiverse-Core is a World management plugin. What this means is you can use it to create, delete and manage your different worlds in a Bukkit Server. See the [[Basic Multiverse Tutorial]] for a very brief overview!

## Why does it have the '-Core' at the end?
MultiVerse (note the capital V which is no longer in the name Multiverse-Core) was the old version, but a lot has changed. Multiverse-Core is a _part_ of the [Multiverse 2 package](https://github.com/Herocraft/Multiverse-Core/wiki/Plugins-of-Multiverse-2). What we decided to do was break up MultiVerse into [several smaller plugins](https://github.com/Herocraft/Multiverse-Core/wiki/Plugins-of-Multiverse-2). This way we avoid plugin conflicts. For example, if you, the server admin, want to use a different portal plugin because you think ours sucks, you now can install just [Multiverse-Core](https://github.com/Herocraft/Multiverse-Core/wiki).

## What happend to the rest of MultiVerse?
It has been divided into several plugins. See the [[Plugins of Multiverse 2]]

##Is there a way to have each world's inventories separate from each other?
Yes. MultiInv is a plugin designed for this purpose. http://forums.bukkit.org/threads/4742/

## How do I fix this error:
    20xx-xx-xx xx:xx:xx [SEVERE] Error occurred while enabling Multiverse-Core v2.0-bxxx (Is it up to date?): org.bukkit.plugin.PluginManager.recalculatePermissionDefaults(Lorg/bukkit/permissions/Permission;)
    java.lang.NoSuchMethodError: org.bukkit.plugin.PluginManager.recalculatePermissionDefaults(Lorg/bukkit/permissions/Permission;)
        at com.pneumaticraft.commandhandler.Command.addToParentPerms(Command.java:144)
        at com.pneumaticraft.commandhandler.Command.setPermission(Command.java:115)
        at com.pneumaticraft.commandhandler.Command.setPermission(Command.java:109)
        at com.onarandombox.MultiverseCore.commands.HelpCommand.<init>(HelpCommand.java:26)
        at com.onarandombox.MultiverseCore.MultiverseCore.registerCommands(MultiverseCore.java:233)
        at com.onarandombox.MultiverseCore.MultiverseCore.onEnable(MultiverseCore.java:149)
        at org.bukkit.plugin.java.JavaPlugin.setEnabled(JavaPlugin.java:126)
        at org.bukkit.plugin.java.JavaPluginLoader.enablePlugin(JavaPluginLoader.java:878)
        at org.bukkit.plugin.SimplePluginManager.enablePlugin(SimplePluginManager.java:272)
        at org.bukkit.craftbukkit.CraftServer.loadPlugin(CraftServer.java:162)
        at org.bukkit.craftbukkit.CraftServer.enablePlugins(CraftServer.java:146)
        at net.minecraft.server.MinecraftServer.e(MinecraftServer.java:284)
        at net.minecraft.server.MinecraftServer.a(MinecraftServer.java:271)
        at net.minecraft.server.MinecraftServer.init(MinecraftServer.java:148)
        at net.minecraft.server.MinecraftServer.run(MinecraftServer.java:335)
        at net.minecraft.server.ThreadServerApplication.run(SourceFile:422)

Upgrade your CraftBukkit to 1024+