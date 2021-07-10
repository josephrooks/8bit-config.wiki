## Procedure

 **Do not do any of these steps** until you have read these instructions in their entirety and asked any questions you have.

### Create a new Resource Nether:

Replace `yyyy` with the year and `mm` with the month.

`/mvcreate world_nether_resource_yyyy_mm`



### Gamerules


Teleport to the world you defined in the last step:

`/mvtp world_nether_resource_yyyy_mm`

Then, while there, set these gamerules:

`/mvgamerule doMobSpawning false`
`/mvgamerule keepInventory true`

You can list gamerules for Multiverse worlds using `/mvgamerules`



### Region Flags

Teleport to the Resource Nether and run `/rg flags` to get a list of flags.

Page through them and find `lava-flow` on page 4, and set it to `Deny`.



### Link the existing Multiverse Portal to the new Resource Nether:

`/mvp select ResourceNether`

`/mvp modify destination w:world_nether_resource_yyyy_mm`



### Set Alias for new world:

`/mvm set alias "Resource Nether (July)"`
`/mvm set color gold`



### Remove the old Resource Nether:

`/mvremove {current resource nether name}`

The old Resource Nether will be available in the file system until deleted manually via FTP or the command line.