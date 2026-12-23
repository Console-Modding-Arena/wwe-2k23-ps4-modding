---
title: Home
nav_order: 1
permalink: /
---

# WWE 2K23 PS4 Modding Wiki

**Add superstars to WWE 2K23 on a jailbroken PS4: bake them into `bakedfile56.cak`, install it, then poke their POFO (wrestler info) and moveset into game memory.**

This wiki is the maintained home of the tutorial I (Preston176) published on PSXHax:
[WWE 2K23 PS4 POFO and MOVESET Tutorial by Preston176](https://www.psxhax.com/threads/wwe-2k23-ps4-pofo-and-moveset-tutorial-by-preston176.15777/) (June 6, 2023).
Video version: *WWE 2K23 PS4 MODDING | ADDING SUPERSTARS+POFO & MOVESET* on [YouTube](https://www.youtube.com/watch?v=xrsLWV4TWwY).

Part of [Console Modding Arena](https://github.com/Console-Modding-Arena). Questions and testing on [Discord](https://discord.gg/UhgCaxv9ZY).

## Recommended version

| Game | Update | Firmware | Status |
|------|--------|----------|--------|
| WWE 2K23 (PS4) | **1.16 or lower** | 5.05 to 9.00 (GoldHEN) | Recommended. Tested by the author on 1.16 |

The original PSXHax post does not name a game version. I (Preston176) later tested the addresses by hand on update **1.16**, so **1.16 or lower** is the recommendation. Updates newer than 1.16 are untested and may move the data. See the [FAQ](docs/faq.md#which-game-update-should-i-use).

## Pages

1. [Setup](docs/setup.md): what you need, and how to attach to the game
2. [Add a superstar (CAK)](docs/adding-a-superstar.md): placeholder mod, slot, render, name, bake into `bakedfile56.cak`
3. [Install on PS4](docs/installing-mods.md): file redirection (AFR) swap, or an update with the mod
4. [POFO](docs/pofo.md): the wrestler info table, its address, and the file layout
5. [Movesets](docs/movesets.md): per-slot addresses, and the one-slot shortcut
6. [Placeholder slots](docs/placeholder-slots.md): the 80 unlocked slots, with POFO search bytes
7. [FAQ and troubleshooting](docs/faq.md)

## Quick reference

| Data | Address | Length |
|------|---------|--------|
| POFO | `0x11BA600000` | `0x400000` |
| Moveset, wrestler ID 479 | `0x4908C88` and `0x4CC9850` | `0x15E8` each |
| Moveset, wrestler ID 480 | `0x490A270` and `0x4CCAE38` | `0x15E8` each |

## Ground rules

- **Your PS4, your games.** For games you own on a PS4 you own. No piracy: do not ask for or share game files.
- **Offline only.**
- **Back up first.** Dump a region before you poke it, so you can restore it.

## Credits

- **Tony Blair** and **Lammergeyer**: addresses and lengths
- **BlindedByTheGrace**: [Character Placeholder mod](https://smacktalks.org/forums/topic/81195-character-placeholder-mod-for-wwe2k23-version-28-for-patch-update-120/) and its slot list (**Nattycatzz**: Naomi entrance glasses fix in it)
- **Mike PWM** and the **Preset Project**: POFO and moveset files
- **Pro Wrestling Mods**: CakeTools
- **Meta**: SDB editor
- **CyB1K**: [PS4 Fake PKG Tools 3.87](https://github.com/CyB1K/PS4-Fake-PKG-Tools-3.87) (with credit to flat_z, cfwprophet, SocraticBliss, TheRadziu)
- **Modded Warfare**: PS4 Patch Builder, PS4 AIO
- **DeathRGH**: PS4ToolBox
- **SiSTR0** and **jocover**: GoldHEN AFR plugin
- **Haruto** (Haruto#3944): 2K23 wrestler and slot ID list
- **tekken57**: the [WWE 2K19 PS4 Mod Ports and Modding Tutorial](https://www.psxhax.com/threads/wwe-2k19-ps4-mod-ports-and-modding-tutorial-by-tekken57.8221/) this method follows
- **PSXHax** for featuring the tutorial
