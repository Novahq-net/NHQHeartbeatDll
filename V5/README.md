# NovaHQ Heartbeat DLL & Game Fixes for JOP, DFX and DFX2

## Supported games

- **Joint Operations: Typhoon Rising** (V1.6.9.2, Retail CD-ROM, Compatible with Advanced Warfare 2)
- **Joint Operations: Typhoon Rising** (V1.7.1.9, Retail CD-ROM, Compatible with Advanced Warfare 2)
- **Joint Operations: Typhoon Rising** (V1.7.5.7, Retail CD-ROM)
- **Joint Operations: Escalation** (V1.7.5.7, Retail CD-ROM)
- **Joint Operations: Combined Arms Gold** (V1.7.5.7, Retail CD-ROM, NovaLogic Digital and Steam)
- **Delta Force: Xtreme** (V1.6.9.3, Retail CD-ROM, NovaLogic Digital, GOG and Steam)
- **Delta Force: Xtreme** (V1.7.1.9, NovaLogic Digital Patch)
- **Delta Force: Xtreme 2** (V1.7.5.7, Retail CD-ROM, NovaLogic Digital and Steam)

> **For best results:** Use the stock unmodified game executable. 

> **Mod compatibility:** This was tested with several popular mods including `Advanced Warfare 2 (AW2)`, `International Conflict (IC)`, `Black Ops (BO)`, `Special Ops (SO)`, `Stargate (SGMod)` and others. Individual mod compatibility may vary.

## Game Downloads

- DFX: http://ftp.novalogic.com/C3/fgccgf/DFX_Install.exe
- DFX2: http://ftp.novalogic.com/C3/trz5gg/DFX2Install.exe
- JOCAG: http://ftp.novalogic.com/C3/kpvsh/JOCAG_Install.exe

## Mod Downloads

- NovaHQ Mod Downloads: https://novahq.net/files.php?Type=Mod
- Advanced Warfare 2 (AW2 Mod): https://awmod.com
- International Conflict (IC Mod): https://novahq.net/files.php?Type=Mod&SearchQuery=ic
- Black Ops (BO Mod): https://novahq.net/files.php?Type=Mod&SearchQuery=bomod
- Special Ops (SO Mod): https://novahq.net/files.php?Type=Mod&SearchQuery=somod
- Stargate (SGMod): https://novahq.net/files.php?Type=Mod&SearchQuery=sgmod

## Game Fixes / Improvements

 - Borderless Windowed is selectable in the in-game display settings
 - Adds additional resolutions to the Options > Video dropdown
 - Windowed mode with /w opens centered on the primary screen
 - Windowed mode keeps the cursor in the window only while the game is active
 - `MultiInstance` support allows running multiple instances of the game simultaneously
 - Video test no longer runs at startup
 - Main memory heap (Fastmem) is now 256 MB
 - Main screen update button checks for latest NovaHQ Heartbeat version
 - Enabled DFX2 Advanced Graphics options in Options > Video
 - Fast Particles reduces FPS loss caused by particle effects like smoke, explosions, muzzle flashes and other visual effects (Credit: DUZ/Hunterz)
- Increased WAC script limit from ~20KB to ~1MB and increased parsing speed by about 10x
 - Increased items.def limit to 4,096 and per-mission limits to:
   - Items: 2,400
   - Decorations: 2,400
   - Markers: 2,048
   - Organics (players and AI): 2,048
 - Large PFF support for handling bigger game assets and resources (max 4GB)

### Mouse (Credit to DUZ/Hunterz)
 - Raw input support for more accurate mouse movement
 - Mouse look no longer spins on its own at high resolutions
 - Mouse clip cursor is now released on Alt+Tab and returns on focus
 - Mouse center is now properly calculated based on screen size
 - Small mouse movements now turn the view evenly in either direction
 - Typing `mousescale` in the `~console` now shows the current value instead of adding 16
 - `mousescale` now persists across game sessions and is saved in player's `.sav` file
 - The map cursor now follows the mouse properly at any resolution

## Multiplayer Fixes / Improvements

### Hosting / Lobby
 - NovaWorld gate server bypass allows hosting without NovaWorld
 - Up to 3.5x faster mission load times for clients joining a host
 - Supports a required lobby login method for multiplayer sessions (NOT required)
 - Switch between NovaHQ or NovaWorld lobbies using the in-game menu
 - Configurable mission cycle delay shortens the wait time between missions in multiplayer

### Heartbeat
 - Now uses HTTPS for secure communication
 - Sends advanced stats at the end of each round when enabled. See stats at <https://novastats.net>
 - Stat files are also saved locally when `SaveStats = 1` in the `NHQHeartbeat.ini` file
 - The stats file includes the exact same stats sent to <https://novastats.net>

### Send Rate
 - Hosts can now enable 32, 64, 125 Hz packet send rates
 - Clients now respect the host's send rate settings automatically, stock clients included
 - Efficient packet recovery for clients that fall behind or experience network issues

### LAN (DFX / DFX2)
 - Adds a LAN mode menu option, see the `lanmode/` folder for `.mnu` files
 - LAN mode now properly handles local network discovery
 - LAN mode does not require NovaWorld for local network play

## Known Issues
 - Mods that adjust the game's menu files may prevent the DLL from displaying the DLL's in-game settings and options correctly.

## Configuring (NHQHeartbeat.ini)

### `ServerStats` *(default: 1)*
When enabled and hosting, one extra heartbeat is sent at the end of each round with per-player stats: kills, deaths, weapons, vehicles and various other in-game actions that occurred during the round. The lobby matches the stats to your server by `ServerKey`. Set this to 0 if you do not want stats from your server recorded. Your server stays listed either way. You can view server stats at [https://novastats.net](https://novastats.net).

### `ServerKey` *(default: randomly generated)*
A unique key sent with every heartbeat to identify your server to the lobby. It is generated on first launch and saved to the ini. You may replace it with a server key of your own. Unless it is already 40 hex characters, it is hashed before it is sent, so the text you type never leaves the ini.

### `SaveStats` *(default: 0)*
When enabled with ServerStats, the final stats of each round are also saved as a JSON file in the `NHQStats` folder inside the game folder. Each file is named by the date, the time and the round id, such as `2026-10-01-215700-5e1b1a7e5b20d4c8.json`. 

### `SendRate` *(default: 64)*
When hosting, raises the network send rate to 32, 64 or 125 Hz. Any other value keeps the game's rate.

### `RequireAuth` *(default: 0)*
When enabled, the lobby requires players to sign in to NovaHQ before they can join your server. Players using the lobby as a guest cannot join. Signed-in players keep the same PCID and character name across sessions, while a guest is identified by IP address, so this makes PCID bans reliable. Not recommended unless you have a player identification problem.

### `Borderless` *(default: 0)*
When enabled, fullscreen runs as a borderless window at your desktop's size instead of taking over the display, so ALT+TAB and other window switching are instantaneous. While it is on, the resolution setting in the game's options shows Borderless, and the widescreen option follows your desktop's resolution.

### `MultiInstance` *(default: 0)*
When enabled, multiple instances of the game can be run simultaneously. Useful for testing or hosting multiple servers on the same machine. ***DOES NOT WORK WITH STEAM***. Steam users should use the `/serveonly` switch instead.

### `AntiSysDump` *(default: 1)*
Enables crash guards that prevent known game engine sysdumps. Protects against crashes caused by corrupt GImage pointers, invalid material pointers during map cycling, and other rendering issues.

### `MouseClipCursor` *(default: 1)*
When enabled, the cursor is confined to the game window while in fullscreen mode, preventing it from accidentally moving to other monitors or applications.

### `MouseClipRestore` *(default: 1)*
When enabled, the mouse clip cursor is restored after ALT+TAB or when the game window regains focus.

### `MouseCenter` *(default: 1)*
When enabled, mouse movement is measured from the center of the game window, improving accuracy for look controls.

### `MousePrecision` *(default: 1)*
When enabled, mouse precision is improved by allowing fractional movement, resulting in smoother and more accurate input.

### `MouseRawInput` *(default: 0)*
When enabled, the game reads mouse look movement directly from the mouse, bypassing any operating system-level acceleration or filtering.

### `VideoTest` *(default: 0)*
When enabled, the game runs its video card test after a card or driver change. When disabled, the DLL skips the test and saves the current card, so the game keeps its saved video settings.