# Configuration

## Overview

InstantNetherPortals is configured via `plugins/InstantNetherPortals/config.yml`, which is generated automatically on first launch. Changes can be applied live using `/instantportal reload` without restarting the server.

---

## Default config.yml

```yaml
language: en
enabled: true
teleport-delay: 0

chunk-preload:
  enabled: true
  radius: 10
```

---

## Options

### `language`

| Value | Default |
|-------|---------|
| `en`, `de`, `ru`, `es`, `fr`, `ja`, `zh` | `en` |

Language of the command messages. A custom file at `plugins/InstantNetherPortals/lang/messages_<code>.yml` overrides the bundled one. Unknown codes fall back to English.

---

### `enabled`

| Value | Default |
|-------|---------|
| `true` / `false` | `true` |

Master switch for the plugin. When set to `false`, all players use the vanilla 4-second portal delay regardless of permissions. Equivalent to running `/instantportal off`.

---

### `teleport-delay`

| Value | Default |
|-------|---------|
| `0` – `80` (ticks) | `0` |

How many ticks the player must stand in the portal before teleporting.

| Setting | Behaviour |
|---------|-----------|
| `0` | Instant (teleports in one tick) |
| `40` | 2-second delay |
| `80` | Vanilla speed (4 seconds) |

Values above 80 are clamped to vanilla behaviour automatically by Minecraft.

---

### `chunk-preload.enabled`

| Value | Default |
|-------|---------|
| `true` / `false` | `true` |

Enables or disables the chunk pre-loader. When enabled, chunks at the destination are loaded before the player arrives to prevent freeze or lag on arrival. See [Chunk Pre-loading](Chunk-Pre-loading) for details.

---

### `chunk-preload.radius`

| Value | Default |
|-------|---------|
| `1` – any positive integer (blocks) | `10` |

Block radius around the player to search for nearby Nether portal blocks. When a portal is found within this radius, the destination chunks are pre-loaded.

A larger radius triggers pre-loading earlier (more warning time) but scans more blocks every second.

---

## Applying changes

Run `/instantportal reload` after editing the file - no server restart needed.
