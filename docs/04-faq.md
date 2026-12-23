---
title: FAQ
nav_order: 5
---

# 4. FAQ and troubleshooting

[Home](../README.md) · [Setup](01-setup.md) · [POFO](02-pofo.md) · [Movesets](03-movesets.md) · **FAQ**

## Which game update should I use?

**1.16 or lower** is recommended. The original PSXHax post does not name a version; the author tested the addresses by hand on 1.16. Updates newer than 1.16 are untested: they can move data around, so the same address may hold something else and a poke can crash the game or corrupt a slot. If you test another update, report the result (open an issue), working or not.

## Two of my superstars won't appear in the same match

They share the same **mutex flag** (POFO bytes `04-05`). Give them different values. See [POFO file layout](02-pofo.md#file-layout).

## The moveset reverts or only works in some modes

Poke it into **both** moveset addresses and save in game. See [Movesets](03-movesets.md#make-it-stick).

## I don't have the moveset address for my slot

Poke the moveset into a slot you do have (for example wrestler ID 479), then copy it to your slot in game. See [the one-slot shortcut](03-movesets.md#shortcut-inject-into-one-slot-then-copy-it-anywhere).

## Changes are gone after restarting the game

Memory pokes only last until the game closes. Save in game after poking.

## The game crashes after a poke

Poke your backup back (or restart the game). Then check:

- The game is on update 1.16 or lower
- You waited for the main menu before attaching
- You attached to `eboot.bin`
- The length matches: `0x400000` for POFO, `0x15E8` for each moveset
- Bytes `00-01` of the moveset match the slot's wrestler ID

## On firmware 9.00 the addresses read zeros

On 5.05 the game loads at a fixed address. On 9.00 it can load somewhere else (ASLR). The PS4 Memory Editor 9.00 port in this org handles this for WWE 2K19 by rebasing: `runtime = base + (address - 0x400000)`. This wiki's 2K23 addresses are as published and have not been checked against that rebase. If you get zeros, report your firmware and tool on Discord.

## Is there a pre-modded version I can just install?

No. This wiki is about modding your own copy. We do not share game files.

## Reporting a problem

Open an issue with: PS4 model, firmware, GoldHEN version, game update, tool used, the address you poked and what happened.
