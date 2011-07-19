## About PermissionsBucket
PermissionsBucket is the official bukkit plugin to manage permissions using the new permissions api. Other permission plugins will probably begin incorperating the api to manage your servers permissions, but for now the official plugin is what we have. Luckily, there is a bridge included with PermissionBucket to satisfy plugins still requesting Permissions 2.7/3.1 and will bridge those requests through and handle them. The bridge is not necessary for Multiverse 2 permissions.

## PermissionsBuckit config.yml
Setting up the permissions in the config is pretty straight forward. You may find it similar to pre-1000 permission plugins. Here is an example config file which includes some permissions for Multiverse 2:

    users:    
        myplayername:
            permissions:
            groups:
            - admin
    groups:
        default:
            permissions:
                permissions.build: false
                multiverse.core.tp.self: true
        admin:
            permissions:
                permissions.*: true
                multiverse.world.create: true
            inheritance:
            - default
    messages:
        build: '&cYou do not have permission to build here.'

With this setup, all users will have the ability to teleport themselves using the /mvtp command, while users assigned to the admin group will also have the ability create worlds. Notice also that the admin has `permissions.*: true` and therefore can use the PermissionsBukkit commands in game. This may be especially useful for Multiverse 2.

### MV2 Permissions
Unfortunately you can not currently set a permission node wildcard with multiverse like: `multiverse.*` in the config, so you must list out every individual permission that you need a group to have. This may change soon, but in the meantime While this may seem like a pain, there are luckily some simpler ways to handle this situation.

## Setting Permissions in game
Multiverse has the courtesy to show which permission node is needed for a command if you enter a /command and it fails due to permissions. Having this info readily available to you in the game can save you some time looking up the permission, and allow you to enter that permission into a group on the spot if need be. An admin can simply enter permissions in as you need them. For example you try to run `/mvlist` and oh my you dont have permission, but you will be notified that you need `multiverse.world.list` permission node. Entering 

    /permissions group setperm admin multiverse.world.list true

will add the permission to your admin group and viola! you have permission to use that command. MV has a lot of commands and permissions, so adding them in a need-to-use basis can sometimes be easier.

## Setting OP's
OP's by default have all the Multiverse permissions set to true. So the easiest way to give your admins all the Multiverse permissions is to just make them OP. Of course, this may not be the best option for everyone.