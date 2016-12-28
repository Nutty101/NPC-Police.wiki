# Worldguard Flags

### np-jailcell
   This flag will define a region as a jailcell. This is only used to determine if a player is in a jailcell for the nighttime, or daytime bounty flags.

### np-noarrest
   This flag will define a region as no arrests. The NPCs will not alert guards, and no bounties will be added in this region. This counters the config setting for **protect_only_assigned: false** in the [config.yml](https://github.com/Nutty101/NPC-Police/wiki/Config.yml) file.

### np-pvpmonitored
   This flag will tag an area as PVP monitored, assign this to __global__ if you wish to enable this for an entire world.  When players PVP and a guard is in range, they will gain a bounty level. The player attacking will be warned by the closest guard, then if they continue they will be wanted and have a bounty assessed to them. The player being attacked will get the same, single hit = warning, continued fighting will result in a bounty.   
- I am going to work on this a bit more down the road to allow a player to fight back and not be arrested as long as the initiating player is still attacking them.

### np-theftmonitor
   This will monitor chests, and picture frames. If they are in a region flagged with this the plugin will tag them as a thief as long as they are in sight of an NPC. 