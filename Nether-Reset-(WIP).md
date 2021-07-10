## Procedure

- Unload the current resource nether: `/mvunload world_nether_resource`

- _Do not update the wrong level.dat file._ Read carefully and make sure you're editing the right values in the right sections of the right file.

- Download `/world_nether_resource/level.dat`

- Use NBTExplorer to change `level.dat/Data/WorldGenSettings/seed:` to different random numbers.

- Ignore the additional `seed` fields inside of `dimensions`, they're not used by Multiverse.

- Rename `/world_nether_resource` folder to `/world_nether_resource_old`

- Create a new `/world_nether_resource` folder.

- Upload the edited level.dat to the new `/world_nether_resource` folder.

- Run `/mvload world_nether_resource`

- Switch to Creative mode and enter the new resource nether via `/mvtp world_nether_resource`, confirming if necessary.

- Insert the schematic for the resource nether entrance, with the Lodestone centered on 0,0 and the lava even with lava level. Pretty it up if necessary for the terrain. Break the blocks above the Bedrock blocks on the platform so the beacons can shine through the ceiling.

- Stand on top of the Lodestone and run `/mvsetspawn`

- Run `/mvreload` to reactivate the portal at spawn. Test the portal to make sure it actually works.