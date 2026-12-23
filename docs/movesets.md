---
title: Movesets
nav_order: 6
---

# Movesets

[Home](../README.md) · [Setup](setup.md) · [Add a superstar](adding-a-superstar.md) · [Install on PS4](installing-mods.md) · [POFO](pofo.md) · **Movesets** · [Slots](placeholder-slots.md) · [FAQ](faq.md)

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

> Your full address sheet (every slot, for example The Rock is wrestler ID 100) is shown in the video but not published yet. This formula is worked out from the two published entries, not from a full address sheet. Before poking a new ID, peek the computed address and check that bytes `00-01` hold the wrestler ID you expect. The safer option is the [one-slot shortcut](#shortcut-inject-into-one-slot-then-copy-it-anywhere) below.

## Shortcut: inject into one slot, then copy it anywhere

**This is the recommended way**, especially with many superstars. You don't need the addresses for every slot. One known slot is enough. Video: [12:46](https://www.youtube.com/watch?v=xrsLWV4TWwY&t=766s).

1. Pick a slot whose addresses you have, for example wrestler ID **479** (`0x4908C88` and `0x4CC9850`). With the placeholder mod, 479 is the "DRIFTER MOJO RAWLEY" slot.
2. Set bytes `00-01` of the moveset file to that slot's wrestler ID: `DF 01` for 479. Poke it into **both** addresses (see [Poking a moveset](#poking-a-moveset)).
3. In game, open your superstar's **moveset**, choose **Copy from Superstar**, and pick whoever is in slot 479 (with the placeholder mod you can always reach them).
4. Save changes to both, so they also show in Universe Mode.
5. Repeat with the next moveset, using the same slot 479 addresses again.

This way you only ever poke two addresses that are already known, so you never have to guess one.

## File layout

| Offset | Size | Field |
|--------|------|-------|
| `00-01` | 2 | Wrestler ID |

## Poking a moveset

1. [Attach to the game](setup.md#attach-to-the-game) and open Peek Poker.
2. Peek both addresses for your wrestler ID (length `0x15E8` each) and save them as backups.
3. Open the moveset file in your hex editor and make sure bytes `00-01` are the wrestler ID of the slot.
4. In Peek Poker, open **address 1**, paste the bytes with **Insert at cursor**, and **Poke**.
5. Do the same at **address 2**. The two regions look almost the same, but you must poke **both**.

Universe Mode does not need separate addresses (unlike WWE 2K19, where you had to inject the Universe copy again).

## Make it stick

Pokes only live in memory. To write them to your save:

1. Change something small on the superstar in game, for example their **crowd reaction**, and save.
2. Close the game and start it again.
3. The name is back to normal (no more "Ejected") and the POFO and moveset are kept.

Next: [FAQ](faq.md)
