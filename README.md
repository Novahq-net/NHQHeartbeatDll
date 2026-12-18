# NovaHQ Heartbeat DLL and Game Fixes

The NovaHQ Heartbeat DLL is a proxy DLL that provides alternate lobby functionality for NovaLogic games, along with various networking improvements, widescreen support, and gameplay fixes. 

 - [NovaHQ Discord](https://novahq.net/discord) for community discussions, support, and updates.
 - [novahq.net](https://novahq.net) for downloads and community support. 
 - [novastats.net](https://novastats.net) for global statistics and leaderboards.
 - [novalobby.net](https://novalobby.net) for a current list of active servers.

> This project is not affiliated with or endorsed by THQ Nordic, Tencent or any other related entities. It is an independent community project created and maintained by fans of NovaLogic games. NovaHQ cannot help with issues related to the official NovaWorld service.

## Primary goals
 - Provide an alternate lobby for NovaLogic games, ensuring continued online play even if the official NovaWorld service is unavailable.
 - Improve the games' compatibility and playability on modern systems, while maintaining the original look and feel of the games.

## Supported games

> It is **highly recommended** to use these DLLs with the **stock, unmodified exe** distributed with the game. **Before installing, remove any existing graphics wrappers** such as `dgVoodoo`, `DxWrapper`, `DDraw.dll`, `D3D8.dll`, `dinput8.dll`, `D3DImm.dll`, `dsound.dll`, and any other similar modifications. 

- **Delta Force 1** (V1.00.03.03P, Retail CD-ROM, NovaLogic Digital, GOG, Steam)
- **Delta Force 2** (V1.06.15, Retail CD-ROM, NovaLogic Digital, GOG, Steam)
- **Delta Force: Land Warrior** (V1.00.42, Retail CD-ROM, NovaLogic Digital, GOG, Steam)
- **Delta Force: Task Force Dagger** (V1.00.09, Retail CD-ROM, NovaLogic Digital, GOG, Steam)
- **Delta Force: Black Hawk Down** (V1.5.0.5, Retail CD-ROM, NovaLogic Digital, GOG, Steam)
- **Delta Force: Black Hawk Down Team Sabre** (V1.5.0.5, Retail CD-ROM, NovaLogic Digital, GOG, Steam)
- **Joint Operations: Typhoon Rising** (V1.6.9.2, Retail CD-ROM, Compatible with Advanced Warfare 2)
- **Joint Operations: Typhoon Rising** (V1.7.1.9, Retail CD-ROM, Compatible with Advanced Warfare 2)
- **Joint Operations: Typhoon Rising** (V1.7.5.7, Retail CD-ROM)
- **Joint Operations: Escalation** (V1.7.5.7, Retail CD-ROM)
- **Joint Operations: Combined Arms Gold** (V1.7.5.7, Retail CD-ROM, NovaLogic Digital and Steam)
- **Delta Force: Xtreme** (V1.6.9.3, Retail CD-ROM, NovaLogic Digital, GOG and Steam)
- **Delta Force: Xtreme** (V1.7.1.9, NovaLogic Digital Patch)
- **Delta Force: Xtreme 2** (V1.7.5.7, Retail CD-ROM, NovaLogic Digital and Steam)

# Latest Releases

DF1, DF2, LW, TFD, BHD: [v1.1.0](https://github.com/Novahq-net/NHQHeartbeatDll/releases/tag/1.1.0)

JOP, DFX, DFX2: [v2.2.1](https://github.com/Novahq-net/NHQHeartbeatDll/releases/tag/2.2.1)

## Game-specific readmes

- [Delta Force 1](./V2/README.md) & [Delta Force 2](./V2/README.md)
- [Delta Force Land Warrior](./V3/README.md) & [Delta Force Task Force Dagger](./V3/README.md)
- [Delta Force Black Hawk Down](./V4/README.md)
- [Joint Operations](./V5/README.md), [Delta Force Xtreme](./V5/README.md) & [Delta Force Xtreme 2](./V5/README.md)

## Highlights

Aside from JOP, DFX and DFX2, most options are configurable through the in-game menu system. An `NHQHeartbeat.ini` file is also created on first launch if it does not exist, allowing configuration of less common settings. The ini file can be edited with any text editor. For most players, the default `NHQHeartbeat.ini` settings will be sufficient.

### 1. Widescreen support
 - Native in-game resolution options for widescreen
 - Borderless windowed mode support (LW, TFD, BHD, JOP, DFX, DFX2)

### 2. Networking improvements
 - Support for 32, 64, and 125 Hz server send rates with stock game client compatibility
 - Up to 3.5x faster mission loading times for all supported games
 - Smooth AI and vehicle movement in Cooperative (COOP) game modes for all players
 - In-game LAN mode now works without requiring the lobby in all supported games

### 3. Server heartbeat and server stats
 - Sends server heartbeats to the NovaHQ lobby [https://novalobby.net](https://novalobby.net), enabling online play without a NovaWorld account
 - Enables NovaWorld hosts to be visible and joinable through the NovaHQ lobby (Joint Operations)
 - Sends server stats after each round to the global stats database at [https://novastats.net](https://novastats.net) when enabled
 - Detailed server stats are saved to your local machine for your own use

### 4. Mouse improvements
 - Raw input support for more accurate mouse movement
 - Mouse look no longer spins on its own at high resolutions
 - Various ClipCursor fixes for better mouse behavior in fullscreen and borderless modes

### 5. Notable improvements and fixes
 - **DF1 / DF2**
   - Ray-march rendering engine rewritten for improved performance
   - Fixes crest knockout, floating objects, and FPS drops in scoped views
   - Terrain multi-threading implemented for improved performance on modern CPUs
   - Maintains the original look and feel of the terrain
 - **LW / TFD**
   - Terrain "wobble / shake" no longer occurs, and LW clouds now move
   - Terrain is now drawn from the ground instead of the camera's perspective
   - Objects no longer appear to float above the terrain or wobble at a distance
   - Terrain multi-threading implemented for improved performance on modern CPUs
   - Maintains the original look and feel of the terrain
 - **BHD / BHDTS**
   - Fixes major FPS drops in particle-heavy scenes
   - Improved networking performance and packet recovery
   - Fixes night vision FOV issues in widescreen modes
   - Anti-aliasing support for non-NVIDIA cards (up to x16, GPU dependent)
   - Increased items.def limit from 2,000 to 3,000
   - Fixes various issues with the Drivable Vehicles mod (BHDDLLc.dll)
   - Supports various mods such as `TIOcoop92`, `TSO`, `NSODL`, `ShocknAwe`, and more
 - **JOP / DFX / DFX2**
   - Play or host online without a NovaWorld account (select `NOVAHQ` in the main menu)
   - Enables LAN mode for DFX / DFX2 without requiring a lobby
   - Fixes major FPS drops in particle-heavy scenes
   - Improved networking performance and packet recovery
   - Large PFF (4GB max) support for handling bigger game assets and mods
   - Increases item and AI caps: 2,048 AI, 2,400 items, 2,400 decorations, 2,048 markers
   - Increases WAC script parsing size limit for larger and more complex scripts
   - Several common sysdump crashes and errors have been addressed for improved stability
   - Supports various mods such as `AW2`, `IC4`, `BlackOps`, `Special Ops`, and more

## Installation

> **Note:** If your game is installed in `Program Files (x86)`, consider reinstalling it to your home directory or another drive (e.g. `C:\Users\<YOUR_USERNAME>\Games\<GAME_FOLDER>` or `D:\Games\<GAME_FOLDER>`). There is no need to run these older games with admin privileges when they are installed in a folder where you already have write access. I will not troubleshoot issues caused by a `Program Files` install - it is the root cause of 99% of user issues with these games.
1. Download from the GitHub releases page (to the right) or find it on [NovaHQ](https://novahq.net/heartbeat) in the downloads section.
2. The download contains several folders sorted by game (`DF1`, `DF2`, `LW`, `TFD`, `BHD`, `JOP-DFX-DFX2`).
3. Copy the files inside the `<game folder>` to your installed game folder, overwriting any existing files.

***Optional LW/TFD:*** Copy the `NHQWide` folder to your installed game folder to enable the widescreen weapon models. The `NHQWide` folder should sit alongside the game's executable.

***Optional DFX/DFX2:*** Run `lanmode/MOD_Install.bat` to install the custom `*.mnu` files needed to support LAN mode.

## Updating
To update the DLL, ***click the in-game UPDATE menu item*** to automatically download and apply the latest version. You can also manually download the latest release from the GitHub releases page or [NovaHQ](https://novahq.net/heartbeat) and replace the existing files in your game folder.

## Configuration

All supported games use the same configuration file, `NHQHeartbeat.ini`. Each game may have a different set of options. The ini is created on first launch if it does not exist. You can edit it with any text editor. Find each game's options in that [game's README](#game-specific-readmes).

## Special thanks

I want to give a HUGE shoutout to biggy/taylorfinnell from the [OpenNova](https://github.com/opennova-net) project. Their knowledge of the game is surpassed by no one, and their repo and projects were a huge help in making this possible. I also want to thank [BadgerLove](https://github.com/BadgerLove) for their contributions to the games and community with several patches that improved stability, networking, and the overall gameplay experience. Thanks also to [DUZ](https://github.com/duz1ht) for their valuable input, testing, and commitment to the NovaLogic community.

## Videos (Click to Watch)

### Delta Force 1 Smooth AI

[![Watch the Delta Force 1 Smooth AI video](V2/images/DF1-SmoothAi.gif)](https://streamable.com/9ewgff)

### Delta Force 1 Menu with Gameplay
[![Watch the Delta Force 1 video](V2/images/DF1.png)](https://streamable.com/bt6dc4)

### Delta Force 2 Smooth AI

[![Watch the Delta Force 2 Smooth AI video](V2/images/DF2-SmoothAi.gif)](https://streamable.com/c5tiys)

### Delta Force 2 Menu with Gameplay
[![Watch the Delta Force 2 video](V2/images/DF2.png)](https://streamable.com/kqk0ts)

### Delta Force: Land Warrior / Task Force Dagger Terrain Ultra Mode
[![Watch the Delta Force: Land Warrior Terrain Ultra Mode video](V3/images/LW.terrain.gif)](https://streamable.com/9ifwjf)

### Delta Force: Land Warrior Menu with Gameplay
[![Watch the Delta Force: Land Warrior video](V3/images/LW.png)](https://streamable.com/og48ig)

### Delta Force: Task Force Dagger Menu with Gameplay
[![Watch the Delta Force: Task Force Dagger video](V3/images/TFD.png)](https://streamable.com/29nthl)

### Delta Force: Black Hawk Down Menu with Gameplay
[![Watch the Delta Force: Black Hawk Down video](V4/images/BHD.png)](https://streamable.com/qw1bya)