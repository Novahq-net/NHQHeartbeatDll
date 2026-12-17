# NovaHQ Heartbeat DLL & Game Fixes for DFLW and DFTFD

## Supported games

- **Delta Force: Land Warrior** (V1.00.42, Retail CD-ROM, NovaLogic Digital, GOG, Steam)
- **Delta Force: Task Force Dagger** (V1.00.09, Retail CD-ROM, NovaLogic Digital, GOG, Steam)

> **For best results:** Use the stock unmodified game executable. Remove any existing graphics wrappers such as `dgVoodoo`, `DxWrapper`, `DDraw.dll`, `D3D8.dll`, `dinput8.dll`, `D3DImm.dll`, `dsound.dll`, and any other similar modifications. 

> **Mod compatibility:** This was tested with the popular `All Mods` collection. Individual mod compatibility may vary.

## Game Downloads

- DFLW: http://ftp.novalogic.com/C3/vbn98m/DFLW_Install.exe
- DFTFD: http://ftp.novalogic.com/C3/234g56/DFTFD_Install.exe

## Mod Downloads

- NovaHQ Mod Downloads: https://novahq.net/files.php?Type=Mod
- All Mods Pack LW: https://novahq.net/files.php?ID=413
- All Mods Pack TFD: https://novahq.net/files.php?ID=715

## Game Fixes / Improvements

 - Main menu screen no longer appears gray from incorrect color depth
 - Intro video no longer forces game to use 8-bit color depth
 - Borderless Fullscreen now fills the screen with no title bar
 - Borderless Windowed is the last choice of the in-game Resolution setting
 - Windowed mode with /w opens centered on the primary screen
 - Windowed mode keeps the cursor in the window only while the game is active
 - Main screen update button checks for latest NovaHQ Heartbeat version
 - Swap file warning message box disabled
 - Video test no longer runs at startup
 - FPS counter can now be enabled with `ShowFps = 1` in the `NHQHeartbeat.ini` file (~60fps cap)
 - VON is now disabled in the menu and off by default
 - Crash when closing the window mid-menu is fixed
 - Fullscreen "freeze" fix after alt-tabbing lets the game resume correctly
 - LW: Mouse scroll with the `Medic` class now bypasses medkit and binoculars (optional in-game setting)

### Widescreen
 - Native in-game resolution options for widescreen
 - Night vision, scopes and binoculars work properly with widescreen
 - HUD and menu interface maintain correct aspect ratios in widescreen
 - Font scaling and rendering improvements
 - Commander screen text no longer overlaps at any resolution
 - Weapon images redrawn close to stock to fill in the right side cut off by the 4:3 frame
 - Wide models are only active when the `NHQWide` folder is inside the game's main directory

### Terrain / Rendering Engine
 - New `Ultra x1` to `Ultra x4` Terrain Geometry options available in the in-game Settings menu
 - Ultra x1 is the fastest, Ultra x4 is the most detailed
 - Some PCs will experience low performance on Ultra terrain settings
 - Ultra mode draws the terrain as a new mesh fixed to the ground, in place of the stock screen grid
 - Terrain Threads option sets the number of threads used to build the terrain mesh
 - Ultra mode terrains no longer shake, crawl or change shape when in motion
 - Ultra mode terrains smooth hill and ridge edges against the sky and the terrain behind them
 - Clouds and water now reach the bottom of the screen at resolutions taller than 900px
 - Land Warrior clouds are shaded and drift in two layers like they do in TFD
 - Increased the number of polygons allowed for rendering for denser maps

### Mouse (Credit to DUZ/Hunterz)
 - Mouse options are changeable from the in-game Player Settings > Mouse menu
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
 - Removed NWUSAGE telemetry from `Netsock.dll` and `Netcomm.dll`
 - Up to 3x faster mission load times for clients joining a host
 - Configurable mission cycle delay in the Host Options menu

### IBrowse
 - Font and other visual improvements
 - Fixed several layout and parsing issues
 - Fixed several security and stability issues
 - Added HTTPS support when using non-NovaWorld lobbies

### LAN
 - LAN mode now uses TCP/IP instead of IPX and works with the in-game menu
 - Multiple copies of the game on one PC can join each other via LAN

### Heartbeat
 - Now uses HTTPS for secure communication
 - Sends advanced stats at the end of each round when enabled. See stats at <https://novastats.net>
 - Stat files are also saved locally when SaveStats = 1 in the NHQHeartbeat.ini file
 - The stats file includes the exact same stats sent to <https://novastats.net>

### Send Rate
 - Hosts can now enable 32, 64, 125 Hz packet send rates in the Host Options menu
 - Clients with the updated NHQ Heartbeat now respect the host's send rate settings automatically
 - Stock clients can still join and play at the stock send rate

### Cooperative Mode
 - Clients can now automatically cycle with hosts in cooperative mode
 - COOP now allows up to 8 players on the stock executable
 - COOP mode now supports up to 256 AI enemies
 - COOP mode no longer crashes when AI players surpass the player cap
 - AI and vehicle movement now appears smooth for connected clients
 - Train caboose and boxcar now move properly for connected clients
 - Helis no longer move up and down sporadically for connected clients
 - Fixed occasional desynchronization of AI and vehicle positions for connected clients

### Other
 - Projectile multi-kills are credited correctly
 - Clients and hosts now have consistent fall physics and damage calculations
 - Players no longer die after spawning quickly from a fall death
 - Parachute death mid-air after fall death is now correctly handled
 - Fixes player leave host crash on 64-player EXEs when > 32 players are present
 - Resolves a handful of security issues with the multiplayer networking

## Known Issues
 - Mods that adjust the game's menu files may prevent the DLL from displaying the DLL's in-game settings and options correctly.

 ## Videos

### Delta Force: Land Warrior
[![Watch the Delta Force: Land Warrior video](images/LW.png)](https://streamable.com/og48ig)

### Delta Force: Land Warrior Terrain Ultra Mode
[![Watch the Delta Force: Land Warrior Terrain Ultra Mode video](images/LW.terrain.gif)](https://streamable.com/9ifwjf)

### Delta Force: Task Force Dagger
[![Watch the Delta Force: Task Force Dagger video](images/TFD.png)](https://streamable.com/29nthl)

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

### `ShowFps` *(default: 0)*
When enabled, the game displays the current frames per second (FPS) on the screen. Limited to ~60 FPS.

### `VideoTest` *(default: 0)*
When enabled, the game runs its video card test after a card or driver change. When disabled, the DLL skips the test and saves the current card, so the game keeps its saved video settings.