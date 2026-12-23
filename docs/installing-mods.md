---
title: Install on PS4
nav_order: 4
---

# Install on PS4

[Home](../README.md) · [Setup](setup.md) · [Add a superstar](adding-a-superstar.md) · **Install on PS4** · [POFO](pofo.md) · [Movesets](movesets.md) · [Slots](placeholder-slots.md) · [FAQ](faq.md)

You have a baked **`bakedfile56.cak`** from [Add a superstar](adding-a-superstar.md). In the game it lives at the root: `/app0/bakedfile56.cak`. Two ways to replace it with yours:

| | Method | Good for |
|-|--------|----------|
| A | **Application File Redirection (AFR):** swap the file, nothing installed | Testing. Undo by deleting one file. |
| B | **Update with the mod:** build an update PKG that contains your CAK | A finished setup that loads with no plugin |

Whichever you use, keep a copy of the **original** `bakedfile56.cak`.

## A. Application File Redirection (swap)

GoldHEN's **AFR** plugin (by SiSTR0 and jocover) makes the game read a file from `/data/GoldHEN/AFR/<title ID>/` instead of its own folder (`/app0/`).

### One-time setup

1. Load **GoldHEN 2.3 or newer**.
2. In GoldHEN's **Plugins** menu, enable loading plugins.
3. Download `afr.prx` from the [GoldHEN Plugins Repository releases](https://github.com/GoldHEN/GoldHEN_Plugins_Repository/releases/latest) and put it in `/data/GoldHEN/plugins/` (use GoldHEN's FTP server).
4. In `/data/GoldHEN/plugins.ini`, load it for WWE 2K23 only. Replace `CUSAxxxxx` with your copy's title ID (shown in the game's info, or in the folder name under `/user/app/`):

   ```ini
   [CUSAxxxxx]
   /data/GoldHEN/plugins/afr.prx
   ```

### Swap in your CAK

1. Copy your baked file to:

   ```
   /data/GoldHEN/AFR/CUSAxxxxx/bakedfile56.cak
   ```

2. Start the game. It now reads your CAK instead of `/app0/bakedfile56.cak`.

**To undo:** delete `/data/GoldHEN/AFR/CUSAxxxxx/bakedfile56.cak` and restart the game.

## B. Update with the mod

Build a game update (patch PKG) from **your own dump** of your update (1.16 or lower), with `bakedfile56.cak` replaced by yours. Then install it like any update.

### With Orbis FPKG tools (CyB1K, 3.87)

Download [PS4 Fake PKG Tools 3.87 by CyB1K](https://github.com/CyB1K/PS4-Fake-PKG-Tools-3.87). Use the latest version there; older versions don't work.

1. Have your dumped update folder named `CUSAxxxxx-patch`.
   - If you extracted an update PKG instead: extract it with `orbis-pub-chk.exe`, rename `Image0` to `CUSAxxxxx-patch`, move the files from `Sc0` into `CUSAxxxxx-patch\sce_sys\`, and delete `Sc0`.
2. Replace `CUSAxxxxx-patch\bakedfile56.cak` with your baked one.
3. **Back up `sce_sys\param.sfo`** somewhere else first. Generating the project can change and corrupt it if folders are named wrong.
4. Run `gengp4_patch.exe` on `CUSAxxxxx-patch` and save the `.gp4` project.
5. Open the `.gp4` in `orbis-pub-gen.exe`.
6. In **Command → Project Settings → Patch** tab, set **Application Package** to your base game PKG.
7. Build the PKG.

Don't copy files from the base game's `sce_sys` into the patch's `sce_sys`: that can put a keystone in the update.

### With PS4 Patch Builder (Modded Warfare)

[PS4 Patch Builder](https://www.psxhax.com/threads/ps4-patch-builder-for-building-modded-update-pkgs-by-modded-warfare.7112/) (v1.3.3) is a GUI made for building modded update PKGs. It does the same job with fewer manual steps; follow the video tutorial linked in that thread. The thread marks it as deprecated, so if it fails, use the Orbis tools above.

### Install

1. Copy the PKG to the PS4 (USB or FTP).
2. Install it with GoldHEN's **Package Installer** (Debug Settings).
3. Start the game. To go back to the clean game, reinstall your original update.

**Never share the PKG.** It contains game files.

Next: [POFO](pofo.md)
