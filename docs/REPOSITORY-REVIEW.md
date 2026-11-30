# Repository review — 30 November 2026

- Repository visibility verified as private.
- All nine uploaded screenshots matched the original PNG Git blob hashes. They were moved into `docs/screenshots/` to match the README gallery links.
- Uploaded source ZIP matched the original 12,272,938-byte archive by Git blob SHA. The matching local archive passed a full ZIP integrity check (541 entries); signing keys and Godot import caches were absent.
- GitHub's SHA-256 digests for the uploaded Windows ZIP and Android APK matched the original release files exactly.
- Corrected stale 2.0 references in the 2.1 installation guides and removed Android-only instructions from the Windows backup section.
- Added repository checksums using the source archive's actual repository filename (`Bustem-2.1.0-Source.zip`). The original release checksum file names the same source bytes `Bustem-2.1.0-Quellprojekt.zip`; this is a filename difference, not a content difference.
- Existing release archives and third-party license notices are retained unchanged.
- Screenshot provenance remains explicit: captured from the exported Windows app, with the Android image labeled as a Windows-rendered layout preview.
- Previous gameplay/build tests were not rerun for these documentation-only changes. The Android backup file picker remains unverified on a physical device.
