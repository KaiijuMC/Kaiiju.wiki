# kaiiju.yml
## region-format
### format
`Default: ANVIL`  
Region file format used when saving on disk.  
**Available formats:**
* `ANVIL`: Minecraft default region format.
* `LINEAR`: Xymb linear format. Up to 50% less disk space in the OW/Nether and 95% in The End.

`LINEAR` is not compatible with `ANVIL`! You **MUST** [convert your map](https://github.com/xymb-endcrystalme/LinearRegionFileFormatTools).  
[Linear region format documentation](https://github.com/xymb-endcrystalme/LinearRegionFileFormatTools)
## region-format.linear
### compression-level
`Default: 1`  
ZSTD compression level. Should be between 1 and 22.  
Recommended levels: 1 / 3 / 6
## network
### send-null-entity-packets
`Default: true`  
If false server won't send null move entity packets.  
Recommended: `false` unless you have a plugin that requires true.
## lobotomize.animal
### enabled
`Default: false`  
If true, stuck animals will be lobotomized.  
You might want to set this to false, unless you have tons (3k+) of stuck animals.
### check-interval
`Default: 100`  
How many tick between each check.  
* Low value: checks takes more mspt. mobs are lobotomized and unlobotomized faster.
* High value: checks takes less mspt, but vanilla behaviour may be broken.
### check-can-jump
`Default: true`  
If true, animals that can escape while jumping won't not be lobotomized.  
Setting this to false might lead to incorrect mob behaviour.
### look-at-player
`Default: false`  
If true, stuck animals will still look at the player.
### float
`Default: true`  
If true, stuck animals will still float when in water.
## lobotomize.villager
### enabled
`Default: false`  
If true, stuck villager will be lobotomized.
### check-interval
`Default: 100`  
How many tick between each check.  
* Low value: checks takes more mspt. villagers are lobotomized and unlobotomized faster.
* High value: checks takes less mspt, but vanilla behaviour may be broken.
### check-can-jump
`Default: true`  
If true, villagers that can escape while jumping won't not be lobotomized.  
Setting this to false might lead to incorrect mob behaviour.
### check-on-bed
`Default: true`  
If true, villagers standing on bed won't be lobotomized.  
Setting this to false might break iron farms.
### check-action-block
`Default: true`  
If true, villagers with access to a bed or a job site block won't be lobotomized.  
Setting this to false might break iron farms and trading halls.