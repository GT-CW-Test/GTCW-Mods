# Custom Battles for Grand Tactician: The Civil War

A fan-made set of plug-ins that adds a **Custom Battles** mode to *Grand Tactician: The Civil War*.
Build two armies from a points budget, pick a map, and fight.

**Status: public beta (v0.1.0-beta.3).** Tested on one game version only, by very few people. Please read [KNOWN_ISSUES.md](KNOWN_ISSUES.md) before you install.

> **The developers of Grand Tactician: The Civil War (1861-1865) were not involved in the creation of this mod and will not offer support for it.**
> Please do not contact them about problems with it. Use this page's [issues](../../issues/new/choose) instead.

## What it adds
- A **Custom Battles** button on the main menu with an army builder (brigades, divisions, commanders, officer names and portraits, flags, and a "Fill the rest for me" button).
- Extra maps: Open Fields, Vicksburg, Puebla, Fort Fisher, river and lake maps, open sea, and a few invented fort and river maps.
- Forts with garrisons, river and open-sea battles with ships as floating batteries.
- A battle AI (CleanAI) and commander effects, so commanders and headquarters perks matter in battle.
- A map editor (open it from the Map Editor button in the main-menu side bar; Ctrl+8 then shows or hides its window), 3D battle replays, and a Ctrl+H list of the mod's hotkeys.
- Optional: a short "newspaper" after a battle, if you run a local llama.cpp server and a model. Nothing else needs it.

## What you need
1. *Grand Tactician: The Civil War* on Steam (you must own it).
2. **BepInEx 5, 64-bit** (not BepInEx 6), from the [BepInEx releases page](https://github.com/BepInEx/BepInEx/releases): the file named like `BepInEx_win_x64_5.4.x.zip`. It is not included here.
   - In Steam, right-click the game, choose **Manage**, then **Browse local files**.
   - Copy **everything inside** the BepInEx zip straight into that folder, next to `The Civil War (1861-1865).exe`.
   - Start the game once and quit. **`BepInEx\LogOutput.log` must now exist.** If it does not, BepInEx is not running and no mod will show up.
3. Optional: the *Whiskey and Lemons* add-on. Without it everything works, but the Customize button (officer items) is hidden.

## Install
1. Go to the [Releases](../../releases) page and download `CustomBattles-v0.1.0-beta.3.zip` and the `.sha256.txt` file next to it.
2. **Check the download (recommended).** In PowerShell, in the folder with the zip, run:
   ```
   Get-FileHash .\CustomBattles-v0.1.0-beta.3.zip -Algorithm SHA256
   ```
   The result must match the number in the `.sha256.txt` file. If it does not, do not install it.
3. Close the game, unzip the package to any folder (not inside the game folder), and double-click `Install.bat`.
   It asks before changing anything and backs up every file it replaces.
4. The full guide, including the optional balance numbers, is in `README.txt` inside the zip.

Windows SmartScreen or your antivirus may warn about the unsigned `.dll` files and scripts. That is expected for unsigned plug-ins. Please check the hash as above, and do not turn your antivirus off.

## Take it out again
Open the `GTmod_PlanA_backup` folder inside your game folder and double-click `Uninstall.bat`. It restores every file it replaced and removes every file it added.

## Report a problem or give balance feedback
Open an [issue](../../issues/new/choose) and choose **Bug report** or **Balance or price suggestion**.
Attach `BepInEx\LogOutput.log` from your game folder, copied **before you start the game again** (each start overwrites it).
Reports are public, and log files can contain your Windows user name. Please replace it with `USER` first.

## License
Free to use, share and change, not to be sold: [CC BY-NC 4.0](LICENSE.md). Use it at your own risk.

## What is not included
- No game files and no decompiled game code. Everything the mod needs from the game is read from your own copy when you first start it.
- No *Whiskey and Lemons* content. Officer items appear only if you own that add-on.
- No flags or portraits from other mods. Only public-domain or CC0 pictures are included.
- BepInEx and Harmony belong to their own authors and are not bundled.

## Credits
Flag and portrait originals are mainly from Wikimedia Commons and Wikipedia, with thanks also to the North Carolina Historic Sites and the U.S. Army Center of Military History collections for background on some maps and pictures.

This is a free fan project. It is not made by, or connected with, the game's developers or publisher, and it must not be sold.
