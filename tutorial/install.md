#Introduction

Welcome. We're glad you're here at our humble little wiki. This is a _very_ brief installation guide as there isn't much to do!

##<a name="prereqs" href="#wiki-prereqs">•</a>Prerequisites
There are a few things to verify before installing multiverse.

---

###Required
---

Depending on what build of CraftBukkit you're running, you'll need the matching version of Multiverse. See the table below for  details:

<table>
<tr><th>CraftBukkit Version</th><th>Multiverse Version</th></tr>
<tr><td>1.8.1-1337</td><td><a href="http://dev.bukkit.org/server-mods/multiverse-core/files/20-2-1-b326/">2.1</a></td></tr>
<tr><td>1.0.1-R1</td><td><a href="http://dev.bukkit.org/server-mods/multiverse-core/files/21-2-2-ab/">2.2</a></td></tr>
<tr><td>1.1-R1</td><td><a href="http://ci.onarandombox.com/job/Multiverse-Core/">2.3-DEV</a></td></tr>
</table>

Multiverse 2.3 requires that you have __at least CraftBukkit 1.1-R1__ installed. To find out your version, go to your console (or in game) and type `version` (or `/version` if in-game). You will see something similar to this:

```none
...
XX:XX:XX [INFO] This server is running Craftbukkit version git-Bukkit-1.1-R1-b1818jnks (MC: 1.1) (Implementing API version 1.1-R1)
...
```

Look closely at the first line, near the end you can see __`b1064jnks`__ which can easily be translated to __1064__. There you have it, that's your CraftBukkit version. If that number is any less than __1060__ Multiverse 2 will basically explode. If you need to upgrade, you can find the [Latest Recommended Build Here](http://ci.bukkit.org/job/dev-CraftBukkit/Recommended/artifact/target/craftbukkit-0.0.1-SNAPSHOT.jar).

###Optional:
We highly recommend a permissions plugin. All testing occurs with [PermissionsBukkit](http://dev.bukkit.org/server-mods/permbukkit/), however you can use any plugin that implements the SuperPerms API. Here are a few others:

 - [bPerms](http://dev.bukkit.org/server-mods/bpermissions/)
 - [PermissionsBukkit](http://dev.bukkit.org/server-mods/permbukkit/)
 - [PEX](http://dev.bukkit.org/server-mods/permissionsex/)
 - [Privileges](http://dev.bukkit.org/server-mods/privileges/)

This guide (on the right) will take you through setting up permissions, but if you want to go there now, [click here](permissions).

---

## Step 1
Download the Multiverse-Core JAR from [The Multiverse 2 Jenkins](http://ci.onarandombox.com/job/Multiverse-Core/)

*__NOTE:__ We are working on getting a stable download for MV2 and CB 1.1-R1! Feel free to use the dev builds for now. They're quite stable.*

There is NO Zip package available. Multiverse-Core (and MV Plugins) will create default configs for you __on the first run__.

### Note: These links are broken. Bug @FernFerret to put the right links in!
__*Optional:__ Install the [Multiverse-Portals](http://bukkit.onarandombox.com/multiverse-portals/Multiverse-Portals.jar) or [Multiverse-NetherPortals](http://bukkit.onarandombox.com/multiverse-netherportals/Multiverse-NetherPortals.jar) plugins!

Place it in your plugins folder like so:
[[/images/install/step1.png]]

---

## Step 2
Start your server. That's it. Seriously. Now you should go check out the [[Basic Multiverse Tutorial]] or the Complete [[Command Reference]]!