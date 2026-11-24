# InstantNetherPortals Wiki

Welcome to the **InstantNetherPortals** wiki. Use the sidebar to navigate between pages.

---

## What is InstantNetherPortals?

InstantNetherPortals is a lightweight [Paper](https://papermc.io/) plugin that makes Nether portal teleportation instant in both directions - no more standing in the portal for 4 seconds.

- **Overworld → Nether:** instant
- **Nether → Overworld:** instant
- Configurable delay (0 ticks = instant, 80 ticks = vanilla)
- Chunk pre-loading prevents freeze on arrival

---

## Quick Start

1. Drop `InstantNetherPortals_1.14_26.x.jar` (Paper 26.x) or `InstantNetherPortals_1.14_1.21.x.jar` (Paper 1.21.x) into your `plugins/` folder
2. Start (or restart) the server
3. Grant the permission `instantnetherportals.use` to players
4. Done - portals teleport immediately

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
| Server software | Paper 26.1 to 26.3 or Paper 1.21 to 1.21.11 (Purpur compatible) |
| Java | 25+ for Paper 26.x, 21+ for Paper 1.21.x |
| Permission plugins | LuckPerms, any Bukkit-compatible system |

Folia is not supported. On Spigot the plugin loads, but portals keep the vanilla delay.
