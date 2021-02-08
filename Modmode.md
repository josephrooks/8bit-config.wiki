_(For a list of commands moderators can use in ModMode, see [[Command Reference]] instead.)_

---

Modmode creates a clear division between survival play and staff work, making it effortless for staff to jump back into what they were doing in survival after helping a community member or working on something community related together. It switches staff between the "Moderator" and "Modmode" states, each with its own set of commands and features.

When not in ModMode, moderators still get notifications for /modreqs (requests filed by players) and can use some features that don't affect the world directly like /kick, /ban, and /whois. Switch to ModMode for anything you need to do outside of normal survival gameplay.

<br>

When you run /modmode it does a bunch of things at once automatically:

- saves your inventory, experience, and current location
- gives you a separate inventory just for ModMode
- gives you a set of ModMode-only permissions
- vanishes you and disables collisions and item pickups (disable with /unvanish)
- enables you to teleport to a user's modreq using /tp-id <id number>

<br>

You exit ModMode by running /modmode a second time, upon which it:

- clears effects picked up in ModMode
- removes all ModMode-only permissions
- returns your survival inventory and experience
- teleports you back to where you entered ModMode

<br>

# Adding and Removing Moderators

All staff should have "moderator" set as their primary group. To do this, an Admin enters ModMode (by running /modmode) and then runs:

```/lp user <username> parent switchprimarygroup moderator```

This gives them their Moderator permissions plus changes their username color automatically.

To clear someone's moderator permissions, use:

```/lp user <username> parent clear```

If their moderator color doesn't disappear after using this command, it was probably given manually using `/nickname` at some point. Try:

```/nickname username```

...with no color codes added.

<br>

# Additional permissions

Additional permissions for Admins, Owners, and TechAdmins are handled by [modmode-helper.sk](https://github.com/josephrooks/8bit-config/blob/master/plugins/Skript/scripts/modmode-helper.sk) which checks the user's permission level when entering /modmode and tacks on a few extra permissions for users who are allowed to have them.

Admins can use creative mode in ModMode and can add/remove people from the mod team. They're also able to op themselves using /opme, but will be deopped when leaving ModMode **and should exit modmode after their op-required actions are completed** to avoid command conflicts with plugins that have similar commands. Please avoid using server op whenever possible due to the permission conflicts it can cause for you; I've tried to be thorough with my permissions to avoid needing it, so when it's needed it's usually a sign that I overlooked a permission I need to add.

TechAdmins have a few extra permissions to reload specific configuration files when in ModMode, or run things that might 

These additional groups should *not* be set as primary groups the way "Moderator" is. Instead, they are tacked on as extra groups on a per-user basis, so modmode-helper can tell who it should grant extra permissions to when entering ModMode.

```/lp user <username> parent add admin```

```/lp user <username> parent add owner```

```/lp user <username> parent add tech```

Owners are granted both the "admin" group to cover their extra permission, and the "owner" group to cover their name color change.