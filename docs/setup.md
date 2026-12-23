---
title: Setup
nav_order: 2
---

# Setup

[Home](../README.md) · **Setup** · [Add a superstar](adding-a-superstar.md) · [Install on PS4](installing-mods.md) · [POFO](pofo.md) · [Movesets](movesets.md) · [Slots](placeholder-slots.md) · [FAQ](faq.md)

## What you need

- A jailbroken PS4 on firmware **5.05 to 9.00** with **GoldHEN**
- WWE 2K23 on update **1.16 or lower** (recommended, see [Home](../README.md#recommended-version))
- A Windows PC on the **same network** as the PS4 (LAN cable or Wi-Fi)
- **CakeTools** and the **SDB editor** (Meta), plus the **Character Placeholder mod**, for [adding the superstar](adding-a-superstar.md#tools)
- One peek/poke tool:
  - [PS4 AIO 1.9.0](https://www.psxhax.com/threads/ps4-aio-v1-9-0-with-7-02-7-55-firmware-support-by-modded-warfare.10036/), or
  - [PS4ToolBox](https://www.psxhax.com/threads/playstation-4-tool-box-2-2-1-140-bo3-1-33-lua-decompiled-dump-by-deathrgh.13308/) by DeathRGH (used in the video)
- A hex editor (for example HxD) to open POFO and moveset files
- The POFO and moveset files you want to add (the video's came from Mike PWM and the Preset Project)

## Attach to the game

Video: [05:15](https://www.youtube.com/watch?v=xrsLWV4TWwY&t=315s).

1. On the PS4, load **GoldHEN**.
2. Note the PS4's IP address (turning on GoldHEN's FTP server shows it).
3. Enable **BinLoader** (GoldHEN settings).
4. In the tool, enter the IP address. The port is **9090** (GoldHEN's BinLoader default, unless you changed it).
5. Click **Send payload**. Wait for "payload injected successfully".
6. Start WWE 2K23 and wait for the **main menu**.
7. Open **Console tools → Peek Poker** (ALT + P). If it says not connected, click **Re-connect**.
8. Attach to **eboot.bin**.

You are now ready to poke [POFO](pofo.md) and [moveset](movesets.md) data.

> The original post's step "pick your firmware" is deprecated: newer tools only need the IP.

## Before you poke anything

Peek (dump) the region you are about to change and save it. If the game crashes or a slot breaks, poke the saved bytes back.

Next: [POFO](pofo.md)
