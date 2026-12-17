# NovaHQ Heartbeat DLL & Game Fixes for DFBHD and DFBHDTS

## Supported games

- **Delta Force: Black Hawk Down** (V1.5.0.5, Retail CD-ROM, NovaLogic Digital, GOG, Steam)
- **Delta Force: Black Hawk Down Team Sabre** (V1.5.0.5, Retail CD-ROM, NovaLogic Digital, GOG, Steam)

> **For best results:** Use the stock unmodified game executable. Remove any existing graphics wrappers such as `DFBHD-Wrapper`, `dgVoodoo`, `DxWrapper`, `DDraw.dll`, `D3D8.dll`, `dinput8.dll`, `D3DImm.dll`, `dsound.dll`, and any other similar modifications. 

> **Mod compatibility:** This was tested with several popular mods including `TIOcoop92`, `TSO Team Sabre Operations`, `NSO Deadline Zombie Mod`, `ShocknAwe`, `Drivable Vehicles Mod` aka `BHDDLLc.dll` (Incl. Extazy54's fixed version) and a few others. Individual mod compatibility may vary.

## Game Downloads

- BHD: http://ftp.novalogic.com/C3/jfq7rcp/BHD_Install.exe
- BHDTS: http://ftp.novalogic.com/C3/shythgf/BHDTS_Install.exe

## Mod Downloads

- NovaHQ Mod Downloads: https://novahq.net/files.php?Type=Mod
- TIOcoop92 (TIO Mod): https://novahq.net/files.php?CategoryID=DFBHD&Type=Mod&SearchQuery=tiocoop
- TSO Team Sabre Operations (TSO Mod): https://novahq.net/files.php?CategoryID=DFBHD&Type=Mod&SearchQuery=tso
- NSO Deadline Zombie Mod (NSO Mod): https://novahq.net/files.php?CategoryID=DFBHD&Type=Mod&SearchQuery=nso
- ShocknAwe (SnA Mod): https://novahq.net/files.php?CategoryID=DFBHD&Type=Mod&SearchQuery=shocknawe
- Drivable Vehicles Mod (BHDDLLc.dll): https://novahq.net/files.php?Type=Mod&OrderBy=Newest&SearchQuery=BHDDLLc

## Game Fixes / Improvements

 - Borderless Fullscreen now fills the screen with no title bar
 - Borderless Windowed is selectable in the in-game display settings
 - Windowed mode with /w opens centered on the primary screen
 - Windowed mode keeps the cursor in the window only while the game is active
 - Main screen update button checks for latest NovaHQ Heartbeat version
 - Video test no longer runs at startup
 - FPS counter can now be enabled in Options > General (62 fps limit on host)
 - Anti-aliasing support for non-NVIDIA cards (up to x16, GPU dependent)
 - Main memory heap (Fastmem) is now 256 MB
 - Fixes for several options in the `dfv.cfg` file: options are now read and saved properly
 - Fast Particles reduces FPS loss caused by particle effects like smoke, explosions, muzzle flashes and other visual effects (Credit: DUZ/Hunterz)
 - Increased items.def limit from 2,000 to 3,000

### Widescreen
 - Native in-game resolution options for widescreen
 - Night vision, scopes and binoculars work properly with widescreen
 - HUD and menu interface maintain correct aspect ratios in widescreen
 - Font scaling and rendering improvements

### Mouse (Credit to DUZ/Hunterz)
 - Mouse options are changeable from the in-game Remap settings menu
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
 - Removed long delay when hosting on NovaWorld when it cannot be reached
 - Supports a required lobby login method for multiplayer sessions (NOT required)
 - Up to 3x faster mission load times for clients joining a host
 - Clients and hosts now have consistent fall damage calculations at any Send Rate
 - COOP and KOTH game types are now in the multiplayer menu
 - COOP mode no longer crashes when AI players surpass the player cap
 - AI and vehicle movement now appears smooth for connected clients
 - Clients that join a host running the DLL see reduced AI twitching
 - Configurable mission cycle delay in the in-game Host Options menu
 - `ServeOnly = 1` in `NHQHeartbeat.ini` starts the game in serve-only mode w/ menus (No GPU required)
 - `ServeOnly = 2` in `NHQHeartbeat.ini` starts the game in auto-host mode (Requires `dfv.cfg` setup)
 - Resolves a handful of security issues with the multiplayer networking

### IBrowse
 - Font and other visual improvements
 - Fixed several layout and parsing issues
 - Fixed several security and stability issues
 - Added HTTPS support when using non-NovaWorld lobbies

### LAN
 - LAN mode now properly handles local network discovery
 - Multiple copies of the game on one PC can join each other

### Heartbeat
 - Now uses HTTPS for secure communication
 - Sends advanced stats at the end of each round when enabled. See stats at <https://novastats.net>
 - Stat files are also saved locally when `SaveStats = 1` in the `NHQHeartbeat.ini` file
 - The stats file includes the exact same stats sent to <https://novastats.net>

### Send Rate
 - Hosts can now enable 32, 64, 125 Hz packet send rates
 - Settings can be set from the in-game Host Options menu
 - Clients now respect the host's send rate settings automatically, stock clients included
 - Efficient packet recovery for clients that fall behind or experience network issues

### Vehicle Hitbox Fix (Rewind)
 - Shots at moving vehicles land where they appear on screen
 - Shots fired from a moving helicopter no longer hit the inside panel
 - Works at the 64 and 125 Hz send rates and is on by default
 - Can be turned off in the in-game Host Options menu

## Known Issues
 - Players using the 64Hz dfbhd.exe (Green w/ 64Hz in the icon) while not running the DLL may experience issues in multiplayer as a client. Instead, use the stock unmodified exe. With the DLL, all known EXEs work correctly in multiplayer.
 - Mods that adjust the game's menu files may prevent the DLL from displaying the DLL's in-game settings and options correctly.

### Delta Force: Black Hawk Down
[![Watch the Delta Force: Black Hawk Down video](images/BHD.png)](https://streamable.com/qw1bya)

## Configuring (NHQHeartbeat.ini)

### `ServerStats` *(default: 1)*
When enabled and hosting, one extra heartbeat is sent at the end of each round with per-player stats: kills, deaths, weapons, vehicles and various other in-game actions that occurred during the round. The lobby matches the stats to your server by `ServerKey`. Set this to 0 if you do not want stats from your server recorded. Your server stays listed either way. You can view server stats at [https://novastats.net](https://novastats.net).

### `ServerKey` *(default: randomly generated)*
A unique key sent with every heartbeat to identify your server to the lobby. It is generated on first launch and saved to the ini. You may replace it with a server key of your own. Unless it is already 40 hex characters, it is hashed before it is sent, so the text you type never leaves the ini.

### `SaveStats` *(default: 0)*
When enabled with ServerStats, the final stats of each round are also saved as a JSON file in the `NHQStats` folder inside the game folder. Each file is named by the date, the time and the round id, such as `2026-12-01-215700-5e1b1a7e5b20d4c8.json`. 

### `GateServer` *(default: novaworld.net:7597)*
Specifies the gate server used to connect to NovaWorld. Leave blank to prevent your server from connecting to the gate server (this will prevent your server from being listed on NovaWorld). 

### `AltLobbyUrl` *(default: Empty)*
Specifies an alternative lobby URL where the DLL will send a server heartbeat. Must start with http:// or https:// and be a valid URL. Capture the POST request at this URL to see the data being sent.

### `AltLobbyKey` *(default: Empty)*
A secret key used to authenticate with the alternative lobby URL. Sent as SKey in the POST request to the AltLobbyUrl.

### `ServeOnly` *(default: 0)*
 - `0` - Normal / Player mode
 - `1` - Displays the host menus for configuring the server
 - `2` - Starts hosting automatically using dfv.cfg

### `VideoTest` *(default: 0)*
When enabled, the game runs its video card test after a card or driver change. When disabled, the DLL skips the test and saves the current card, so the game keeps its saved video settings.