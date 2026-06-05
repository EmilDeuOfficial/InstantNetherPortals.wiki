# InstantNetherPortals Wiki

Welcome to the **InstantNetherPortals** wiki. Use the sidebar to navigate between pages.

---

## What is InstantNetherPortals?

InstantNetherPortals is a lightweight [Paper](https://papermc.io/) plugin that makes Nether portal teleportation instant in both directions — no more standing in the portal for 4 seconds.

- **Overworld → Nether:** instant
- **Nether → Overworld:** instant
- Configurable delay (0 ticks = instant, 80 ticks = vanilla)
- Chunk pre-loading prevents freeze on arrival

---

## Quick Start

1. Drop `InstantNetherPortals_v1.x_1.21.8.jar` into your `plugins/` folder
2. Start (or restart) the server
3. Grant the permission `instantnetherportals.use` to players
4. Done — portals teleport immediately

To disable the plugin temporarily without restarting:

```
/instantportal off
```

---

## Wiki Pages

| Page | Description |
|------|-------------|
| [Installation](Installation) | How to install and first setup |
| [Configuration](Configuration) | Every `config.yml` option explained |
| [Commands and Permissions](Commands-and-Permissions) | All commands and LuckPerms nodes |
| [Chunk Pre-loading](Chunk-Pre-loading) | How destination chunks are pre-loaded to prevent lag |
| [How It Works](How-It-Works) | Technical background (NMS, PortalProcessor) |
| [FAQ](FAQ) | Common questions and troubleshooting |

---

## Compatibility

| Requirement | Details |
|-------------|---------|
| Server software | Paper 1.21.8 (Purpur compatible) |
| Java | 21+ |
| Permission plugins | LuckPerms, any Bukkit-compatible system |

⚠️ Spigot and Folia are **not** supported.
