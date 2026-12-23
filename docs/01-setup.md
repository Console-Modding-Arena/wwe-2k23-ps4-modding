---
title: Setup
nav_order: 2
---

# 1. Setup

[Home](../README.md) · **Setup** · [POFO](02-pofo.md) · [Movesets](03-movesets.md) · [FAQ](04-faq.md)

## What you need

- A jailbroken PS4 on firmware **5.05 to 9.00** with **GoldHEN**
- WWE 2K23 on update **1.16 or lower** (recommended, see [Home](../README.md#recommended-version))
- A Windows PC on the same network as the PS4
- One peek/poke tool:
  - [PS4 AIO 1.9.0](https://www.psxhax.com/threads/ps4-aio-v1-9-0-with-7-02-7-55-firmware-support-by-modded-warfare.10036/), or
  - [PS4ToolBox](https://www.psxhax.com/threads/playstation-4-tool-box-2-2-1-140-bo3-1-33-lua-decompiled-dump-by-deathrgh.13308/)
- A hex editor (for example HxD) to open POFO and moveset files
- The POFO and moveset files you want to add

## Attach to the game

1. On the PS4, load **GoldHEN**.
2. Enable **BinLoader** (GoldHEN settings).
3. In the tool, enter the PS4's IP address and pick your firmware.
4. Send the payload to the PS4.
5. Start WWE 2K23 and wait for the **main menu**.
6. In the tool, click **Select process** and choose **eboot.bin**.
7. Click **Re-connect**, then open **Peek Poker** (ALT + P).

You are now ready to poke [POFO](02-pofo.md) and [moveset](03-movesets.md) data.

> Step 3 is marked deprecated in the original post.

## Before you poke anything

Peek (dump) the region you are about to change and save it. If the game crashes or a slot breaks, poke the saved bytes back.

Next: [POFO](02-pofo.md)
