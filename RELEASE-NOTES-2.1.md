# Bust'Em HD Remake Windows Mobile PC-Port by edremix

Release 2.1.0 · 15 November 2026

- Added Options → Save Backup / Restore on Android and Windows.
- Export one `.bustem` file containing the current game, progress, high scores, settings, controls, and edited levels.
- Import validates the format, checksum, settings, and saved-game structure before confirmation.
- Added Undo Last Import using an automatic local pre-import snapshot.
- Supports settings-only backups, individual confetti colors, and partial explosion aftermath sequences.
- Existing gameplay and user-data locations remain unchanged. Android version code 11; package identity and signing certificate retained for updates.

Use local Downloads or Documents for Android backups, and copy the exported file somewhere safe before uninstalling. The local undo snapshot is not an external backup. See INSTALLATION-ANDROID.md or INSTALLATION-WINDOWS.md for the complete procedure.

The user has confirmed previous Android gameplay and installation/update tests. The new backup logic and UI were tested on Windows; the Android file picker requires a separate device check. No store or commercial publication is included.
