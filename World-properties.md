Here are the various properties of worlds that can be set in `worlds.yml`. __Normally you should not have to edit this__, but if you are an advanced user, you may. This is a typical plugin configuration file and follows the same syntax. __All of these settings can be changed from in-game__ using [[Modify Command|Command-Reference#modify]]

**NOTE**: Huge WIP.
## Index
1. [[Animals|World-Properties#animals]]
1. [[Monsters|World-Properties#monsters]]
1. [[Environment|World-Properties#env]]
1. [[Generators|World-Properties#generator]]
1. [[World Fees|World-Properties#money]]
1. [[PVP|World-Properties#pvp]]
1. [[Alias|World-Properties#alias]]
1. [[Scaling|World-Properties#scaling]]
1. [[Respawn World|World-Properties#respawn]]

## <a href="animals"></a>Animals
### Spawning
The overall control of the spawning of animals on a world. If true, animals (pigs, chickens, cows and squids) will spawn in this world.

**Type:**   
`boolean`

### Exceptions
Exemptions allow you to say 'I want animals to spawn, but **NOT** sheep.' The coolest part about exemptions is the fact that they simply negate the `spawn` value. This concept may seem a bit complex at first, but you can use it to do some really cool things.

**Type:**   
`List<String>`

#### EXAMPLE: A world with ONLY pigs:

    animals:
        spawn: false
        exemptions:
        - pig

You should read this as "Animals __can not__ spawn __except__ for pigs."

#### EXAMPLE: A world with NO pigs:

    animals:
        spawn: true
        exemptions:
        - pig

You should read this as "Animals __can__ spawn __except__ for pigs."

**In Game Usage:**   
`[[/mv modify set animals true|Command-Reference#modify_set]]`- Enables animal spawning in the current world.   
`[[/mv modify set animals false|Command-Reference#modify_set]]`- Disables animal spawning in the current world.   
`[[/mv modify add pig animal|Command-Reference#modify_set]]` - Adds the animal type `pig` to the exemption list.   
`[[/mv modify remove pig animals|Command-Reference#modify_set]]` - Removes the animal type `pig` to the exemption list.   
`[[/mv modify clear animals|Command-Reference#modify_set]]` - Clears the animal exemption list.

## <a href="monsters"></a>Monsters
### Spawning
The overall control of the spawning of monsters on a world. If true, monsters (anything not in the animals list above) will spawn in this world. If the spawn variable is set to true, __regardless of the exemptions__, players health will not regenerate.

TODO: Write note about the `config.yml` value `disableautoheal`.

**Type:**   
`boolean`

### Exceptions
Exemptions allow you to say 'I want monsters to spawn, but **NOT** creepers.' The coolest part about exemptions is the fact that they simply negate the `spawn` value. This concept may seem a bit complex at first, but you can use it to do some really cool things.

**Type:**   
`List<String>`

#### EXAMPLE: A world with ONLY creepers:

    monsters:
        spawn: false
        exemptions:
        - creeper

You should read this as "Monsters __can not__ spawn __except__ for creepers."

#### EXAMPLE: A world with NO creepers:

    monsters:
        spawn: true
        exemptions:
        - creeper

You should read this as "Animals __can__ spawn __except__ for pigs."

**In Game Usage:**   
`[[/mv modify set monsters true|Command-Reference#modify_set]]`- Enables monster spawning in the current world (and disables auto-heal).   
`[[/mv modify set monsters false|Command-Reference#modify_set]]`- Disables monster spawning in the current world (and enables auto-heal).   
`[[/mv modify add creeper monsters|Command-Reference#modify_set]]` - Adds the monster type `creeper` to the exemption list.   
`[[/mv modify remove creeper monsters|Command-Reference#modify_set]]` - Removes the monster type `creeper` to the exemption list.   
`[[/mv modify clear monsters|Command-Reference#modify_set]]` - Clears the monster exemption list.

## Environment
Type
String
###Description
The type of environment this world is under. Can currently be SKYLANDS, NETHER, and NORMAL.
###Example
`environment: NORMAL`

## Generator
###Type
String
###Description
The terrain generator for this world. This is optional. See the generator syntax for details.
###Example
`generator: NullTerrain`

#entryfee
##amount
###Type
float
###Description
Amount of currency you wish to charge for entry to this world.
###Example
`amount: 50.0`

##currency
###Type
integer
###Description
Type of currency you wish to charge (item ID). Set to -1 if you are using an economy plugin.
###Example
This would set the currency to bedrock:
`currency: 7`

#pvp
###Type
boolean
###Description
Whether or not players may harm each other in this world. If set to true, they may.
###Example
`pvp: true`

#alias
##name
###Type
string
###Description
**THE** alias for the world. There may only be one. Use for giving worlds friendly names as opposed to their normal names.
###Example
`name: elizaworld`

##color
###Type
string
###Description
Color[sic] to use for this world for the prefix in the chat. Must be a valid minecraft colour value.
###Example
`color: white`
###Future
`colour` may be added as an alias for `color`

#worldblacklist
**Type:**   
list of strings

**Description:***   
People to blacklist from the world.

**Example:**   
`worldblacklist: [ wankerface, bollocksbag, grieferman ]`

#seed
###Type
string
###Description
The seed for this world. Do not change unless you are aware of the consequences of doing so (**WILL** cause chunk errors!).
###Example
`seed: 'gargamel'`

#scale
###Type
float
###Description
Scaling of worlds when using Multiverse-NetherPortals. See [the Multiverse-Netherportals documentation](https://github.com/Herocraft/Multiverse-NetherPortals/wiki/Simple-tutorial) for how this works.

#scaling
**REMOVED** - renamed to scale in MV2. If you have this, it is a leftover from MV1.

#respawnworld
###Type
string
###Description
The world you will respawn to if you die in this world.
###Example
`respawnworld: 'hellplanet'`

#tempspawn
**REMOVED** - If you have this, it is a leftover from MV1.
