# How It Works

## Portal teleportation in Minecraft

Vanilla Minecraft makes players stand inside a Nether portal for 80 ticks (4 seconds) before teleporting. This delay is tracked by a counter inside the server's internal `Entity` object. When the counter reaches the required value, the teleport fires.

---

## What the plugin does

InstantNetherPortals checks every tick whether a player stands in a portal and, while they do, advances the internal counter to just below the threshold needed to trigger teleportation. On the next game tick, Minecraft sees the counter has reached the target and fires the teleport normally.

This means:
- No custom teleportation code - vanilla handles the actual dimension switch
- Portal linking, cooldowns, and nether coordinate scaling all work exactly as in vanilla
- Compatible with portal-tweaking mods on the client side

---

## PortalProcessor (Paper 1.21.2 and newer, including 26.x)

Since Minecraft 1.21.2, Mojang refactored portal handling. The portal timer (`portalTime`) was moved **out of** the `Entity` class and into a new `PortalProcessor` object stored as `Entity.portalProcess`.

InstantNetherPortals uses Java reflection to access this field at runtime:

```
Entity.portalProcess          (type: PortalProcessor, null when not in a portal)
  └── PortalProcessor.portalTime   (int, the counter to advance)
```

The plugin also reads `Entity.portalCooldown` (set to 300 ticks after a teleport) to skip processing for players who just arrived through a portal, preventing an immediate re-entry loop.

---

## Permissions check

Before advancing the counter, the plugin checks:

1. `config.enabled` - plugin is on
2. Player has `instantnetherportals.use`
3. Player does not have an active portal cooldown (`portalCooldown == 0`)
4. `PortalProcessor` object exists (player is actively inside a portal frame)

If any check fails, the player uses the normal vanilla delay.
