Here are the various properties of worlds that can be set in worlds.yml. Normally you should not have to edit this, but if you are an advanced user, you may. This is a typical plugin configuration file and follows the same syntax.

**NOTE**: Huge WIP.

##Animals Spawning

**Type:** `boolean`

**Description:** If true, animals will spawn in this world.

**Example:** `animals: true`

**In Game Usage:** `/mv modify set animals true`

## Environment
###Type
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
###Type
list of strings
###Description
People to blacklist from the world.
###Example
`worldblacklist: [ wankerface, bollocksbag, grieferman ]`

#blockblacklist
**REMOVED*** - if you have this, it is a leftover from MV1

#monsters
##spawn
###Type
boolean
###Description
Whether or not monsters can spawn in this world. If true, they may.
###Example
`spawn: true`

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
