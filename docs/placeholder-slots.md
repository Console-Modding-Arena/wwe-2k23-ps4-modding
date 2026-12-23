---
title: Placeholder slots
nav_order: 7
---

# Placeholder slots

[Home](../README.md) · [Setup](setup.md) · [Add a superstar](adding-a-superstar.md) · [Install on PS4](installing-mods.md) · [POFO](pofo.md) · [Movesets](movesets.md) · **Slots** · [FAQ](faq.md)

The [Character Placeholder mod](https://smacktalks.org/forums/topic/81195-character-placeholder-mod-for-wwe2k23-version-28-for-patch-update-120/) by **BlindedByTheGrace** unlocks **80 unused slots**. Each one has a placeholder name you rename in the SDB editor. This table is copied from the v2.8 slot list (`Placeholder mod slots (2 pages).pdf`), for quick lookup.

**v2.2a** (the version used with this guide) has **slots 1 to 24** of this table, with the same IDs. Two placeholder names differ in v2.2a: 613 is "ZOMBIE SASHA BANKS" and 493 is "TONI STORM". Its slot list only gives the `charprofiletable.roster` bytes (for example `DB 01 EF 00 DB 01` for 475), not the POFO search bytes.

- **Slot ID:** use it for the character folder, attire folder, file names and render (see [Add a superstar](adding-a-superstar.md)).
- **POFO search bytes:** what to **Find** in Peek Poker to land on the slot's POFO entry (see [POFO](pofo.md#poking-a-pofo)). These are for the layout used since update 1.12.
- **Alt attires:** extra attire placeholders the slot has, where listed.

> **Never pick an empty placeholder slot in a match.** These slots have no model until you install a mod in them, and the game crashes when the match loads.

| # | Slot ID | Placeholder name | POFO search bytes | Alt attires |
|---|---------|------------------|-------------------|-------------|
| 1 | 613 | SASHA BANKS (103F64CA) | `65 02 01 00 50 03` |  |
| 2 | 735 | MANDY ROSE | `DF 02 01 00 DF 02` |  |
| 3 | 355 | NAOMI | `63 01 01 00 63 01` |  |
| 4 | 106 | ADAM COLE | `6A 00 00 00 6A 00` | 4 |
| 5 | 475 | PUNK | `DB 01 00 00 DB 01` | 4 |
| 6 | 476 | KEITH LEE | `DC 01 00 00 DC 01` |  |
| 7 | 477 | DRIFTER RODERICK STRONG | `DD 01 00 00 DD 01` |  |
| 8 | 478 | DRIFTER ANDRADE | `DE 01 00 00 DE 01` |  |
| 9 | 479 | DRIFTER MOJO RAWLEY | `DF 01 00 00 DF 01` |  |
| 10 | 480 | DRIFTER MURPHY | `E0 01 00 00 E0 01` |  |
| 11 | 481 | GLAM ROCK EC3 | `E1 01 00 00 E1 01` |  |
| 12 | 482 | ROAD DOGG JESSE JAMES | `E2 01 00 00 E2 01` |  |
| 13 | 483 | GIFTED TUCKER | `E3 01 00 00 E3 01` |  |
| 14 | 484 | GIFTED OTIS | `E4 01 00 00 E4 01` |  |
| 15 | 485 | KYLE O'REILLY | `E5 01 00 00 E5 01` |  |
| 16 | 486 | DRIFTER XAVIER WOODS | `E6 01 00 00 E6 01` |  |
| 17 | 487 | DRIFTER AKIRA TOZAWA | `E7 01 00 00 E7 01` |  |
| 18 | 488 | DRIFTER THE MIZ | `E8 01 00 00 E8 01` |  |
| 19 | 489 | DRIFTER TONY NESE | `E9 01 00 00 E9 01` |  |
| 20 | 490 | DRIFTER BOBBY LASHLEY | `EA 01 00 00 EA 01` |  |
| 21 | 492 | CYBERCOP AKAM | `EC 01 00 00 EC 01` |  |
| 22 | 493 | FINAL GIRL DANA BROOKE | `ED 01 01 00 ED 01` |  |
| 23 | 494 | ANTI-VIRUS CARMELLA | `EE 01 01 00 EE 01` |  |
| 24 | 495 | ANTI-VIRUS TAMINA | `EF 01 01 00 EF 01` |  |
| 25 | 460 | THE SWAMPFATHER | `CC 01 00 00 CC 01` |  |
| 26 | 461 | UNLEASHED ORTON | `CD 01 00 00 CD 01` |  |
| 27 | 467 | JIMMY GARVIN | `D3 01 00 00 D3 01` |  |
| 28 | 468 | ALI FORTUNE FIGHTER | `D4 01 00 00 D4 01` |  |
| 29 | 579 | SAMOA JOE | `43 02 00 00 43 02` |  |
| 30 | 949 | Pat McAffee | `B5 03 00 00 B5 03` |  |
| 31 | 1011 | WARRIOR RUBY RIOTT | `F3 03 01 00 F3 03` |  |
| 32 | 1012 | WARRIOR SARAH LOGAN | `F4 03 01 00 F4 03` |  |
| 33 | 1000 | CHRIS JERICHO '10 | `E8 03 00 00 E8 03` | 3 |
| 34 | 1001 | BIG SHOW 3 | `E9 03 00 00 E9 03` |  |
| 35 | 1002 | JEFF HARDY 2 | `EA 03 00 00 EA 03` |  |
| 36 | 1003 | REILLY FLASH '15 | `EB 03 00 00 EB 03` |  |
| 37 | 1004 | LUKE HARPER '14 | `EC 03 00 00 EC 03` |  |
| 38 | 1005 | RUSEV 2 | `ED 03 00 00 ED 03` |  |
| 39 | 1006 | BRYAN DANIELSON '03 | `EE 03 00 00 EE 03` |  |
| 40 | 1036 | MAXXINE DUPRI | `0C 04 01 00 0C 04` | 1 |
| 41 | 817 | TONI STORM ** | `31 03 01 00 31 03` | 1 |
| 42 | 1007 | MAX DUPRI | `EF 03 00 00 EF 03` | 1 |
| 43 | 1008 | HAKU | `F0 03 00 00 F0 03` | 1 |
| 44 | 1009 | ALEISTER BLACK 2 | `F1 03 00 00 F1 03` | 3 |
| 45 | 1010 | WARRIOR MICKIE JAMES | `F2 03 00 00 F2 03` | 3 |
| 46 | 1013 | JOJO | `F5 03 01 00 F5 03` | 2 |
| 47 | 1014 | BAD HAIR DAY | `F6 03 01 00 F6 03` | 2 |
| 48 | 1015 | FINAL GIRL LANA | `F7 03 01 00 F7 03` | 3 |
| 49 | 1016 | FINAL GIRL MARYSE | `F8 03 01 00 F8 03` | 3 |
| 50 | 1017 | ANTI-VIRUS LACEY EVANS | `F9 03 01 00 F9 03` | 3 |
| 51 | 1018 | HACKER ASUKA | `FA 03 01 00 FA 03` | 3 |
| 52 | 1019 | HACKER IO SHIRAI | `FB 03 01 00 FB 03` | 3 |
| 53 | 1020 | AIDEN ENGLISH 1 | `FC 03 00 00 FC 03` | 3 |
| 54 | 1021 | BIG BAD BROCK LESNAR | `FD 03 00 00 FC 03` | 3 |
| 55 | 1022 | SURVIVOR ROMAN REIGNS | `FE 03 00 00 FC 03` | 3 |
| 56 | 1023 | SURVIVOR ELIAS | `FF 03 00 00 FC 03` | 3 |
| 57 | 491 | DIAMOND DALLAS PAGE '98 | `EB 01 00 00 EB 01` | 1 |
| 58 | 499 | CARLITO | `F3 01 00 00 F3 01` | 2 |
| 59 | 500 | STRICKLAND | `F4 01 00 00 F4 01` | 10 |
| 60 | 848 | SASHA BANKS '16 | `50 03 01 00 65 02` | 1 |
| 61 | 399 | ROWAN '19 | `8F 01 00 00 8F 01` | 3 |
| 62 | 720 | STING 88 | `D0 02 00 00 D0 02` | 3 |
| 63 | 721 | MARK ANDREWS | `D1 02 00 00 D1 02` | 3 |
| 64 | 722 | JAXSON RYKER | `D2 02 00 00 D2 02` | 3 |
| 65 | 723 | BIG BAD BRAUN STROWMAN | `D3 02 00 00 D3 02` | 3 |
| 66 | 724 | CYBERCOP MURPHY | `D4 02 00 00 D4 02` | 3 |
| 67 | 725 | CYBERCOP DOLPH ZIGGLER | `D5 02 00 00 D5 02` | 3 |
| 68 | 726 | CYBERCOP REZAR | `D6 02 00 00 D6 02` | 3 |
| 69 | 727 | DDP'92 | `D7 02 00 00 D7 02` | 3 |
| 70 | 501 | RICKY STEAMBOAT '91 | `F5 01 00 00 F5 01` | 3 |
| 71 | 502 | SCAVENGER VELVETEEN DREAM | `F6 01 00 00 F6 01` | 3 |
| 72 | 503 | DUSTY RHODES '85 | `F7 01 00 00 F7 01` | 3 |
| 73 | 504 | DRIFTER ROBERT ROODE | `F8 01 00 00 F8 01` | 3 |
| 74 | 506 | CYBERNAOMI | `FA 01 01 00 FA 01` | 3 |
| 75 | 508 | BARON CORBIN | `FC 01 00 00 FC 01` | 3 |
| 76 | 509 | SAMANTHA URAI | `FD 01 01 00 70 02` | 3 |
| 77 | 512 | ROBOT HUNTER KEITH LEE | `00 02 00 00 00 02` | 3 |
| 78 | 513 | ROBOT HUNTER ADAM COLE | `01 02 00 00 01 02` | 3 |
| 79 | 514 | ROBOT HUNTER THE MIZ | `02 02 00 00 02 02` | 3 |
| 80 | 515 | DRIFTER MATT RIDDLE | `03 02 00 00 03 02` | 3 |

Toni Storm's placeholder was moved to slot **817** so her entrance glasses work (they are linked to her original slot).

## Base game superstars with extra attire slots

| Slot ID | Superstar | Free attire slots |
|---------|-----------|-------------------|
| 368 | Roman Reigns | 5, 6, 7, 8 (SummerSlam attire is 4) |
| 369 | Seth Rollins | 5, 6, 7 |
| 576 | Finn Balor | Judgment Day attire 2 |
| 922 | Damian Priest | Judgment Day attire 2 |
| 816 | Rhea Ripley | Judgment Day attire 4 |
| 919 | Shotzi | Survivor Series 2022 attire 2 |
| 610 | AJ Styles | WrestleMania 33 attire |
| 923 | Dominik Mysterio | Backlash 2022 attire 3 |
| 621 | Asuka | WrestleMania 34 and Royal Rumble 2023 attires |
| 863 | Zelina Vega | Attire slot 2 |
| 1025 | Cody Rhodes | Attire slots 2 to 10 |

For Cody Rhodes' attires 2 to 10, name the character folder `1025_Superstar2` (not `1025_Cody_Rhodes2`), the attire folder `1025_Attire2`, and the files inside `1025_Attire.mdl`, `1025_Attire.mtls`, and so on.

## Title belt placeholder slots

Six belt slots: **185, 186, 187, 188, 190, 191**. Each has three placeholder names to rename in the SDB editor and a render named `<slot>_Championship.dds` in `UI/Render`. Belts in these slots need a `havok` folder (included in the mod), or the game hangs when the title holder is picked. Full details are in the mod's `TITLE BELT PLACEHOLDER INFORMATION v2.5.txt`.

Next: [FAQ](faq.md)
