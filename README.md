# Bust'Em HD Remake Windows Mobile native PC-Port by edremix

**Native Windows and Android HD reconstruction · Version 2.1.0**

A modernized reconstruction of the Windows Mobile game Bust'Em, built in Godot 4.5.2. The project combines the original level data and selected original resources with high-resolution materials, refined rendering, longer music arrangements, extensive debris effects, and native desktop/touch controls. It runs directly on Windows and Android without a Windows Mobile emulator.

This repository contains an unofficial archival/development project and is currently publicly visible on GitHub. It is an unofficial project, not an official release by the original developer.

<a href="https://www.buymeacoffee.com/edremix" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" style="height: 60px !important;width: 217px !important;" ></a>

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/J3J51IXR7B)

![HD title screen](docs/screenshots/01-main-menu.png)

## What was rebuilt and improved

### Original campaign and gameplay

- Preserved all **100 original levels**, **14,582 raw block entries**, and **22 power-up types**, including the original level arrangements and data provenance.
- Reimplemented the gameplay as a native application with mouse, keyboard, and touch input.
- Refined ball/paddle collision handling and replacement-ball launches. A replacement ball is prepared above accumulated debris, with a small launch pocket when necessary.
- Kept normal floor and debris contact hazardous during active play.
- Added local progression, current-game saves, high scores, configurable controls, cheats, and a level editor with a restore-original option.

### High-resolution visuals

- Rebuilt **169 block material profiles** using their established vector contours, retaining block proportions, spacing, and level geometry.
- Added beveled 3D-style surfaces, fine edge highlights, smooth lighting gradients, and richer reflections.
- Imported material sources at **16 texture pixels per logical game unit**, with mipmaps for cleaner downscaling.
- Added high-resolution ball surfaces, a smooth rounded metallic paddle, clearer vector power-up pictograms, and sharp MSDF text.
- Refined the playfield outline and background grid, with an HD title image and display-filling backgrounds.
- Enlarged score, level, lives, and pause information while keeping the HUD in a single readable row.

### Fine confetti and flowing debris

- Destroyed blocks burst into many fine grains that rotate, spread upward and sideways, and remain airborne before settling.
- Settled grains stay individually visible and retain their own stored colors instead of becoming single-color columns.
- Whole grains retain their colors while flowing into neighboring lower areas; only sub-grain remainders combine proportionally.
- Limited visible pile depth to the lower arena and preserved material quantity during sideways flow.
- Restricted debris rendering to the actual curved playfield silhouette, keeping it inside the frame in all five themes.
- Batched particle rendering supports up to 6,000 airborne grains and 22,000 visible settled grains.

### Complete explosion sequences

- Added main blasts and local block bursts for Smart Bomb, plus longer Dynamite effects.
- Nuke destroys blocks progressively in an outward-moving wave.
- Final explosions now continue through their full aftermath: flying debris and settled remnants fade before the completion banner and next level.
- The approximately six-second aftermath preserves the pre-animation time bonus and works with pause, save/resume, and the final level.
- Prevented duplicate completion bonuses after reloading and life loss during the aftermath.

### Music and audio

- Replaced the short repeating music behavior with three longer arrangements: **Arcade Momentum**, **Pocket Skyline**, and **Afterglow Circuit**.
- Nearly ten minutes of automatic playlist playback, including menu music.
- Level changes do not restart the music; muting pauses at the current playback position.
- Original sound samples are retained where used, alongside modernized presentation. The new music is not the unchanged original soundtrack.

### Windows and Android presentation

| Windows | Android |
| --- | --- |
| Native x64 portable application | Native ARMv7, ARM64, and x86_64 APK |
| Starts in a window; F11 toggles fullscreen | Portrait orientation |
| Mouse and configurable keyboard controls | Touch paddle movement and tap-to-launch |
| Uniform playfield geometry | Fixed 240 × 320 logical arena, fitted uniformly within the safe display area |
| Local saves and settings | Backgrounds fill the display independently of the arena |

The Android outline marks the playable arena; extra background space does not extend gameplay. Cutouts and system bars are considered by the layout.

### Portable save backups — version 2.1

**Options → Save Backup / Restore** exports one `.bustem` file containing the current game, progress, high scores, settings, control bindings, and edited levels.

Import checks the format, checksum, and data structure before confirmation. Cancel leaves the current data unchanged. An automatic local pre-import snapshot enables **Undo Last Import**. Backups preserve individual debris colors and partial explosion sequences; restoration waits for an explicit resume.

Copy an exported backup outside the application's private storage before uninstalling. The local undo snapshot alone does not survive an uninstall reliably. See the installation guides for local Android Downloads/Documents file handling.

## Screenshots

These PNGs were captured from the **exported Windows 2.1 application**, without repainting or AI image generation. Representative levels/effect phases were staged through the game code. The Android image is a **Windows-rendered Android layout preview**, not a physical-phone capture.

| First original level in HD | Rounded blocks |
| --- | --- |
| ![First level](docs/screenshots/02-original-level-hd.png) | ![Rounded block theme](docs/screenshots/03-round-blocks.png) |

| Geometric block theme | Fine airborne confetti |
| --- | --- |
| ![Geometric blocks](docs/screenshots/04-geometric-blocks.png) | ![Airborne confetti](docs/screenshots/05-fine-confetti.png) |

| Individually settled grains | Nuke aftermath |
| --- | --- |
| ![Settled grains](docs/screenshots/06-settled-individual-grains.png) | ![Nuke blast](docs/screenshots/07-nuke-aftermath.png) |

| Backup and restore | Android portrait layout preview |
| --- | --- |
| ![Backup screen](docs/screenshots/08-backup-and-restore.png) | ![Android layout preview](docs/screenshots/09-android-layout-preview.png) |

## Downloads

Get the Windows ZIP and Android APK from the [public v2.1.0 release](https://github.com/edremix/BustEm-HD-Remake/releases/tag/v2.1.0). The source archive is also listed below. No new distribution rights are asserted.

| Package | File |
| --- | --- |
| Windows x64 portable build | [Bustem-2.1.0-Windows.zip](https://github.com/edremix/BustEm-HD-Remake/releases/download/v2.1.0/Bustem-2.1.0-Windows.zip) |
| Android APK | [Bustem-2.1.0-Android.apk](https://github.com/edremix/BustEm-HD-Remake/releases/download/v2.1.0/Bustem-2.1.0-Android.apk) |
| Complete Godot source project | [Bustem-2.1.0-Source.zip](Bustem-2.1.0-Source.zip) |
| Download verification | [SHA256SUMS.txt](SHA256SUMS.txt) |

The repository guides reflect the latest documentation corrections. Existing release archives retain their originally packaged documentation.

## Installation and controls

- [Windows installation and setup](INSTALLATION-WINDOWS.md)
- [Android installation and setup](INSTALLATION-ANDROID.md)
- [Combined quick reference](INSTALLATION-AND-SETUP.md)
- [Release 2.1 notes](RELEASE-NOTES-2.1.md)

Windows: extract the release ZIP and run `Windows/Bustem.exe`. Android: install the release APK over the compatible existing application to retain local data. Windows needs OpenGL 3.3-capable graphics; Android requires version 7 / API 24 or later.

Move the paddle with the mouse, arrow keys, or touch. Click/tap or press Space to launch. Esc pauses, F11 switches fullscreen on Windows, M toggles music, and S toggles sound. Controls can be changed under Options.

## Source and builds

The complete Godot project is supplied as [Bustem-2.1.0-Source.zip](Bustem-2.1.0-Source.zip). Extract it and open `source/project.godot` in **Godot 4.5.2**. Install the matching export templates. Android builds additionally require the configured Android SDK and JDK 17. Signing credentials and local caches are not included.

The source contains raw level data and the resource provenance manifest, automated checks, SVG material sources, and scripts for regenerating the HD surfaces and music. Music generation uses NumPy and SoundFile; the surface generator uses the Python standard library.

## Verification and known limits

The release passed engine, HD/music, material, sand/HUD, individual-grain, bomb/boundary, Nuke, and save-backup checks. Windows rendering and the backup round-trip were also checked in the exported application. See [TEST-REPORT.txt](TEST-REPORT.txt).

The user confirmed the previous Android gameplay and installation/update behavior. The newly added Android backup file-picker flow still needs a separate device check. Windows-rendered phone/tablet/square previews do not replace physical-device tests.

This is a **new implementation**, not a verified instruction-for-instruction recreation. Exact original physics, timings, scoring, sand distribution, random sequences, and every special dialog/intro flow have not been confirmed as 1:1 identical. Some historical intro/credit images remain original-resolution assets. The Windows executable is not publisher-signed; Android retains the existing local development certificate for compatible updates.

## Credits and notices

**Bust'Em HD Remake Windows Mobile PC-Port by edremix**

The original game's creators retain their original credits. Original data and resources are documented in the source manifests. Third-party notices are preserved in [ORIGINAL-LICENSE.txt](ORIGINAL-LICENSE.txt), [GODOT-NOTICES.txt](GODOT-NOTICES.txt), and [FONT-NOTICES.txt](FONT-NOTICES.txt). This repository does not assign a new open-source license to the original game assets.
