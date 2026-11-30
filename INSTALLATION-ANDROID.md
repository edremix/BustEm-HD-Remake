# Bust'Em HD Remake Windows Mobile PC-Port by edremix

Android Installation and Setup · Release 2.1.0

## Requirements

Android 7.0 / API 24 or later. Supported processor architectures are ARMv7, ARM64, and x86_64. This is a native application with a fixed portrait arena and display-filling backgrounds.

## Installation and first launch

1. Download `Bustem-2.1.0-Android.apk` from the private repository's [Releases page](https://github.com/edremix/BustEm-HD-Remake/releases) and transfer it to the device if needed.
2. Open the APK using the device's file manager.
3. If Android requests permission for this file manager to install the application, allow it and return to the installation screen. Menu names vary by device.
4. Complete installation and open Bustem Original Reconstruction.
5. Hold the device in portrait orientation, select New Game, and choose an unlocked level.
6. Drag within the outlined playfield to move the paddle. Tap inside it to launch.

No separate data import is needed. The Android package identifier is `org.bustem.reconstruction`. The application is separate from Neon Break.

## Display, touch, and audio setup

The logical playfield remains 240 × 320 units. It scales uniformly and is centered within the safe screen area. Background artwork fills the remaining display. The outline marks the actual arena: extra background space is decorative, and tapping outside the arena does not launch the ball.

Use the on-screen pause control to pause. Open Options to adjust music and sound effects. Music continues across level changes and retains its playback position when muted. Display cutouts and system bars are considered by the layout; the user has confirmed the previous Android gameplay behavior. The newly added backup file picker is a separate outstanding device check.

## Updating and saved data

Release 2.1 uses the same package identifier and local signing certificate as earlier reconstruction builds. Install the new APK over the existing application to retain its local data. Uninstalling first can delete saved games, settings, edited levels, and high scores.

If Android reports an incompatible update, confirm that the installed application is the same reconstruction and was signed with the same certificate. Do not uninstall it before considering how to preserve its data. Use the backup export/import procedure below to preserve your data before an uninstall. Automatic Android data backup remains disabled.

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

- If installation is blocked, check permission for the file manager that opened the APK and confirm the device meets the Android version and architecture requirements.
- If the package will not update, check its package identity and certificate as described above.
- If launch does not respond, tap inside the arena and check for pause, an open hint, or an unfinished explosion sequence.
- A completed explosion aftermath followed by the level banner is intentional.
- Floor confetti remains hazardous during gameplay, while replacement balls have a protected preparation area.
- If sound is absent, check Options and the device's media volume.

## Verification and notices

The release APK was built, its metadata and signatures were verified, and its signing certificate was compared with version 1.8. Phone, tablet, and square layouts were previewed on Windows. The user has confirmed Android gameplay and installation/update behavior for the previous release. The new backup file-picker workflow has not yet been verified on an Android device. This APK uses the project's existing local development certificate; store publishing requires separate release preparation.

See [README.md](README.md), [RELEASE-NOTES-2.1.md](RELEASE-NOTES-2.1.md), and [TEST-REPORT.txt](TEST-REPORT.txt). Original and third-party notices are retained in ORIGINAL-LICENSE.txt, GODOT-NOTICES.txt, and FONT-NOTICES.txt.
