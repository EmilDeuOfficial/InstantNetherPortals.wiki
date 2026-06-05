# Commands and Permissions

## Commands

The main command is `/instantportal` with the alias `/inp`.

| Command | Description |
|---------|-------------|
| `/instantportal on` | Enable instant portal teleportation |
| `/instantportal off` | Disable — players use vanilla delay |
| `/instantportal reload` | Reload `config.yml` without restarting |
| `/instantportal status` | Show current state (enabled/disabled, delay, pre-load) |

All subcommands require the `instantnetherportals.admin` permission.

### Examples

```
/inp status
/instantportal off
/instantportal reload
```

---

## Permissions

| Node | Purpose | Default |
|------|---------|---------|
| `instantnetherportals.use` | Player benefits from instant teleportation | `false` |
| `instantnetherportals.admin` | Access to `/instantportal` command | `op` |

Players **without** `instantnetherportals.use` always use the vanilla 4-second portal delay, even when the plugin is enabled.

---

## LuckPerms setup

Grant instant portals to all players via the default group:

```
/lp group default permission set instantnetherportals.use true
```

Grant admin access to a specific player:

```
/lp user <player> permission set instantnetherportals.admin true
```

Grant both to OPs only (default behaviour — no changes needed):

```
/lp group default permission set instantnetherportals.use true
/lp group admin permission set instantnetherportals.admin true
```
