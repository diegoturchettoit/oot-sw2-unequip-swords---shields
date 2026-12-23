# Unequip Swords & Shields — Ocarina of Time (Switch 2)

A lightweight, asset-free ExeFS code mod for *The Legend of Zelda: Ocarina of Time* (Nintendo Switch 2) that lets Link **unequip swords and shields** directly from the Equipment menu by pressing **A** on an already-equipped item — just like equipping or swapping them.

## Features
- **Unequip with A: Press **A** on the currently equipped sword or shield to unequip it.
- **ExeFS-Only:** No RomFS assets, model swaps, or save edits required. Uses the game's own native unequip routine (`PouchMgr::unequip`).

## Supported Versions
| Game | Title ID | Version | NSO Build ID | Source Patch | Compiled IPS32 |
|---|---|---|---|---|---|
| The Legend of Zelda: Ocarina of Time (Switch 2) | `0400486024DEC000` | **1.1.1** (`v131072`) | `E0F3CCFAF50065AE4EA01EB5AEB13B1A45DA3348` | [src/1.1.1.pchtxt](src/1.1.1.pchtxt) | `E0F3CCFAF50065AE4EA01EB5AEB13B1A45DA3348.ips` |

## Installation

### Longshot (v4.3+)
Longshot v4.3+ natively applies ExeFS `.pchtxt` patches during build:
1. Open your Longshot profile's `mods/` folder (e.g. `Longshot/data/profiles/default/mods/`).
2. Extract the `UnequipSwordShield/` folder from the release zip into `mods/` (so you have `mods/UnequipSwordShield/exefs/1.1.1.pchtxt`).
3. Open **Longshot Launcher** → **Mods** tab, enable **UnequipSwordShield**, and rebuild when prompted so Longshot recompiles the patched function into the game executable.

### Other Recomps **(Not Maintained)**:
It should be working on other recomps projects if the game version is the same and it supports ExeFS patching. I'm not gonna support other versions.

## How It Works
Inside `PaEquipmentMenu_00::onDecide` (`main+0x033BA470`, VMA `0x833da470`), the game already checks `isEquipped` (`0x80a91080`) and toggles equip/unequip for HeadArmor (`9`) and Boots (`10`), while Swords (`0`) and Shields (`3`) fall through to unconditionally call `PouchMgr::equip` (`0x80a9acd0`).

However, both `isEquipped` (`0x80a91080`) and `PouchMgr::unequip` (`0x833c6a40`) already natively support Weapon (`0`) and Shield (`3`) categories. This patch deduplicates two identical inlined `strnlen` loops inside `PaEquipmentMenu_00::onDecide` to free 17 instructions inline (no external code cave needed), checks whether a focused Weapon/Shield is already equipped, and calls `PouchMgr::unequip` + UI refresh when it is.
