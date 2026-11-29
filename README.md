[README.md](https://github.com/user-attachments/files/35585043/README.md)
# Playable OpenMoHAA

Play Medal of Honor: Allied Assault – Breakthrough from powered desktop computers in Project Zomboid Build 42. OpenMoHAA runs locally and displays in a resizable Zomboid window. The current build targets Windows x64 and was developed against Zomboid 42.22.2.

## Install and play

1. Subscribe to Playable OpenMoHAA on the Steam Workshop and complete the [ZombieBuddy client setup](https://github.com/zed-0xff/ZombieBuddy/blob/master/doc/Installation.md). Approve the Playable OpenMoHAA Java mod when ZombieBuddy prompts you.
2. Install [OpenMoHAA v0.82.1 for Windows x64](https://github.com/openmoh/openmohaa/releases/tag/v0.82.1) in your Allied Assault and Breakthrough game folder. Your game archives should be in the `main` and `maintt` subfolders.
3. Open **Releases** in this repository and download `openmohaa-knox.exe` from the release assets. Put it beside `openmohaa.exe` and `SDL2.dll` in that folder. Keep both executables.
4. If you use an install folder outside the default EA War Chest location, right-click a desktop computer in Zomboid and select **Open Computer → Set OpenMoHAA folder**. Paste the full folder path.
5. Stand beside a powered desktop computer, select **Open Computer → Play MOHAA**, then click the video to take control. Press **F10** to return control to Zomboid. Drag the bottom-right corner to resize the panel.

If a separate OpenMoHAA window comes forward, switch back to Zomboid before clicking the picture. Startup logs are saved to `%APPDATA%\KnoxComputer\OpenMoHAA\preview.log`.

## Multiplayer

The Zomboid host enables **ZombieBuddy** and **Playable OpenMoHAA**. The internal mod ID is `KnoxComputer`, and ZombieBuddy’s Workshop ID is `3619862853`.

Each player installs the Windows client locally and joins the same **Breakthrough server** using the OpenMoHAA multiplayer menu. The Breakthrough server is separate from the Zomboid server.

## Engine source

The executable is based on OpenMoHAA. Its matching patched engine source is available alongside the executable in the release assets under the GNU GPL. If the source is listed in two ZIP parts, extract both into the same folder. Original Medal of Honor game assets are required separately.
