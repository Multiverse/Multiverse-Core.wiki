## Multiverse 2 Core Config
Go to youtube.com/menootherminecraft for more info
Here is the default config that ships with MV2. Note the version number at the bottom. We will (try to) update this page with newer configs when they ship.

### Make sure you're up to date
If you type `/mv version` a version string will be dumped to the cosole, in it you will see a line:

```
...
XX:XX:XX [INFO] [Multiverse-Core] [Multiverse-Core] Dumping Config Values: (version 2.7)
...
```

This is the current version of your config. If it does not match the version in the example, please [grab an updated version of Multiverse-Core](http://ci.onarandombox.com/job/Multiverse-Core).

## Multiverse 2 Core Sample Config
```
# If this is set to true, we will prefix the chat with
# a colorful world alias if it's present. If not, we simply
# show the world's name in white. If this is false Multiverse
# won't touch your chat
worldnameprefix: true

# If value is set to false, Multiverse will NOT enforce
# world access permissions
enforceaccess: false

# If this is set to true, users will be notified of what permission(s)
# they lack to perform an action in Multiverse. If this is false,
# they are denied silently.
displaypermerrors: true

# If this is set to true, Multiverse will enforce access permissions
# for all plugins, not just Multiverse.
teleportintercept: true

# If true, this will ensure players, on first spawn, go to the spawn
# that you've set with Multiverse. Set to false if you use another
# spawn plugin.
firstspawnoverride: true

# This is the world you want players to spawn in. It does *NOT*
# have to be the world in server.properties!
firstspawnworld: world

# How long to leave in between sending a message to the player.
# In Milliseconds - Default is '5000' which is 5 Seconds.
messagecooldown: 5000

# How fast are people allowed to use /MVTP (NOT YET IMPLEMENTED)
# In Milliseconds - Default is '5000' which is 5 Seconds.
# teleportcooldown: 5000 - NOT YET IMPLEMENTED


# This just signifies the version number so we can see what version of config you have.
# NEVER TOUCH THIS VALUE
version: 2.7
```