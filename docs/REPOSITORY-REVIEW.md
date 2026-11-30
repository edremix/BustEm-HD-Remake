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

## Completed release verification

Release [`v2.1.0`](https://github.com/edremix/BustEm-HD-Remake/releases/tag/v2.1.0) is published within the private repository (not a draft). It includes the Windows ZIP, Android APK, complete source ZIP under the original `Quellprojekt.zip` filename, and the unchanged release checksum file. GitHub's SHA-256 digests for all four assets match the locally created originals. Every source entry in the release checksum file now has a corresponding release asset.

The README links directly to the verified Windows and Android downloads. All relative Markdown targets in the updated README and installation guides were checked against the committed repository tree; no missing targets remained. Nine screenshot files are present under the documented paths. No gameplay binaries were rebuilt or modified during the review.
