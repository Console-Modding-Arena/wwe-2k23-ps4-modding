---
title: FAQ
nav_order: 8
---

# FAQ and troubleshooting

[Home](../README.md) · [Setup](setup.md) · [Add a superstar](adding-a-superstar.md) · [Install on PS4](installing-mods.md) · [POFO](pofo.md) · [Movesets](movesets.md) · [Slots](placeholder-slots.md) · **FAQ**

## Which game update should I use?

**1.16 or lower** is recommended. The original PSXHax post does not name a version; the author tested the addresses by hand on 1.16. Updates newer than 1.16 are untested: they can move data around, so the same address may hold something else and a poke can crash the game or corrupt a slot. If you test another update, report the result (open an issue), working or not.

## Two of my superstars won't appear in the same match

They share the same **mutex flag** (POFO bytes `04-05`). Give them different values. See [POFO file layout](pofo.md#file-layout).

## The moveset reverts or only works in some modes

Poke it into **both** moveset addresses and save in game. See [Movesets](movesets.md#make-it-stick).

## I don't have the moveset address for my slot

Poke the moveset into a slot you do have (for example wrestler ID 479), then copy it to your slot in game. See [the one-slot shortcut](movesets.md#shortcut-inject-into-one-slot-then-copy-it-anywhere).

## Changes are gone after restarting the game

Memory pokes only last until the game closes. Change something small (like crowd reaction) and save before you quit. See [Make it stick](movesets.md#make-it-stick).

## The name changed to "Ejected"

Normal after a POFO poke. Save, restart the game, and the real name comes back.

## The game crashes when I edit the entrance

This can happen on modded slots. In **Creations**, first **copy** the entrance from another superstar, then edit it.

## The game crashes when a match loads

You probably picked an empty placeholder slot. Placeholder slots have no model until you install a mod in them. See [Slots](placeholder-slots.md).

## My POFO file does nothing or breaks the slot

POFO files made before update **1.12** use the old layout and are no longer valid. See [POFO](pofo.md#file-layout).

## Which placeholder mod version do I need?

**v2.2a** with this guide (1.16 or lower, as in the video), **v2.8** for update 1.20. See [Which placeholder mod version](adding-a-superstar.md#which-placeholder-mod-version).

## The render doesn't show

Renders must be **DDS** and named `<slot>_Render.dds` in `UI/Render`. See [Add the render](adding-a-superstar.md#3-add-the-render).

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
