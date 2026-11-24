# Installation

## Requirements

| Requirement | Version |
|---|---|
| Server software | **Paper 26.1 to 26.3** or **Paper 1.21 to 1.21.11** |
| Java | **25 or higher** for Paper 26.x, **21 or higher** for Paper 1.21.x |

Purpur is also compatible. Folia is not supported. On Spigot the plugin loads, but portals keep the vanilla delay.

---

## Step-by-step

### 1. Download the JAR

Download the latest `InstantNetherPortals_x.x_26.x.jar` (Paper 26.x) or `InstantNetherPortals_x.x_1.21.x.jar` (Paper 1.21.x) from the [Releases page](https://github.com/EmilDeuOfficial/InstantNetherPortals/releases).

### 2. Place in plugins folder

Copy the JAR into your server's `plugins/` directory:

```
server/
└── plugins/
    └── InstantNetherPortals_x.x_26.x.jar   <- here
```

### 3. Start the server

Start or restart your server. InstantNetherPortals will generate its default `config.yml` on first launch:

```
plugins/
└── InstantNetherPortals/
    └── config.yml
```

### 4. Verify

Check your server console for:

```
[InstantNetherPortals] InstantNetherPortals v1.x aktiviert.
```

### 5. Grant permissions

Give players the `instantnetherportals.use` permission so they benefit from instant teleportation.

With LuckPerms:

```
/lp user <player> permission set instantnetherportals.use true
/lp group default permission set instantnetherportals.use true
```

---

## Updating

1. Stop the server
2. Replace the old JAR with the new one
3. Start the server

Your `config.yml` is preserved across updates.

---

## Uninstalling

1. Stop the server
2. Delete the JAR and the `plugins/InstantNetherPortals/` folder
