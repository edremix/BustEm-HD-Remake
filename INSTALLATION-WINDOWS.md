# Bust'Em HD Remake Windows Mobile PC-Port by edremix

Windows Installation and Setup · Release 2.1.0

## Requirements

A 64-bit Windows computer with a graphics driver supporting OpenGL 3.3. The game is a portable native application. No emulator or separate game-data import is required.

## Installation and first launch

1. Download `Bustem-2.1.0-Windows.zip`.
2. Extract the entire ZIP to a writable folder. Do not launch the executable from inside the ZIP viewer.
3. Open the extracted `Windows` folder and run `Bustem.exe`.
4. Select New Game and choose an unlocked level.
5. Move the paddle, then click or press Space to launch the ball.

The archive includes the application and English documentation. It does not register a Windows installer or create shortcuts automatically. You can create a shortcut to `Windows/Bustem.exe` manually. The executable has no publisher signature.

## Controls and settings

| Action | Default control |
| --- | --- |
| Move the paddle horizontally and vertically | Mouse or arrow keys |
| Launch the ball | Click or Space |
| Pause | Esc or the on-screen pause control |
| Toggle fullscreen | F11 |
| Toggle music | M |
| Toggle sound effects | S |

The game starts in a window. Open Options to adjust sound and gameplay preferences; Options → Configure Controls changes key bindings. Music plays in menus and during gameplay, continues across level changes, and retains its position when muted.

## Progress, updates, and backups

Progress, high scores, edited levels, settings, and the current game are stored separately from the application. The Windows user-data directory is normally `%APPDATA%\BustemOriginalReconstruction`.

Close the game before copying this directory as a backup. To restore a backup, close the game and copy the saved files back to the same directory. Keep a separate copy of the current data before replacing it.

To update, close the game, extract the new Windows release into a separate folder, and run its executable. Release 2.0 uses the existing user-data directory. Do not delete that directory while updating. To remove the portable application, delete its extracted folder; retain the user-data folder if you want to keep progress.

## Gameplay notes and troubleshooting

- Floor confetti remains hazardous during normal play. Replacement balls receive a safe launch pocket; this is not general invulnerability.
- Bomb, Dynamite, and Nuke aftermath effects finish and fade before the level-completion banner. The delay is intentional.
- If launch does not respond, check for a paused game, an open hint, or an explosion aftermath sequence.
- If graphics initialization fails, check the graphics driver and OpenGL 3.3 support.
- If the game has no sound, check its Options and the Windows volume mixer.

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

## Verification and notices

The exported Windows release was tested for startup, window/fullscreen switching, controls, music, gameplay, and rendering. Tests on every Windows configuration have not been performed. Exact original physics and all special sequences have not been verified as identical.

See README.md, RELEASE-NOTES-2.0.md, and TEST-REPORT.txt for details. Original and third-party notices are retained in ORIGINAL-LICENSE.txt, GODOT-NOTICES.txt, and FONT-NOTICES.txt.
