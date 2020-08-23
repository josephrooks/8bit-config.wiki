# Moderator Commands

Notes:
* If you need to roll back entities with custom NBT data (armor stands wearing armor or item frames containing enchanted items, etc.) please talk to a TechAdmin as CoreProtect does not handle these properly.
* `For [world]` the options are `world`, `world_nether`, `world_the_end`, and `world_resource_nether`.

To Do:
* Full brightness toggle in ModMode
* /co rollback commands

## ModMode

ModMode only has one command: `/modmode`. When not in ModMode, moderators still get notifications for /modreqs (requests filed by players) and can use some features that don't affect the world directly. For most of the commands below though, you'll need to switch to ModMode.

More detailed information about how it works [here](https://github.com/josephrooks/8bit-config/wiki/Modmode).

## Modreq

![Modreq command output](https://i.imgur.com/dbvn9iz.png)

Modreq is an in-game help ticket system. Normal users can use ```/modreq <details here>``` to file a new request. Online moderators are notified immediately, while offline moderators are notified of open modreqs when they log in. Requests include the location where they were filed, so moderators in [ModMode](https://github.com/josephrooks/8bit-config/wiki/Modmode) can easily teleport to them.

#### ```/check```
Show a list of open modreqs. Add ```-p <page number>``` to view other pages, i.e. ```/check -p 2```

#### ```/check #```
Show the details of a specific modreq.

#### `/tp-id #`
Teleport to the location where a modreq was filed. (Requires entering ModMode.)

#### `/claim #`
Assign a modreq to yourself.

#### `/unclaim #`
Unclaim a modreq so someone else can claim it.

#### `/done # [optional note]`
Close a request after you've taken care of it.

#### `/reopen #`
Reopen a closed modreq.

#### `/elevate #`
Elevate a modreq to an Admin. Most useful when sharing the location of something with them so they can get to it easily. Can also be used to share the location and/or details of a technical issue with a TechAdmin.

<br>

## Vanish

#### `/vanish`
Moderators are vanished automatically when entering ModMode. While vanished they are fully invisible (including armor and the tab list, even to hacked clients) and can't pick up or drop items.

#### `/unvanish`
Disable vanish, appear normally to players.

<br>

## OpenInv

A replacement for /invsee that works for offline players.

#### `/openinv <player>`
Open a player's inventory.

#### `/openender <player>`
Open a player's ender chest.

#### `/silentchest [on|off|check]`
Chests are opened silently when in ModMode.

#### `/anychest [on|off|check]`
Blocked containers can be opened when in ModMode.

<br>

## MobLimiter and EntityControl

MobLimiter keeps the entity count low and provides information on entities around you when you teleport to an area. EntityControl is just for counting mobs and identifying groups of them.

#### `/ec count [<world>]`
Count entities in the specified world, or the player's current world if not specified.

#### `/ec list [<world>][page #]`
List entity groups in the specified world (world, world_nether, or world_the_end) or the player's current world. Add a page number to see further results, for example `/ec list 2` or `/ec list world_the_end 2`.

#### `/ec tp [<world>] #`
Teleport to a group of entities shown in `/ec list`, optionally in its specified world.

#### `/moblimiter count`
Count all living entities around just your current location. Requires `moblimiter.count`.

#### `/moblimiter limits`
Shows you all configured mob limits. Requires `moblimiter.limits`.

#### `/moblimiter check`
Inspect the mob you're looking at, printing its age, limits and statuses.

<br>

## Other Odds & Ends

#### `/helpop <message>`
In-game staff chat.

#### `/mvwho`
Shows a list of who is in which dimension.

#### `/mvtp <world>`
Teleport to a dimension.

#### `/nearby`
Shows who is around you. Useful in conjunction with EntityControl teleports to find out which user is loading an area.

#### `/getpos <player>`
Get just the current location of a player.

#### `/whois <player>`
Show info about a player.

#### `/seen <player>`
Show when a player was last online.

<br>

# Admin Commands

