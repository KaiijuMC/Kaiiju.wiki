# kaiiju.yml
# GLOBAL CONFIGURATION
## network
### send-null-entity-packets
`Default: true`  
If false server won't send null move entity packets.  
Recommended: `false` unless you have a plugin that requires true.
### alternate-keepalive
`Default: false`  
Purpur alternate keepalive. 
Enabling this sends a keepalive packet once per second to a player, and only kicks for timeout if none of them were responded to in 30 seconds. Responding to any of them in any order will keep the player connected. AKA, it won't kick your players because one packet gets dropped somewhere along the lines
## gameplay
### server-mod-name
`Default: Kaiiju`  
Server name send to the client.
# PER WORLD CONFIGURATION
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
ZSTD compression level.  
This value should stay between 1 and 22.  
Recommended levels: 1 / 3 / 6  
Comparison:
|           | Anvil   | Linear 1 | Linear 3 | Linear 6 |
|-----------|---------|----------|----------|----------|
| Overworld | 12,64GB | 7,06GB   | 6,88GB   | 5,93GB   |
| Nether    | 1,55GB  | 624,56MB | 605,07MB | 516,37MB |
| End       | 4,01GB  | 211,45MB | 194,27MB | 153,08MB |
| TOTAL     | 18,19GB | 7,88GB   | 7,66GB   | 6,59GB   |
## crash-on-broken-symlink
`Default: true`
If true, the server will crash on a broken region file symlink.  
Useful when accessing region files over NFS.
## gameplay
### fix-void-trading
`Default: true`  
Enable/disable void trading.  
If you turn this to false, we recommend using [Kaiivoid](https://github.com/KaiijuMC/Kaiivoid) plugin.
### optimize-hoppers
`Default: true`  
Should we turn on Paper hopper optimization ?  
Turn this off if you want your server to be as vanilla as possible.  
Paper hopper optimization break a lot of technical redstone farms.  
### tick-when-empty
`Default: true`
If true, the world will be ticked when empty (no players).
### break-redstone-on-top-of-trap-doors-early
`Default: true`
Always break redstone on top of trap doors if true.  
Disabling this will allow portal slicing, and trapdoors lag machines.
### fix-tripwire-state-inconsistency
`Default: true`
If false, string duplication will be enabled.  
Disabling this will also allow end obsidian platform suppression.
### safe-teleportation
`Default: true`
If false, end portal will teleport removed entities.  
Disable this if you want to allow sand duping.
### sand-duplication
`Default: false`
Allow sand duplication. Need `safe-teleportation: false` to work.
## optimization
### shulker-box-drop-contents-when-destroyed
`Default: true`  
Should shulker items drop their contents when destroyed (by lava/cactus..) ?
### enable-entity-throttling
`Default: false`  
Enable entity throttling.  
Please use `kaiiju-entity-limits.yml` to configure.