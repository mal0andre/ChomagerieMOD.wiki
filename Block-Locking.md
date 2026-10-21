# Block Locking

Keep a fence connection, stair shape or another block property exactly as you set it. You only need Chomagerie on the server to lock and unlock blocks.

## Three tools

![Honeycomb, Debug Stick and axe](https://raw.githubusercontent.com/wiki/mal0andre/ChomagerieMOD/images/examples/locking-tools.png)

From left to right:

- **Honeycomb:** right-click to lock the block's current state.
- **Debug Stick:** select and change properties while keeping the lock.
- **Axe:** right-click a locked block to unlock it.

A new lock normally costs **1 honeycomb in Survival**. Creative mode does not consume it, and clicking an already locked block does not spend another one.

## Which blocks can be locked?

Since **1.6.1**, a block needs at least one changeable property. Fences, glass panes and stairs are good examples. Plain stone, dirt, sand and plain glass cannot receive a new lock and do not consume honeycomb for this action. Normal copper waxing still works.

Older locks on blocks without properties can still be removed with an axe.

## Example: a fence

![Four game views showing a fence before locking, after honeycomb, after a Debug Stick edit and after unlocking](https://raw.githubusercontent.com/wiki/mal0andre/ChomagerieMOD/images/examples/locking-steps.png)

Read the images from left to right, then top to bottom:

1. Place an isolated fence and hold honeycomb.
2. Right-click to lock it. Adding a neighbouring fence no longer changes the locked fence's connection.
3. Use the Debug Stick to select `east` and change its value. The shape changes and the lock stays.
4. Right-click with an axe. The lock disappears and normal connections are recalculated.

The highlights are shown with the optional overlay enabled. You can lock blocks without it.

## What does a lock preserve?

It preserves the block's properties: facing, connections, open state, powered state, age, waterlogging and similar values. Normal neighbour reactions and scheduled or random block ticks are suspended for the locked block.

It does **not** freeze the contents of chests or a furnace's internal processing, and does not make a block indestructible. Breaking it, explosions or replacing it can remove it. A lock does not follow a block moved by a piston.

Locks stay with the world across restarts and do not need a player nearby.

## Unlocking with an axe

The first right-click removes the lock. It does not also strip wood or remove copper wax. In Survival, the axe normally loses one durability point.

Unlocking restores normal Minecraft behaviour. Unsupported anvils may fall, unsupported torches may drop, and panes and fences reconnect to their neighbours. Use another click afterwards for the axe's normal action.

[Survival Debug Stick](Debug-Stick) · [Lock Overlay](Lock-Overlay) · [Troubleshooting](Troubleshooting)
