# ShulkerRefill

When you use the last item in a stack, Chomagerie can refill the empty slot from a shulker box. Install Chomagerie on both your client and the server.

## Enable it

Press **K → ShulkerRefill**, enable refilling, and put spare items in a shulker box in your inventory.

The refill looks for supplies in this order:

1. If you already have a matching item outside a shulker in your inventory, no shulker transfer happens.
2. Otherwise, it checks eligible shulker boxes in your inventory.
3. If needed, it checks shulker boxes in your Ender Chest.
4. A matching stack moves into the slot you just emptied.

Items must match their components too. For example, fireworks with different flight durations are not interchangeable. Refilling follows main-inventory and offhand slots; it does not continuously top up partly used stacks.

## Choose which shulkers can be used

Enable the name filter and add each allowed shulker name to the list. Names must match **exactly**, including capital letters and spaces.

For example, rename two shulkers `Blocks` and `Rockets`, then add both names to the filter. With the filter off, you do not need to rename your shulkers.

## Notifications

The settings let you turn refill messages and sounds on or off independently. Refilling, messages and sounds are enabled by default; the name filter is off.

## Buckets

Refilling also recognises a filled bucket becoming empty. A leftover item is returned to your inventory where possible. If there is no room, it may drop in front of you.

## Commands

```text
/chomagerie shulkerrefill toggle
/chomagerie shulkerrefill enable
/chomagerie shulkerrefill disable
/chomagerie shulkerrefill status
```

Run these from your game client. See [Troubleshooting](Troubleshooting) if a stack does not refill.
