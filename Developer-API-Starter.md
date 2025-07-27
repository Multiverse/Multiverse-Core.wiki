> [!IMPORTANT]  
> The WIKI is now moved to https://mvplugins.org

This document outlines the basics of how plugin developers can read and modify Multiverse data to enhance world management on their server.


## Adding Multiverse-Core to your project
All Multiverse modules are hosted on our very own [nexus repository](https://repo.onarandombox.com/).

Replace the [MODULE] placeholders with the various Multiverse modules:
* Core
* Inventories
* Portals
* NetherPortals
* SignPortals

As for the version, use the latest release version based on their respective Bukkit site.

### Maven
```xml
<repositories>
    <repository>
        <id>OnARandomBox</id>
        <url>https://repo.onarandombox.com/content/groups/public/</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.onarandombox.multiverse[MODULE]</groupId> <!-- Don't forget to replace this -->
        <artifactId>multiverse-[module]</artifactId> <!-- Replace this as well -->
        <version>[version]</version> <!-- This too -->
        <scope>provided</scope>
    </dependency>
</dependencies>
```

Example
```xml
<dependencies>
    <dependency>
        <groupId>com.onarandombox.multiversecore</groupId>
        <artifactId>multiverse-core</artifactId>
        <version>4.3.14</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

### Gradle
```gradle
repositories {
    maven { url = "https://repo.onarandombox.com/content/groups/public/" }
}

dependencies {
    compileOnly 'com.onarandombox.multiverse[module]:multiverse-[module]:[version]'
}
```

### Gradle (Kotlin DSL)
```kotlin
repositories {
    maven("https://repo.onarandombox.com/content/groups/public/")
}

dependencies {
    compileOnly("com.onarandombox.multiverse[module]:multiverse-[module]:[version]")
}
```
Example
```kotlin
repositories {
    maven("https://repo.onarandombox.com/content/groups/public/")
}

dependencies {
    compileOnly("com.onarandombox.multiversecore:multiverse-core:4.3.14")
}
```
### Manual
If you wish to download the dependency to classpath, you can do the following:
1. Navigate to https://repo.onarandombox.com/content/groups/public/com/onarandombox/.
1. Click into the directory of the Multiverse modules you wish to have.
1. Select the `Multiverse-[MODULE]-[VERSION].jar`.

## Getting the Multiverse plugin instances
Multiverse-Core:
```java
MultiverseCore core = (MultiverseCore) Bukkit.getServer().getPluginManager().getPlugin("Multiverse-Core");
```

Multiverse-Inventories
```java
MultiverseInventories inventories = (MultiverseInventories) Bukkit.getServer().getPluginManager().getPlugin("Multiverse-Inventories");
```

Multiverse-Portals
```java
MultiversePortals portals = (MultiversePortals) Bukkit.getServer().getPluginManager().getPlugin("Multiverse-Portals");
```

Multiverse-NetherPortals
```java
MultiverseNetherPortals netherportals = (MultiverseNetherPortals) Bukkit.getServer().getPluginManager().getPlugin("Multiverse-NetherPortals");
```

## Useful information

### Make sure Multiverse is loaded
To ensure that getting the plugin instance of Multiverse does not result in an NPE, for all the modules you use, you need to add them as `depend` or `softdepend` in [`plugins.yml`](https://bukkit.gamepedia.com/Plugin_YAML). As example as follows:
```yaml
name: FlyPerms
main: dev.benergy10.flyperms
authors: benwoo1110
softdepend: ['Multiverse-Core', 'Multiverse-Inventories']
```
It is also possible to listen to [`PluginEnableEvent`](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/server/PluginEnableEvent.html) and [`PluginDisableEvent`](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/server/PluginDisableEvent.html) to detect when a Multiverse module is enabled/disabled.

### Next steps
We have curated a bunch of common usages for the various multiverse modules:
* [Multiverse-Core API Usage](API-Usages)
* [Multiverse-Inventories API Usage](API-Usages-(Inventories))
* [Multiverse-Portals API Usage](API-Usages-(Portals))
* [Multiverse-NetherPortals API Usage](API-Usages-(NetherPortals))

### Plugins that uses MV's API
* https://github.com/benwoo1110/Multiverse-CommandDestination
* https://github.com/benwoo1110/Multiverse-Patches

### Questions/Help
Feel free to join our [discord](https://discord.gg/NZtfKky) or [open an issue](https://github.com/Multiverse/Multiverse-Core/issues/new/choose), people who can help will reply ;)