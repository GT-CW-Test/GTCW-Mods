# Changelog

All notable changes to this mod are listed here, newest first.
Version numbers: `0.x.y-beta.n` means a test version. Please read `KNOWN_ISSUES.md` before reporting a problem.

## v0.1.0-beta.3 (first public beta)

Tested on: Grand Tactician: The Civil War, Steam build 14703114, with BepInEx 5 (64-bit).

- Same mod files as beta.2. Only the guide changed: clearer BepInEx steps, how to report problems, and the
  campaign-map warning.
- Added a license (CC BY-NC 4.0) and the developers' not-involved note.

## v0.1.0-beta.2

Tested on: Grand Tactician: The Civil War, Steam build 14703114, with BepInEx 5 (64-bit).

- Fixed: "Start battle" did nothing on installs where the battle template folder has no `ships.dat`.
- A problem while starting a battle now shows a red message instead of failing silently.

## v0.1.0-beta.1 (first closed beta)

Release date: *(fill in when uploaded)*
Tested on: Grand Tactician: The Civil War, Steam build 14703114, with BepInEx 5 (64-bit).

### What is in this version
- **Custom Battles** on the main menu: build two armies from a points budget, choose a map, and fight.
  Includes the army builder (brigades, divisions, commanders, officer names and portraits, battle flags),
  and a "Fill the rest for me" button.
- **Extra maps**: Open Fields, Vicksburg, Puebla, Fort Fisher, Birch Hill Lake, Great Lake, Broad River,
  Open Sea, and a few invented fort and river maps. They use the game's own base maps by number only.
- **Forts, rivers and ships**: forts with garrisons, river and open-sea battles with ships as floating batteries.
- **CleanAI**: the battle AI.
- **CommandEffects**: commander skills and headquarters perks have an effect in battle.
- **Map editor** (a button in the main-menu side bar; Ctrl+8 shows or hides its window) and **3D battle replays**.
- **Hotkeys list** (press Ctrl+H).
- **Installer and uninstaller** (`Install.bat`, `Uninstall.bat`). The installer backs up every file it would
  replace and asks before changing the three balance files (optional, strongly recommended).
- **Newspaper after a battle** (needs a local llama.cpp server and a model; without them it does nothing).

### What is NOT in this version
- No game files, no decompiled game code, no Whiskey and Lemons content. Everything the mod needs from the
  game is read from your own copy at run time.
- No officer portraits or flags from other mods. Only public-domain or CC0 flags and portraits are included.
- The experimental soldier's-eye camera and the frame-generation tool are held back for a later version.

### Changes made just before this build
- "Fill the rest for me" no longer puts infantry and artillery into the same division. *(confirmed in game)*
- 3D replays show the custom map's own victory points. *(built, not confirmed)*
- The ships test panel moved to Ctrl+Insert, because Keypad 0 without NumLock clashed with it. *(built, not confirmed)*
- CleanAI now starts switched on for the enemy side. *(built, not confirmed)*
- Planted woods now also paint the game's forest ground, so troops in woods are slowed and tired. *(built, not tried in a battle)*
- If every game key binding in `Config\hotkeys.dat` is blank (WASD and Esc stop working), the mod restores the
  standard keys at start and keeps the broken file as `hotkeys.dat.broken-allNone`. *(built, not run in game)*
