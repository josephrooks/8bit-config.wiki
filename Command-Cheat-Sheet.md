<br>
# Moderator Commands

## Modreq

Full explanation available [here](https://github.com/josephrooks/8bit-config/wiki/Modreq).

#### ```/check```
Show a list of open modreqs. Add ```-p <page number>``` to view other pages, i.e. ```/check -p 2```

#### ```/check #```
Show the details of a specific modreq.

#### ```/tp-id #```
Teleport to the location where a modreq was filed. (Requires entering ModMode.)

#### ```/claim #```
Assign a modreq to yourself.

#### ```/unclaim #```
Unclaim a modreq so someone else can claim it.

#### ```/done # [optional note]```
Close a request after you've taken care of it.

#### ```/reopen #```
Reopen a closed modreq.

#### ```/elevate #```
Elevate a modreq to an Admin. Most useful when sharing the location of something with them so they can get to it easily. Can also be used to share the location and/or details of a technical issue with a TechAdmin.

<br>

## Vanish

#### ```/vanish```
Moderators are vanished automatically when entering ModMode. While vanished they are fully invisible (including armor and the tab list, even to hacked clients) and can't pick up or drop items.

#### ```/unvanish```
Disable vanish, appear normally to players.

<br>

## OpenInv

A replacement for /invsee that works for offline players.

#### ```/openinv <player>```
Open a player's inventory.

#### ```/openender <player>```
Open a player's ender chest.

```/silentchest [on|off|check]``` — Chests are opened silently when in ModMode.

```/anychest [on|off|check]``` — Blocked containers can be opened when in ModMode.

## MobLimiter and EntityControl

MobLimiter culls mobs. EntityControl is just for counting mobs and identifying groups of them.

```/ec count```
Count all mobs. 

```/ec list```

```/ec tp #```

* `/moblimiter` — Lists all subcommands. Available to all users.

* `/moblimiter help` — Prints a description of what MobLimiter does. Available to all users.

* `/moblimiter reload` — Reload the plugin configuration. Requires `moblimiter.reload`.

* `/moblimiter count` — Count all living entities in your chunk and view radius. Requires `moblimiter.count`.

* `/moblimiter limits` — Print all configured limits. Requires `moblimiter.limits`.

* `/moblimiter check` — Inspect the mob you're looking at, printing its age, limits and statuses. Requires `moblimiter.check`.

<br>

# Admin Commands

