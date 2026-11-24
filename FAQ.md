# FAQ

## Portals still have a delay - what's wrong?

**Check permissions.** Players need `instantnetherportals.use` to benefit from instant teleportation. Without it, the vanilla 4-second delay applies regardless of the `enabled` setting.

```
/lp user <player> permission set instantnetherportals.use true
```

**Check the plugin state:**

```
/instantportal status
```

---

## Only one direction is instant - the other still has a delay

This should not happen with v1.6 or later. Earlier versions had a bug where Nether → Overworld did not work due to a Paper 1.21.8 internal refactor.

Make sure you are running **v1.6 or newer**.

---

## I get lag spikes when walking through portals

Enable chunk pre-loading (it is on by default):

```yaml
chunk-preload:
  enabled: true
  radius: 10
```

Then run `/instantportal reload`. The pre-loader starts loading destination chunks as soon as you approach a portal, so they are ready when you arrive.

If spikes persist, your server may need more RAM or the destination area may need to be pre-generated.

---

## Does this work on Spigot?

The plugin loads on Spigot, but instant portals need Paper-specific NMS reflection, so portals keep the vanilla delay there. Chunk pre-loading still works in basic async mode.

---

## Does this work with Folia?

No. Folia's thread model is incompatible with the scheduling approach used by this plugin.

---

## Can I set a delay instead of instant teleportation?

Yes. Set `teleport-delay` in `config.yml` to any value from `0` (instant) to `80` (vanilla):

```yaml
teleport-delay: 20   # 1 second
```

---

## Does this conflict with other portal plugins?

It may conflict with plugins that also manipulate `portalTime` or cancel `PlayerPortalEvent`. If you experience issues, try disabling other portal-related plugins one at a time to identify the conflict.

---

## Where do I report bugs or request features?

Open an issue on the [GitHub repository](https://github.com/EmilDeuOfficial/InstantNetherPortals/issues).
