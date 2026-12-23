# Scrubgnome Away from Home: FAQ

Video application (Android and web).

## General

**Removed data**
GPS location, recording date and time, phone make and model, software version, hidden data tracks and vendor trailers. Video and audio are not re-encoded.

**Uploads**
None. The Android app has no internet permission; the web page's security policy blocks sending data.

**Formats**
MP4, MOV and 3GP. WebM and MKV are not supported.

**Random file names**
Phone file names such as `PXL_<date>_<time>.mp4` are timestamps. Clean copies are named `scrubbed_<random>`.

## iPhone and web version

**Installation**
Open `https://kultrshok.github.io/scrubgnome-afh/` in Safari and select **Share → Add to Home Screen**. It works offline after the first visit.

**Photo Library or Browse**
**Browse** (Files) supplies the original file. The Photo Library can supply a re-compressed copy.

**"Something survived the scrub"**
Do not post the file. A copy named `NOT_CLEAN_recheck_<random>` can be kept: select **Save copy for rechecking**, **Save Video**, then **Scrub another** and load the copy. **Geek mode** lists what remains. If it persists, use desktop Scrubgnome.

**Home-screen icon after an update**
iOS does not refresh home-screen icons. Delete the home-screen application and add it again from Safari.

## Android

**Installation**
Download the APK from **Releases** (or **Actions → latest Build APK → Artifacts**), open it and allow installation once. Requires Android 10 or later.

**Sharing from the gallery**
Share a video to **Scrub with Twig**. Clean copies are saved to `Movies/Scrubgnome/`.

## Ultrasonic tone check

**Function**
Scans the audio for near-ultrasonic beacons (17.5 to 22 kHz) and reports the result.

**A detected tone**
A warning, not proof of tracking. Chargers, screens and pest repellers can produce tones in the same band. AFH does not remove tones; desktop Scrubgnome's audio cleaning does.

**Missed detections**
A faint beacon under loud audio can be missed. Watermarks within the audible range are not detected.

## Limits

**Filming location**
Only hidden data is removed. Signs, landmarks, reflections and distinctive sounds in the recording remain. Desktop Scrubgnome addresses the audio.

**Lossless processing**
Metadata blocks are replaced with blank blocks of the same size; video and audio are bit-for-bit identical.

---
Author: kultrshok · MIT License · Generated with AI
