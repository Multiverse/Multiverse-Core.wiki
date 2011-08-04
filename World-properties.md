Here are the various properties of worlds that can be set in worlds.yml. Normally you should not have to edit this, but if you are an advanced user, you may. This is a typical plugin configuration file and follows the same syntax.

***NOTE***: Huge WIP.

#animals
##spawn
###Type
Boolean
###Description
If true, animals will spawn in this world.
###Example
`animals: true`

#environment
###Type
String
###Description
The type of environment this world is under. Can currently be SKYLANDS, NETHER, and NORMAL.
###Example
`environment: NORMAL`

#generator
###Type
String
###Description
The terrain generator for this world. This is optional. See the generator syntax for details.
###Example
`generator: NullTerrain`