---
title: POFO
nav_order: 5
---

# POFO (wrestler info)

[Home](../README.md) · [Setup](setup.md) · [Add a superstar](adding-a-superstar.md) · [Install on PS4](installing-mods.md) · **POFO** · [Movesets](movesets.md) · [Slots](placeholder-slots.md) · [FAQ](faq.md)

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

> **Update 1.12 changed the POFO layout.** Some data in the first rows moved. POFO files made before 1.12 are no longer valid; don't use them. The placeholder mod's POFOs (`pofos_new format`) use the new layout. Its slot list also shows that the bytes to search for in memory differ from those in the `charprofiletable.roster` file.

IDs are stored **little-endian** (low byte first). Slot 475 is `0x01DB`, so it is written `DB 01`; slot 479 is `DF 01`.

## Poking a POFO

Video: [08:00](https://www.youtube.com/watch?v=xrsLWV4TWwY&t=480s).

1. [Attach to the game](setup.md#attach-to-the-game) and open Peek Poker.
2. Enter `0x11BA600000`, length `0x400000`, and **Peek**. Save it as your backup. Tick **Relative address** to see offsets from the start.
3. Open the POFO file in your hex editor. Set the wrestler ID, slot order ID and mutex value for your slot (IDs from Haruto's list).
4. In Peek Poker, use **Find** (**Find from start**, then **Find next**) to jump to where your slot's entry starts. For placeholder slots, search the **POFO search bytes** from the [slot list](placeholder-slots.md), for example `DB 01 00 00 DB 01` for slot 475.
5. Copy all the POFO bytes from the hex editor. Put the cursor on the found entry and click **Insert at cursor**. The inserted bytes turn red.
6. Click **Poke**.
7. Do the matching [moveset](movesets.md) for the same superstar.

The superstar's name may change to **"Ejected"** after the poke. That is normal: the next time you start the game it reads the name from the game files again.

Next: [Movesets](movesets.md)
