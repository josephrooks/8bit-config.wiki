Modmode switches staff between the "Moderator" and "Modmode" states, each with its own set of commands and features. This creates a clear division between survival play and moderation, while also making it extremely easy for moderators to jump back into what they were doing in survival after helping a community member.

** To Do: **
- Document commands available in both modes

## How ModMode works

When you run /modmode it does a bunch of things at once automatically:

- saves your inventory, experience, and current location
- gives you a separate inventory just for ModMode
- gives you a set of ModMode-only permissions
- vanishes you and disables collisions and item pickups (disable with /unvanish)
- enables you to teleport to a user's modreq using /tp-id <id number>

You exit ModMode by running /modmode a second time, upon which it:

- clears effects picked up in ModMode
- removes all ModMode-only permissions
- returns your survival inventory and experience
- teleports you back to where you entered ModMode

## Granting permissions to Moderators

All staff should have "Moderator" set as their primary group to enable this:

```/lp user <username> parent switchprimarygroup moderator```

The "moderator" group has "default" set as a parent group. Everything in "default" is automatically pulled in by that, so "default" doesn't need to be granted separately.

## Additional permissions

Additional permissions for Admins, Owners, and TechAdmins are handled by [modmode-helper.sk](https://github.com/josephrooks/8bit-config/blob/master/plugins/Skript/scripts/modmode-helper.sk) which checks the user's permission level when entering /modmode and tacks on a few extra permissions for users who are allowed to have them.

For Admins and Owners this gives permission to use creative mode and add/remove people from the mod team. They're also able to /op themselves, but please avoid this whenever possible; I've tried to be thorough with my permissions to avoid needing it, so when it's needed it's usually a sign that I overlooked a permission node and it needs to be added to your group.

These additional groups should *not* be set as primary groups the way "Moderator" is. Instead, they are tacked on as extra groups on a per-user basis, so modmode-helper can tell who it should grant extra permissions to when entering ModMode.

```/lp user <username> parent add admin```

```/lp user <username> parent add owner```

```/lp user <username> parent add tech```

Owners are granted both "admin" and "owner" groups because the "owner" group is only there to handle their username color in chat.