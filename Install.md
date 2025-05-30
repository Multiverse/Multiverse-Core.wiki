# Installation

> [!IMPORTANT]  
> The WIKI is now moved to https://mvplugins.org/core/fundamentals/installation/

<table width="100%"><tr><td><h3><center>
Installation -> [[Basics]] -> [[Permissions]] -> [[Command Reference]]
</center></h3></td></tr></table>

Welcome. We're glad you're here at our humble little wiki. This is a _very_ brief installation guide as there isn't much to do!

For an English language video tutorial [check here](http://www.youtube.com/watch?v=CN0MA_TykSk) - thanks to Koz4Christ

For a Spanish language video tutorial [check here](http://www.youtube.com/watch?v=VJYISGaFuCw) - thanks to LastWishSpain

## Prerequisites
<!--There are a few things to verify before installing Multiverse.-->
* When running other Multiverse modules (such as Portals, SignPortals, Inventories), ensure they're all on the same version. For example, Multiverse-Portals 4.0.0 should be run with Multiverse-Core.

<!--
## Required Prerequisites
Depending on what build of CraftBukkit you're running, you'll need the matching version of Multiverse. See the table below for  details:

<center><table>
<tr><th>CraftBukkit Version</th><th>Multiverse Version</th></tr>
<tr><td>1.8.1-1337</td><td><a href="http://dev.bukkit.org/server-mods/multiverse-core/files/20-2-1-b326/">2.1</a></td></tr>
<tr><td>1.0.1-R1</td><td><a href="http://dev.bukkit.org/server-mods/multiverse-core/files/21-2-2-ab/">2.2</a></td></tr>
<tr><td>1.1-R3</td><td><a href="http://dev.bukkit.org/server-mods/multiverse-core/files/22-2-3-ab/">2.3</a></td></tr>
<tr><td>1.1-R4</td><td><a href="http://dev.bukkit.org/server-mods/multiverse-core/files/22-2-3-ab/">2.3</a></td></tr>
<tr><td>1.1-R5-SNAPSHOT</td><td><a href="http://ci.onarandombox.com/job/Multiverse-Core/">2.4-DEV</a></td></tr>
</table></center>

To find out your version, go to your console (or in game) and type `version` (or `/version` if in-game). You will see something similar to this:

```none
...
XX:XX:XX [INFO] This server is running Craftbukkit version git-Bukkit-1.1-R1-b1818jnks (MC: 1.1) (Implementing API version 1.1-R1)
...
```

Look closely at the first line, near the end you can see `Implementing API version 1.1-R1` which tells you what version of the Bukkit you're on. If you _only_ see `1.1-R1`, then you're on a **release**. If you see `1.1-R1-SNAPSHOT`, then you're on a **development** build. There you have it, that's your CraftBukkit version, just match it to the table above.

---
-->
## Optional Prerequisites
We highly recommend a permissions plugin. You can use any plugin that implements the SuperPerms API. Here are some known working permission plugins (as of 6/16/2019):
<!-- Outdated:
 - [bPerms](http://dev.bukkit.org/server-mods/bpermissions/)
 - [GroupManager](http://dev.bukkit.org/server-mods/groupmanager/)
 - [PermissionsBukkit](http://dev.bukkit.org/server-mods/permbukkit/)
 - [Privileges](http://dev.bukkit.org/server-mods/privileges/)
-->
 - [LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/) (recommended)
 - [PermissionsEx](https://dev.bukkit.org/projects/permissionsEx)

This guide (on the right) will take you through setting up permissions, but if you want to go there now, [click here](permissions).
## Step 1
Grab the jar.
Download the Multiverse-Core JAR from the [release site](http://dev.bukkit.org/projects/multiverse-core/files/) or grab a dev build from [the Multiverse 2 Jenkins](http://ci.onarandombox.com/job/Multiverse-Core/)

There is NO Zip package available. Multiverse-Core (and MV Plugins) will create default configs for you __on the first run__.

__*Optional:__ Install the [Multiverse-Portals](https://github.com/Multiverse/Multiverse-Core/wiki/Install-(Portals)) or [Multiverse-NetherPortals](https://github.com/Multiverse/Multiverse-Core/wiki/Install-(NetherPortals)) plugins!

Place it in your plugins folder like so:
[[/images/install/step1.png]]

---

## Step 2
Start your server. That's it. Seriously.
<table width="100%"><tr><td><h3><center>
Installation -> [[Basics]] -> [[Permissions]] -> [[Command Reference]]
</center></h3></td></tr></table>