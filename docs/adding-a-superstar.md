---
title: Add a superstar (CAK)
nav_order: 3
---

# Add a superstar (CAK)

[Home](../README.md) · [Setup](setup.md) · **Add a superstar** · [Install on PS4](installing-mods.md) · [POFO](pofo.md) · [Movesets](movesets.md) · [Slots](placeholder-slots.md) · [FAQ](faq.md)

This part is done on the PC. You build a mods folder with the placeholder mod plus your superstar, give them a slot, a render and a name, then **bake** it into `bakedfile56.cak`. After that you [install it on the PS4](installing-mods.md) and give the superstar their [POFO](pofo.md) and [moveset](movesets.md).

Video: [00:24 to 05:12](https://www.youtube.com/watch?v=xrsLWV4TWwY&t=24s).

## Why bakedfile56.cak (index 56)

**Recommended:** bake all your mods into **`bakedfile56.cak`**, which sits at the **root** of the game folder.

- Index 56 only holds the **showcase videos**. Nothing else in the game needs it.
- So you can bake it **blank**: only your mods folder goes in, without carrying over (and bloating it with) the original game files.
- Every mod (superstars, renders, strings, belts) lives in that one file. One file to install, one file to swap back.

While your CAK replaces it, the original showcase videos won't play. Keep a copy of the original `bakedfile56.cak` to go back.

## Tools

| Tool | Used for |
|------|----------|
| **CakeTools** ([Pro Wrestling Mods](https://prowrestlingmods.io/wiki/link/9)) | Viewing, extracting and **baking** 2K23 CAK files. Public release May 2023. The placeholder mod requires it. |
| **SDB editor** from **Meta** | Renaming the placeholder names (strings). Older CakeTools builds shipped their own SDB editor; use the Meta one. |
| [Character Placeholder mod](https://smacktalks.org/forums/topic/81195-character-placeholder-mod-for-wwe2k23-version-28-for-patch-update-120/) by BlindedByTheGrace | 80 unlocked unused slots, with placeholder names and renders already set up |

### Which placeholder mod version

Match the mod to your game update. Both come from the same [Smacktalks thread](https://smacktalks.org/forums/topic/81195-character-placeholder-mod-for-wwe2k23-version-28-for-patch-update-120/), which the author retitles for each new version, so older links may only be in its replies.

| Version | Game update | Use it when |
|---------|-------------|-------------|
| **v2.2a** | 1.16 or lower | **Recommended with this guide.** The version used in the video. 24 character slots. |
| **v2.8** | **1.20** | You are on 1.20. 80 character slots, plus slots for content from updates 1.18 and 1.19. |

On 1.16, avoid the slots v2.8 adds for later updates: the models are not in your game. These are the 1.18 MyFaction slots (547 Randy Orton, 548 Booker T, 549 Stunning Steve Austin, plus extra attires for 105, 358 and 612) and the 1.19 MyFaction slots (1058 Lily, 658 Scott Steiner, 651 Alexa Bliss Dark, 655 Bad Bunny 23, 964 attire 3).

## 1. Set up the mods folder with the placeholder mod

1. Copy every folder inside the placeholder mod's `_mods` folder into **your own mods folder** (the one you will bake).
2. Pick a free slot from the [slot list](placeholder-slots.md). **Any listed slot works** (v2.2a has slots 1 to 24 of that list). The video uses **475** (placeholder name "PUNK").

> Don't use an empty placeholder slot in a match: with no mod in it, the game crashes when the match loads.

## 2. Add the superstar

Example: a CM Punk mod whose folder is `354_CM_Punk_2022`, going into slot 475. The video uses the [CM Punk AEW pack](https://prowrestlingmods.io/file/92d6ef5376d855027da2b285fe77591b), which came as ID 727.

1. Put the mod's folder in your mods folder's `Characters` folder.
2. Rename the **character folder** to `<slot>_Superstar`: `354_CM_Punk_2022` → `475_Superstar`.
3. Rename the **attire folder** to `<slot>_Attire`: `354_Default_Attire` → `475_Attire`.
4. Rename the **files** inside the attire folder to the new ID: `354_Attire.mdl` → `475_Attire.mdl`, `354_Attire.mtls` → `475_Attire.mtls`, and so on for every file.
5. Delete any other attires. Alternate attires need another tool and are not covered here (some slots have attire placeholders, see [Slots](placeholder-slots.md#base-game-superstars-with-extra-attire-slots)).

## 3. Add the render

1. Put the render in `UI/Render` in your mods folder.
2. Name it `<slot>_Render.dds`: `475_Render.dds`. The placeholder mod already has placeholder renders there; replace the one for your slot.
3. It **must be DDS**.

## 4. Change the name (strings)

The slot still shows its placeholder name (slot 475 shows "PUNK"):

1. Open the game's SDB file in the **SDB editor**. It is part of the base game or update files; extract it once and keep a copy.
2. Search for the placeholder name and change it (for example "PUNK" to "CM Punk").
3. Save, and include the edited SDB in your mods folder.

## 5. Bake

Bake your mods folder with CakeTools into **`bakedfile56.cak`**. That file is what goes on the PS4: see [Install on PS4](installing-mods.md).

Next: [Install on PS4](installing-mods.md)
