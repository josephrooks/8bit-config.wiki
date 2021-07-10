## Procedure

Read these instructions _before doing any of the steps_.

### Create a new Resource Nether:

(Replace `yyyy` with the year and `mm` with the month.)

`/mvcreate world_nether_resource_yyyy_mm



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

`/mvm set alias Resource Nether (July)`
`/mvm set color gold`



### Remove the current Resource Nether:

`/mvremove {current resource nether name}`

The old Resource Nether will be available via FTP until deleted manually.


### WorldGuard High Frequency Flags

Go to `/plugins/WorldGuard/worlds/world_nether_resource_yyyy_mm/config.yml` and add:

```regions:```
```    high-frequency-flags: true```