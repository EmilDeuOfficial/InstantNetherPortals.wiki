# Chunk Pre-loading

## The problem

When a player teleports through a Nether portal, Minecraft needs to load (and sometimes generate) the destination chunks before placing the player there. If those chunks are not already in memory, the server pauses to load them — causing a visible freeze or lag spike for everyone on the server.

With instant teleportation this problem is worse: the player arrives immediately, giving the server no time to prepare.

---

## How it works

Every second, InstantNetherPortals checks each online player's position. If a Nether portal block is found within the configured `chunk-preload.radius`, the plugin pre-loads the destination chunks **before** the player steps in.

1. Portal detected near player
2. Destination coordinates calculated (`× 8` OW→Nether, `÷ 8` Nether→OW)
3. A 17×17 chunk area around the destination is loaded and pinned in memory
4. Chunks stay loaded for 60 seconds
5. Player teleports into already-loaded chunks — no freeze

---

## Configuration

```yaml
chunk-preload:
  enabled: true   # set to false to disable
  radius: 10      # block radius to search for portals
```

See [Configuration](Configuration) for the full option reference.

---

## Coverage

Minecraft's portal-linking algorithm searches up to 128 blocks in each direction for an existing portal frame. InstantNetherPortals pre-loads an 8-chunk radius (17×17 = 289 chunks) around the translated destination to fully cover this search area.

| Direction | Coordinate scaling | Search radius covered |
|-----------|-------------------|----------------------|
| Overworld → Nether | `÷ 8` | 128 Nether blocks |
| Nether → Overworld | `× 8` | 128 OW blocks |

---

## Performance notes

- Only loaded chunks are scanned for portal blocks — unloaded chunks are skipped to avoid synchronous disk reads.
- The movement threshold prevents re-triggering when the player has barely moved since the last pre-load.
- `addPluginChunkTicket` queues generation asynchronously and pins the chunk; it is a no-op if the chunk is already loaded.
