---
title: Add a superstar (CAK)
nav_order: 3
---

# Add a superstar (CAK)

[Home](../README.md) · [Setup](setup.md) · **Add a superstar** · [Install on PS4](installing-mods.md) · [POFO](pofo.md) · [Movesets](movesets.md) · [FAQ](faq.md)

This part is done on the PC. You put the superstar's files into the game's mod CAK, give them a slot, a render and a name, then **bake** the CAK. After that you [install the CAK on the PS4](installing-mods.md) and give the superstar their [POFO](pofo.md) and [moveset](movesets.md).

Video: [00:24 to 05:12](https://www.youtube.com/watch?v=xrsLWV4TWwY&t=24s).

## Use CAK 56 (index 56) for your mods

**Recommended:** bake all your mods (superstars, renders, strings) into **CAK 56 / index 56**. Keep everything in that one CAK, so there is one file to install and one file to swap back if something breaks.

## 1. Install the placeholder mod

1. Open your mod CAK (index 56).
2. Copy the placeholder mod's files into it. The video uses placeholder **v2.2a**.
3. Open the placeholders and pick a free slot for your superstar. **Any slot works.** The video uses slot **475**, which shows a placeholder name until you change it.

## 2. Add the superstar

1. Install the superstar pack into the CAK. The video uses the [CM Punk AEW pack](https://prowrestlingmods.io/file/92d6ef5376d855027da2b285fe77591b).
2. The pack comes with its own ID (in the video, **727**). **Rename the first ID to your slot ID** (475).
3. Inside it, rename the **default attire** so it starts with the slot ID (`475_...`).
4. Delete the other attires. Alternate attires need another tool and are not covered here.

## 3. Add the render

1. Put the superstar's render in for the same slot (475).
2. The render **must be DDS**. Other formats will not show.
3. The render now shows on the character select screen.

## 4. Change the name (strings)

The slot still shows the placeholder's name (in the video, slot 475 was named "Spark"). Change it with the **SDB editor** that comes with the CAK tools:

1. Get the game's SDB file. It is part of the base game or update files; extract it once and keep a copy.
2. Open it in the SDB editor and go to the WWE 2K23 strings.
3. Find your slot's name and change it (for example "Spark" to "CM Punk").
4. Save.

## 5. Bake

Bake the CAK. The baked CAK 56 is what you put on the PS4: see [Install on PS4](installing-mods.md).

Next: [Install on PS4](installing-mods.md)
