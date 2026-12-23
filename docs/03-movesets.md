---
title: Movesets
nav_order: 4
---

# 3. Movesets

[Home](../README.md) · [Setup](01-setup.md) · [POFO](02-pofo.md) · **Movesets** · [FAQ](04-faq.md)

Every slot has a moveset at **two** addresses. Poke the moveset into **both**, or it will not stick.

## Addresses (tested on update 1.16)

| Wrestler ID | Moveset address 1 | Moveset address 2 | Length (each) |
|-------------|-------------------|-------------------|---------------|
| 479 | `0x4908C88` | `0x4CC9850` | `0x15E8` |
| 480 | `0x490A270` | `0x4CCAE38` | `0x15E8` |

### Other wrestler IDs

The two published entries are exactly `0x15E8` apart, the same as the moveset length, so the slots are stored back to back:

```
address 1 = 0x4908C88 + (wrestlerID - 479) * 0x15E8
address 2 = 0x4CC9850 + (wrestlerID - 479) * 0x15E8
```

Example, wrestler ID 481: `0x490B858` and `0x4CCC420`.

> This formula is worked out from the two published entries, not from a full address sheet. Before poking a new ID, peek the computed address and check that bytes `00-01` hold the wrestler ID you expect. The safer option is the [one-slot shortcut](#shortcut-inject-into-one-slot-then-copy-it-anywhere) below.

## Shortcut: inject into one slot, then copy it anywhere

You don't need the addresses for every slot. One known slot is enough:

1. Pick a slot whose addresses you have, for example wrestler ID **479** (`0x4908C88` and `0x4CC9850`).
2. Set bytes `00-01` of the moveset file to that slot's wrestler ID (`479`), then poke it into **both** addresses (see [Poking a moveset](#poking-a-moveset)).
3. In game, copy that moveset from slot 479 onto any superstar you want, then save.
4. Repeat with the next moveset, using the same slot 479 addresses again.

This way you only ever poke two addresses that are already known, so you never have to guess one.

## File layout

| Offset | Size | Field |
|--------|------|-------|
| `00-01` | 2 | Wrestler ID |

## Poking a moveset

1. [Attach to the game](01-setup.md#attach-to-the-game) and open Peek Poker.
2. Peek both addresses for your wrestler ID (length `0x15E8` each) and save them as backups.
3. Open the moveset file in your hex editor and make sure bytes `00-01` are the wrestler ID of the slot.
4. Paste and poke it at **address 1**, then again at **address 2**.

Universe Mode does not need separate addresses.

## Make it stick

Save the changes in game after poking, so they are kept for both addresses. The original post does not list the exact menu path. On WWE 2K19 the trick was: My WWE, edit any superstar, change Heel to Boo (or Cheer), save all changes.

Next: [FAQ](04-faq.md)
