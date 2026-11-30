# Bust'Em HD Remake Windows Mobile PC-Port by edremix

Installation and Setup Guide · Release 2.1.0

Detailed platform guides: [Windows Installation and Setup](INSTALLATION-WINDOWS.md) and [Android Installation and Setup](INSTALLATION-ANDROID.md).

## Windows portable package

1. Download the Windows ZIP and extract the complete archive into a folder you can write to.
2. Open the extracted `Windows` folder and run `Bustem.exe`.
3. Select New Game and choose an unlocked level.
4. Move the paddle with the mouse or arrow keys. Click or press Space to launch.

The application starts in a window. Press F11 to toggle fullscreen and Esc to pause. Press M to toggle music and S to toggle sound effects. Use Options → Configure Controls to change key bindings. No emulator or separate game-data import is needed by this native build.

Windows x64 and an OpenGL 3.3-capable graphics driver are required. The release executable is not publisher-signed.

## Android installation

1. Copy `Bustem-2.1.0-Android.apk` or `Bustem.apk` to your Android device.
2. Open the APK with your file manager. If Android asks, allow that file manager to install this application, then return to the installation screen.
3. Install and open Bustem Original Reconstruction.
4. Hold the device in portrait orientation. Drag to move the paddle and tap within the outlined arena to launch.

Android 7 / API 24 or later is required. Supported architectures are ARMv7, ARM64, and x86_64. The arena scales uniformly inside the safe screen area; the backgrounds cover the display. The outlined arena marks the actual playable area.

The package identifier and signing certificate match earlier reconstruction builds. Install over the previous version to retain its local data. Uninstalling may delete saves and settings. This APK uses the project's existing local development certificate. The user has confirmed Android gameplay and installation/update behavior for the previous release. The new backup file-picker workflow has not yet been verified on an Android device.

## Settings, progress, and backups

Progress, saved game, edited levels, settings, and high scores are stored locally. On Windows, the Godot user-data directory is normally `%APPDATA%/BustemOriginalReconstruction`. Close the application before copying this directory as a backup. Restore it to the same location while the game is closed.

M and S provide quick music/sound toggles. Longer music tracks continue across level changes. Muting preserves the playback position. Pause freezes gameplay and explosion aftermath sequences.

## Updating

For the portable Windows version, extract the new archive into a separate folder and launch its executable. The user-data directory remains the same. Do not replace or delete your saved-data folder. For Android, install the compatible APK over the existing package.

## Back up and restore your saved data

Open **Options → Save Backup / Restore**. A `.bustem` backup contains your current game, unlocked levels, high scores, options, control bindings, and edited levels. It does not contain the application or game assets.

### Export before uninstalling

1. Select **Export Backup**.
2. Save the file in the device's local **Downloads** or **Documents** folder, outside the application's private storage.
3. Wait for the exported confirmation, then use your file manager to copy the file to a PC, external storage, or another safe location.
4. Keep that copy before uninstalling or resetting the application.

On Android 10 and later, the app requests the system file picker. Select local device storage; remote/cloud document providers are not supported by this Godot build. On Android 7–9, a file dialog is used and Android may ask for storage permission. If the device's file picker cancels or the destination cannot be written, the app reports this and your saved game remains unchanged.

### Import after reinstalling

1. Install and open the application.
2. Copy your backup into the device's local Downloads or Documents folder.
3. Open **Options → Save Backup / Restore → Import Backup** and select the `.bustem` file.
4. Review the displayed level and score, then select **Restore**, or **Cancel** to keep the current data.
5. Return to the main menu and select **Resume Game** if the backup contains an active game.

Import replaces the current game, progress, high scores, settings, and edited levels. The application checks the backup format, checksum, and data structure before asking for confirmation. Damaged or unsupported backups are rejected. A settings-only backup is valid even when there is no active game.

**Undo Last Import** restores the local snapshot taken immediately before the latest import. It also asks for confirmation. This local undo copy is stored inside the app and is not a substitute for your exported file: uninstalling can remove it. Export a backup separately before uninstalling.

Backups preserve individual floor-grain colors and partial explosion sequences. Restoring does not resume gameplay automatically. The backup round-trip and menus were tested on Windows; the new Android file-picker workflow still needs its own device check, independently of the previously confirmed Android gameplay and update tests.

## Troubleshooting

- If Windows graphics fail to initialize, update the graphics driver and confirm OpenGL 3.3 support.
- If a replacement ball cannot launch, ensure the game is not paused, a hint is not open, and an explosion aftermath sequence is not still running.
- A six-second explosion aftermath followed by the level-completion banner is intentional.
- Floor debris remains hazardous during normal play. A replacement ball has a protected preparation area, rather than general invulnerability.
- Extra Android background space is decorative. Touch inside the outlined arena to launch.
- If Android rejects an update as incompatible, check that the existing package is the same reconstruction and uses the same signing certificate. Back up data before considering an uninstall.

## Building from source

Open `source/project.godot` with Godot 4.5.2 and install its export templates. Windows exports use the Windows Desktop preset. Android exports additionally require the configured Android SDK and JDK 17. Export signing credentials are local and are not included in the source archive.

`compose_hd_music.py` needs NumPy and SoundFile. `build_hd_surfaces.py` uses the Python standard library. See README.md for resource provenance and ORIGINAL-LICENSE.txt, GODOT-NOTICES.txt, and FONT-NOTICES.txt for the retained third-party notices.
