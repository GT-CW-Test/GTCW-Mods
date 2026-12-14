# Known issues (v0.1.0-beta.3)

This is a beta. It has been tested on **one game version (Steam build 14703114)**, by very few people.
If your problem is listed here, you do not need to report it again, but extra details are welcome.
To report something new, open an issue and pick "Bug report".

## Before anything else
- Run `Uninstall.bat` first if the game will not start. It puts your game back as it was.
- Check `BepInEx\LogOutput.log` in your game folder. Lines with `[Error]` show what failed.
- Install only on the tested game build. After a game update the balance numbers are refused until the mod is updated.
- Your antivirus or Windows SmartScreen may warn about the `.dll` files or the installer scripts, because
  they are not signed. If you are unsure, check the SHA-256 hash from the release page against your download.
  Please do not turn your antivirus off.

## Not yet confirmed in the game
These were built and tested only by scripts or on a stand-in copy. They may work, or may not:
- 3D replays showing the custom map's own victory points.
- The new woods rule (planted woods slow and tire troops).
- CleanAI starting on by default for the enemy side.
- The key-repair safeguard for blank game key bindings.
- The Newspaper after a battle (it needs llama.cpp and a model; it works on the author's own install).
- Uninstall on a real Steam install, and the balance numbers on a real Steam install.
- The **Map Editor button** in the main-menu side bar. All side-bar buttons (Custom Battles, Map Editor, 3D Replays, Flag Maker)
  appear as tinted copies of the game's own Battle button, because the mod ships no pictures of its own. The Map Editor one is light blue.
  It opened in script tests; it has not been clicked by hand on the shipped build. Please tell us if it does nothing when you click it.

## Open problems (cause not found)
- **Campaign map:** parts of the mod are also active in the normal campaign. The top-row **8** key can open a small
  map-editing panel there, the battle AI runs there too, and one player reported the frame rate fading after about
  10 minutes. The cause of the slowdown is not confirmed.
- **Naval battles:** a navy headquarters can appear as a rider on the water, the Open Sea map choice shows a land map
  picture, and flags have been seen floating in the sky.
- **Cavalry** brigades seem always to fight in a single line, and loose-order orders given to a division are ignored by cavalry.
- **Army size:** an army bought with 100,000 points can come out around 80,000 men. The prices are the intended ones; why it comes out this way is not explained.
- **3D replay** of a new battle once opened a second copy of the game with a crash screen. Not explained.
- An army once **turned round** after an attack order given under bombardment.
- AI **artillery headquarters** may stand far forward.
- **Land infantry may not see or shoot ships**, while ships do see each other. This may be range and fog working as designed. Not proven.
- **WASD and Esc dead:** during testing the game's key file was rewritten with every key blank. What wrote it is unknown.
  The safeguard above should repair it; if it happens to you, tell us what you did just before.

## Limits you should know about
- **Balance numbers change the whole game.** The optional step changes `Config\weapons.txt`, `Config\battleprefs.txt`
  and `Config\unitprefs.txt`, campaigns included. Your originals are saved as `<name>.original-before-GTmod`, and the uninstaller restores them.
- **Whiskey and Lemons:** without that add-on, the Customize button (officer items) is hidden. This is intended.
- **Uniform pictures** appear only after you have opened any campaign once.
- **Flags and portraits:** Spain has only four flags. Officers without a shipped portrait show a grey silhouette.
- **Swamps** are painted patchily (45 to 80 percent coverage). Not yet tried in a battle.
- **Roads** are about twice as fast as grass on the game's numbers. Whether custom-map roads get the "Roads" ground type is not confirmed.
- The first start takes longer, because the mod builds its weapon, commander and colour tables from your game files.
- Saved Custom Battles and replays are not touched by the uninstaller.

## Balance feedback wanted
The prices and the strength of weapons, commanders, perks and flags are still being tuned. If you notice something
clearly over- or underpriced, please open a "Balance or price suggestion" issue and describe the battle.
