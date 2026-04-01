# Dragon Age: Origins - Steam Deck Compatibility & Environment Fixes for Unofficial Remaster and the Lighting Mod

This repository contains surgical configuration replacements for the **Unofficial Remaster** and **Lighting Enhanced** mods. These specific files resolve high-resolution texture "shimmering" (wind artifacts) and the "Asset Not Found" errors caused by Windows-style backslashes in the original mod code.

---

## 🛑 MANDATORY PREREQUISITES

Before applying these fixes, ensure your game environment is prepared:

1.  **4GB Patch (LAA):** **REQUIRED.** You must patch your `DAOrigins.exe` to allow 4GB of RAM usage. Without this, the Unofficial Remaster textures will cause an immediate crash.
2.  **GE-Proton:** Highly recommended to fix broken pre-rendered cutscenes (the "color bar" bug) and ensure shader stability.
3.  **Steam Launch Options:** Add `RADV_DEBUG=nodcc %command%` to your game properties.

---

## 🛠 Included Fixes

### 1. `Main.h` (The "Clean Sweep" Pathing Fix)
* **Target Mod:** Lighting Enhanced (SweetFX Shaders)
* **The Fix:** I stripped the `SweetFX\Shaders\` directory prefix from every `#include` line.
* **Why:** Linux/Proton cannot resolve backslashes (`\`) in file paths. By removing the pathing, the mod looks in its current directory ("next door"), allowing the "Vibrant Fantasy" preset to load correctly on SteamOS.

### 2. `DragonAge.ini` (The Environment Fix)
* **The Fix:** Added 3 lines to the `[Video]` section to disable procedural wind.
* **Why:** Stops high-resolution foliage from "shimmering" and flickering on the handheld screen.
* **Added Lines:**
    * `DisableTreeWind=1`
    * `DisableClothWind=1`
    * `UseSimpleInclusion=1`

### 3. `dxvk.conf` (DirectX Stability)
* **The Fix:** A 6-line block to optimize D3D9 performance.
* **Why:** Prevents micro-stutters and improves shader delivery on the Steam Deck.

---

## 🚀 Installation (Steam Deck / Linux)

**IMPORTANT:** Do not move these files to new folders; you must **REPLACE** the existing files in your game directory with the versions provided here.

### Step 1: Replace Pathing Fix
**Replace** the existing `Main.h` in your Shaders folder:
`~/.local/share/Steam/steamapps/common/Dragon Age Ultimate Edition/bin_ship/SweetFX/Shaders/Main.h`

### Step 2: Replace Environment Fix
**Replace** the existing `DragonAge.ini` in your Settings folder:
`~/.local/share/Steam/steamapps/compatdata/47810/pfx/drive_c/users/steamuser/Documents/BioWare/Dragon Age/Settings/DragonAge.ini`

### Step 3: Replace Stability Fix
**Replace** (or add) `dxvk.conf` in the executable folder:
`~/.local/share/Steam/steamapps/common/Dragon Age Ultimate Edition/bin_ship/dxvk.conf`

> **Note:** If your game is installed on an SD card, the path will start with `/run/media/mmcblk0p1/steamapps/` instead of `.local`. In Desktop Mode, press **Ctrl + H** to reveal hidden folders.

---

## ⚖️ Credits
* **Unofficial Remaster** by the Remaster Team.
* **Lighting Enhanced** by the original mod author.
* **Steam Deck Pathing & Wind Cleanup** by Tim Nelson.
