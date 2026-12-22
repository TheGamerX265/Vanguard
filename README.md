[README.md](https://github.com/user-attachments/files/36723126/README.1.md)
# Vanguard FPS

Survive a campaign, see how long you can hold out in Endless, or host a match with friends on your Wi-Fi. Vanguard is a 3D shooter with ten maps, solo play, offline bots and local multiplayer.

NOTE: You can get the .deb versionn of the game in releases alongside older versions


**[View the multiplayer release](https://github.com/TheGamerX265/Vanguard/releases/tag/indie-game)** · [All releases](https://github.com/TheGamerX265/Vanguard/releases) · [Report a bug](https://github.com/TheGamerX265/Vanguard/issues)

## Download the game

Start with **Standard** on older laptops and phones. Choose **Enhanced** for more detailed graphics. The links below point to the game files in GitHub Releases. GitHub’s automatic source archives only contain the repository snapshot.

| Platform | Standard 10.5 | Enhanced 11.1 |
| --- | --- | --- |
| Windows x64 | [Download EXE](https://github.com/TheGamerX265/Vanguard/releases/download/indie-game/Vanguard-Standard-10.5-Windows.exe) | [Download EXE](https://github.com/TheGamerX265/Vanguard/releases/download/indie-game/Vanguard-Enhanced-11.1-Windows.exe) |
| Android | [Download APK](https://github.com/TheGamerX265/Vanguard/releases/download/indie-game/VanguardFPS-Standard-10.5-Android.apk) | [Download APK](https://github.com/TheGamerX265/Vanguard/releases/download/indie-game/VanguardFPS-Enhanced-11.1-Android.apk) |
| Linux | [Download PYZ](https://github.com/TheGamerX265/Vanguard/releases/download/indie-game/Vanguard-Standard-10.5-Linux.pyz) | [Download PYZ](https://github.com/TheGamerX265/Vanguard/releases/download/indie-game/Vanguard-Enhanced-11.1-Linux.pyz) |

**iPhone and iPad** · [Enhanced 11 Xcode project (ZIP)](https://github.com/TheGamerX265/Vanguard/releases/download/indie-game/VanguardFPS-Enhanced-11-iOS-Xcode.zip) — offline build for developers. Requires a Mac with Xcode. No signed IPA or standalone macOS app is included.

## Install and launch

### Windows

Open the downloaded EXE. The game uses Microsoft Edge WebView2 and .NET Framework 4.7.2 or newer. If the window fails to open, check that the WebView2 Runtime is installed.

### Android

On an Android 7 or newer device with WebGL 2 support, open the APK from Downloads and follow the installer prompts. Keep Android System WebView updated. Play in landscape. Progress stays on the device, so keep your existing installation if you want to keep its saves.

### Linux

Install Python 3.9 or newer and a WebGL 2 browser such as Chromium. Open a terminal in the download folder and run the command for your edition.

```sh
# Standard
python3 Vanguard-Standard-10.5-Linux.pyz

# Enhanced
python3 Vanguard-Enhanced-11.1-Linux.pyz
```

Keep the terminal open while playing. If the game window doesn't appear, open the local URL printed in the terminal.

### iOS and iPadOS

Extract the ZIP and open `Vanguard.xcodeproj` in Xcode. Choose the Vanguard scheme and an iOS 17 or newer simulator, then press **Command-R**. For a device build, choose your signing team and a unique bundle ID under **Signing & Capabilities**. The iOS project supports offline play only. Apple hardware testing is pending.

## Pick a mode

- **Tutorial and Campaign** — learn the controls, then fight through waves of enemies.
- **Endless** — build defenses and save a run through **Pause → Save Endless Run**. Resume from one of three local save slots.
- **Boss Rush** — face a sequence of bosses and spend credits between encounters.
- **Multiplayer → Offline Bots** — practice without setting up a room.

## Play with friends

1. Connect up to four devices to the same trusted private Wi-Fi network. Use matching versions and editions.
2. The host opens **Multiplayer**, selects **PvP Deathmatch** or **Co-op** and generates a room code.
3. Friends select **Join Code**, enter all ten characters and mark themselves ready.
4. The host deploys and stays in the game. Leaving closes the room.

If joining fails, check for guest Wi-Fi isolation and confirm the host is still in the lobby. Cross-platform play is unverified.

## Report a problem

Include your platform, edition, version, map, mode and steps to reproduce the issue. Hide passwords and room codes in screenshots.

<!-- Suggested GitHub topics for the About panel
fps first-person-shooter indie-game 3d-game survival-game wave-survival co-op pvp lan-multiplayer webgl threejs windows android linux ios
-->
