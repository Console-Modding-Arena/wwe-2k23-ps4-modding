---
title: Install on PS4
nav_order: 4
---

# Install on PS4

[Home](../README.md) · [Setup](setup.md) · [Add a superstar](adding-a-superstar.md) · **Install on PS4** · [POFO](pofo.md) · [Movesets](movesets.md) · [FAQ](faq.md)

You have a baked **CAK 56** from [Add a superstar](adding-a-superstar.md). There are two ways to get it into the game:

| | Method | Good for |
|-|--------|----------|
| A | **Application File Redirection (AFR):** swap the file, no install | Testing. Undo by deleting one file. |
| B | **Update with the mod:** build an update PKG that already contains your CAK | A finished setup you don't want to re-copy |

Whichever you use, keep a copy of the **original** CAK 56.

## A. Application File Redirection (swap)

GoldHEN's **AFR** plugin makes the game read a file from `/data/GoldHEN/AFR/` instead of its own folder (`/app0/`). Your baked CAK is "swapped in" without touching the installed game.

### One-time setup

1. Load **GoldHEN 2.3 or newer**.
2. In GoldHEN's **Plugins** menu, enable loading plugins.
3. Download `afr.prx` from the [GoldHEN Plugins Repository releases](https://github.com/GoldHEN/GoldHEN_Plugins_Repository/releases/latest) and put it in `/data/GoldHEN/plugins/` (use GoldHEN's FTP server).
4. In `/data/GoldHEN/plugins.ini`, load it for WWE 2K23 only. Replace `CUSAxxxxx` with your copy's title ID (Settings, or the game's info screen):

   ```ini
   [CUSAxxxxx]
   /data/GoldHEN/plugins/afr.prx
   ```

### Swap in your CAK

1. Find where CAK 56 sits inside the game folder (`/app0/...`).
2. Copy your baked CAK 56 to the **same path** under `/data/GoldHEN/AFR/CUSAxxxxx/`.
   Example from the plugin docs: `/app0/hello_afr.txt` → `/data/GoldHEN/AFR/CUSA00001/hello_afr.txt`.
3. Start the game. It now loads your CAK.

**To undo:** delete the file from `/data/GoldHEN/AFR/CUSAxxxxx/` and restart the game.

## B. Update with the mod

Build a game update (patch PKG) where CAK 56 is your baked one, then install it like any update with GoldHEN's **Package Installer** (Debug Settings). The game then loads your mod with no plugin.

- Build it on top of the update you have, **1.16 or lower** (see [Recommended version](../README.md#recommended-version)).
- To go back to the clean game, reinstall the original update.
- Never share the PKG: it contains game files.

Next: [POFO](pofo.md)
