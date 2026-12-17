# NovaHQ Heartbeat DLL & Game Fixes for DF1 and DF2

## Supported games

- **Delta Force 1** (V1.00.03.03P, Retail CD-ROM, NovaLogic Digital, GOG, Steam)
- **Delta Force 2** (V1.06.15, Retail CD-ROM, NovaLogic Digital, GOG, Steam)

> **For best results:** Use the stock unmodified game executable. Remove any existing graphics wrappers such as `dgVoodoo`, `DxWrapper`, `DDraw.dll`, `D3D8.dll`, `dinput8.dll`, `D3DImm.dll`, `dsound.dll`, and any other similar modifications. 

> **Mod compatibility:** This was tested with the popular `DF2 Evolution` mod. Individual mod compatibility may vary.

## Game Downloads

- DF1: http://ftp.novalogic.com/C3/7ghury8/DF1_Install.exe
- DF2: http://ftp.novalogic.com/C3/grft665/DF2_Install.exe

## Mod Downloads

- NovaHQ Mod Downloads: https://novahq.net/files.php?Type=Mod
- DF2 Evolution: https://novahq.net/files.php?ID=581

## Game Fixes / Improvements

 - Main menu screen no longer appears gray from incorrect color depth
 - Intro video no longer forces game to use 8-bit color depth
 - Borderless Fullscreen now fills the screen with no title bar
 - Windowed mode with /w opens centered on the primary screen
 - Windowed mode now activates mouse look
 - Main screen update button checks for latest NovaHQ Heartbeat version
 - FPS counter can now be enabled with `ShowFps = 1` in the `NHQHeartbeat.ini` file (~60fps cap)
 - VON is now disabled in the menu and off by default
 - DF1 satchels and claymores now work in single player and hosting
 - Various keyboard keys now properly register on every key press

### Widescreen
 - Native in-game resolution options for widescreen
 - Night vision, scopes and binoculars scale properly with widescreen
 - HUD and menu interface maintain correct aspect ratios in widescreen
 - Font scaling and rendering improvements
 - Commander screen text no longer overlaps at any resolution

### Terrain / Rendering Engine
 - Terrain ray-march rendering engine rewritten in C++
 - Single-core performance stays within +/-1% of the original MMX assembly
 - Multi-core performance improves significantly with multiple threads:
   - DF2@2560x1440 from 13.1 to 4.0ms per frame w/ 4 threads
   - DF1@2560x1440 from 10.6 to 2.9ms per frame w/ 4 threads
   - Scoped views (m4, m40, etc.) march 5x faster than the original game
 - The terrain rendering improvements apply to both near and far levels
 - Native hardware (`Hw_d3d.dll`) mode supported in DF2 using the C++ engine
 - Terrain no longer jumps, tears or shimmers when looking up and down
 - Ridge and dune crests no longer show cut-out notches up close (Credit: DUZ/Hunterz)
 - Distant objects no longer lift off the terrain when viewed from the edge of the screen
 - Distant objects no longer vanish behind far terrain in zoomed scopes
 - Increased the number of polygons allowed for rendering for denser maps
 - Fixes polygon rendering overflows that dropped visible polygons
 - Fixes a long-standing freezing issue in software rendering mode

### Mouse (Credit to DUZ/Hunterz)
 - Mouse options are changeable from the in-game Settings menu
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
 - DF1 uses DF2's latest `Netsock.dll` for improved multiplayer connectivity
   - Natively supports dynamic port assignment, allowing multiple copies of the game to run on one PC without port conflicts
   - Natively replies to clients at the port their packets come from, so players behind the same router can join the same game
 - DF1 is backwards compatible with DF1's original `Netsock.dll` as a client only
 - Removed delay when hosting on NovaWorld when it cannot be reached
 - Removed `NWUSAGE` telemetry from `Netsock.dll` and `Netcomm.dll`
 - Supports a required lobby login method for multiplayer sessions (NOT required)
 - Up to 3x faster mission load times for clients joining a host
 - Configurable mission cycle delay in the Host Options menu

### Missions / Hosting
 - DF1: Supports loading custom missions from the games folder
 - DF1: Adjusted mission menu to allow hosting COOP campaigns or custom missions
 - DF1: Removed `BAT TT NAME` from custom missions displayed on the mission menu
 - Shoutout to phpfivesix for his DF1 Mission Editor: https://github.com/phpfivesix/dfmed

### IBrowse
 - DF1 now includes the integrated IBrowse.dll web browser (optional)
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

### Send Rate / Coop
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
 - Enables remote smoothing, which visually improves the movement of other players
 - Resolves a handful of security issues with the multiplayer networking
 - Caps 64-Player EXE variants to 32 players, there are too many issues past 32 players

## Known Issues
 - Clients using the 32Hz or 64Hz Df2.exe builds may experience issues in multiplayer as a client if not running the DLL. Instead, use the stock unmodified exe. With the DLL, all known EXEs work correctly in multiplayer.
 - Mods that adjust the game's menu files may prevent the DLL from displaying the DLL's in-game settings and options correctly.

## Videos

### Delta Force 1
[![Watch the Delta Force 1 video](images/DF1.png)](https://streamable.com/bt6dc4)

### Delta Force 2
[![Watch the Delta Force 2 video](images/DF2.png)](https://streamable.com/kqk0ts)

## Configuring (NHQHeartbeat.ini)

### `ServerStats` *(default: 1)*
When enabled and hosting, one extra heartbeat is sent at the end of each round with per-player stats: kills, deaths, weapons, vehicles and various other in-game actions that occurred during the round. The lobby matches the stats to your server by `ServerKey`. Set this to 0 if you do not want stats from your server recorded. Your server stays listed either way. You can view server stats at [https://novastats.net](https://novastats.net).

### `ServerKey` *(default: randomly generated)*
A unique key sent with every heartbeat to identify your server to the lobby. It is generated on first launch and saved to the ini. You may replace it with a server key of your own. Unless it is already 40 hex characters, it is hashed before it is sent, so the text you type never leaves the ini.

### `SaveStats` *(default: 0)*
When enabled with ServerStats, the final stats of each round are also saved as a JSON file in the `NHQStats` folder inside the game folder. Each file is named by the date, the time and the round id, such as `2026-12-01-215700-5e1b1a7e5b20d4c8.json`. 

### `NovaWorld` *(default: nw2.novaworld.net)*
Specifies the hostname the game uses to send updates to the official NovaWorld. Leave blank to prevent your server from sending updates (this will prevent your server from being listed on NovaWorld). 

### `AltLobbyUrl` *(default: Empty)*
Specifies an alternative lobby URL where the DLL will send a server heartbeat. Must start with http:// or https:// and be a valid URL. Capture the POST request at this URL to see the data being sent.

### `AltLobbyKey` *(default: Empty)*
A secret key used to authenticate with the alternative lobby URL. Sent as SKey in the POST request to the AltLobbyUrl.

### `ShowFps` *(default: 0)*
When enabled, the game displays the current frames per second (FPS) on the screen. Limited to ~60 FPS.
