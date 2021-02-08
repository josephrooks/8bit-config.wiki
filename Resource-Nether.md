## Resource Nether Reset Process

Unload the resource nether with `/mvunload world_nether_resource`

Download `/world_nether_resource/level.dat` and use NBTExplorer to change `level.dat/Data/WorldGenSettings/seed:` to different random numbers. Ignore the additional `seed` fields inside of `dimensions`, they're not used by Multiverse.

(3) Rename `/world_nether_resource` folder to `/world_nether_resource_old`

(4) Create a new `/world_nether_resource` folder

(5) Upload the edited level.dat to the new `/world_nether_resource` folder.

(6) Run `/mvloaad world_nether_resource`

(7) Switch to Creative mode and enter the new resource nether via `/mvtp world_nether_resource`, confirming if necessary.

(8) Insert the schematic for the resource nether entrance, with the Lodestone centered on 0,0 and the lava even with lava level. Pretty it up if necessary for the terrain. Break the blocks above the Bedrock blocks on the platform so the beacons can shine through the ceiling.

(9) Stand on top of the Lodestone and run `/mvsetspawn`

(10) Run `/mvreload` to reactivate the portal in Spawn Town. Test it again to make sure it actually works.