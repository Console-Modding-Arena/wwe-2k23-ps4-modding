---
title: POFO
nav_order: 3
---

# 2. POFO (wrestler info)

[Home](../README.md) · [Setup](01-setup.md) · **POFO** · [Movesets](03-movesets.md) · [FAQ](04-faq.md)

POFO is the wrestler info table: who sits in which roster slot, and who can share a match with whom.

## Address (tested on update 1.16)

| Address | Length |
|---------|--------|
| `0x11BA600000` | `0x400000` |

## File layout

Offsets are bytes from the start of each POFO entry.

| Offset | Size | Field | Meaning |
|--------|------|-------|---------|
| `00-01` | 2 | Wrestler ID | The superstar this entry describes |
| `02-03` | 2 | Slot Order ID | The slot number on the roster screen |
| `04-05` | 2 | Wrestler ID #2 (mutex flag) | Wrestlers with the **same** value here cannot be in the same match or team. Give alternate attires of one superstar the same value; give different superstars different values. |

Wrestler and slot IDs come from the 2K23 Wrestler and Slot ID List by Haruto (see [Credits](../README.md#credits)).

## Poking a POFO

1. [Attach to the game](01-setup.md#attach-to-the-game) and open Peek Poker.
2. Peek `0x11BA600000`, length `0x400000`, and save it as your backup.
3. Open the POFO file in your hex editor. Set the wrestler ID, slot order ID and mutex value for the slot you are filling.
4. Copy the bytes and paste them into Peek Poker at the address.
5. Poke.
6. Do the matching [moveset](03-movesets.md) for the same wrestler ID.

Next: [Movesets](03-movesets.md)
