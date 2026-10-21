# Controls & Commands

## Keyboard shortcuts

| Action | Default key |
| --- | --- |
| Open Chomagerie settings | **K** |
| Toggle the lock overlay | **H** |

Change either in **Options → Controls → Chomagerie**. ModMenu, if installed, also opens the settings.

Custom bindings are preserved from **1.6.0** onwards. If an older version reset a binding, choose it again after updating.

## Building tools

| Tool | Left-click | Right-click |
| --- | --- | --- |
| Debug Stick | Select a property | Change the selected value |
| Honeycomb | Normal Minecraft action | Lock the block's state |
| Axe | Normal Minecraft action | Unlock a locked block |

**Sneak** reverses the Debug Stick's property and value order. See [Debug Stick](Debug-Stick) and [Block Locking](Block-Locking).

## ShulkerRefill commands

```text
/chomagerie shulkerrefill toggle
/chomagerie shulkerrefill enable
/chomagerie shulkerrefill disable
/chomagerie shulkerrefill status
```

These commands change your client preferences and send them to the server. You can also use **K → ShulkerRefill**.

Locks are controlled with tools rather than `/lock` or `/unlock` commands. Player tags are set in **K → Team Tag**.

[Client Settings](Client-Settings) · [Lock Overlay](Lock-Overlay)
