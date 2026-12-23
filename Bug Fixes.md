# Scrubgnome Away from Home: Bug Fixes

Fixed defects and known issues.

## v1.0 (2026-11-14)

**Fixed: iPhone videos failing with "Something survived the scrub: Other tags"** (iPhone web app and Android)
iPhone videos keep a small metadata block inside each track. It was removed correctly, but the verification pass reported the empty replacement block as leftover tags and refused to save a clean video. Blank blocks are now recognized anywhere in the file.

**New: a copy is kept when a scrub can't finish** (iPhone web app)
A failed scrub previously produced no file. A second pass now runs automatically; if data remains, a copy named `NOT_CLEAN_recheck_<random>` is saved with a red warning. Do not post that copy.

**New: app icon.** On iPhone, add the app to the home screen again to see it.

**Fixed: release builds** now start for version tags written as `V1.0` as well as `v1.0` (phone keyboards capitalise the first letter).

## Known issues

- **iPhone home-screen icon doesn't update** after an app update. iOS behaviour; add the app again from Safari.
- **Photo Library picks on iPhone** can supply a re-compressed copy. Use **Browse** for the original.
- **Tone removal** isn't in the pocket edition. Use desktop Scrubgnome.

## Reporting a bug

Open a GitHub issue. Include the phone model, iOS or Android version, the exact red message, and (with **Geek mode** on) the detail list. **Do not attach the video**: it contains the data to be removed.

---
Author: kultrshok · MIT License · Generated with AI
