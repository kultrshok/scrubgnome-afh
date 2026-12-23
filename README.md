# Scrubgnome Away from Home

Scrubgnome Away from Home (AFH) removes hidden metadata from phone videos before they are posted. It is the video companion to desktop [Scrubgnome](https://github.com/kultrshok/scrubgnome).

1. **Pick** a video, or share one to "Scrub with Twig" from the gallery.
2. **Review** what it discloses: GPS location, recording time, phone make and model, software version and hidden data tracks.
3. **Scrub & save** a clean copy to `Movies/Scrubgnome/` with a random file name.
4. **Share or upload** the clean copy.

An optional check scans the audio for inaudible ultrasonic beacons (17.5 to 22 kHz).

| Edition | Description |
|---|---|
| Android app | Installed APK with no internet permission |
| [Web version](https://kultrshok.github.io/scrubgnome-afh/) | iPhone and other browsers; works offline once added to the home screen; its security policy blocks sending data |

All processing is on the device. See also the [FAQ](FAQ.md) and [Bug Fixes](Bug%20Fixes.md).

## Contents

- [Android installation](#android-installation)
- [iPhone and web version](#iphone-and-web-version)
- [Removed data](#removed-data)
- [Ultrasonic tone check](#ultrasonic-tone-check)
- [Building](#building)
- [Project layout](#project-layout)
- [License](#license)

## Android installation

Requires Android 10 or later. No app store is needed.

1. Download the APK from **Releases**, or from **Actions** → newest successful **Build APK** run → **ScrubgnomeAFH-apk** (a zip containing the APK).
2. Copy it to the phone, open it and allow installation from that application once.

## iPhone and web version

1. Open `https://kultrshok.github.io/scrubgnome-afh/` in Safari.
2. Select **Share → Add to Home Screen**.
3. Select **Pick a video**, then **Browse** to choose from Files.
4. Select **Scrub & save clean copy**, **Save / share**, then **Save Video**.

> [!NOTE]
> **Browse** supplies the original file. The Photo Library option can supply a re-compressed copy.

The web version never loads the whole video: it reads the header boxes and assembles the clean copy from unchanged slices of the original plus small patches. The tone check decodes only the audio frames. Its output is byte-for-byte identical to the Android (Java) scrubber.

## Removed data

| Data | Location in file | Action |
|---|---|---|
| GPS location | `©xyz`, QuickTime location keys, XMP | box neutralized and zeroed |
| Recording date/time | `mvhd` / `tkhd` / `mdhd` headers, `©day`, XMP | timestamps zeroed |
| Phone make & model | `com.android.model`, `©mak`/`©mod`, Apple keys | box neutralized and zeroed |
| OS / software version | `com.android.version`, `©swr`, `©too` | box neutralized and zeroed |
| Hidden data tracks | Pixel `mett`, iPhone `mebx`, camera-motion/GPS, subtitle tracks | sample bytes zeroed **and** track removed |
| XMP sidecar blobs | top-level `uuid` boxes | neutralized and zeroed |
| Vendor trailers | junk after the movie data (e.g. Samsung) | cut off |
| Handler names | `hdlr` ("VideoHandle", "Core Media…") | blanked |
| Original filename | `PXL_20261108_001736.mp4` *is* a timestamp | clean copy gets `scrubbed_<random>.mp4` |

**Lossless:** nothing is re-encoded. Metadata boxes become zero-filled `free` boxes of the same size, so file pointers stay valid and video and audio are bit-for-bit unchanged. Supported: MP4, MOV, 3GP. Not supported: WebM, MKV.

> [!NOTE]
> Each result is re-scanned. If data remains, the web version saves the copy as `NOT_CLEAN_recheck_<random>`; do not post it. The Android app does not save it.

## Ultrasonic tone check

Cross-device ad tracking can play near-ultrasonic beacons (steady pilot tones or short data bursts) that phones record and people do not hear. The check decodes the audio on the device and runs an FFT over 17.5 to 22 kHz.

| Result | Meaning |
|---|---|
| 🔴 **Steady inaudible tone** | A constant narrow tone, beacon-like. Could also be electronics (chargers, displays, pest repellers). |
| 🟠 **Possible data bursts** | Narrow blips that come and go or hop frequencies. |
| 🔵 **Some ultrasonic noise** | Broadband hiss, no beacon pattern. |
| 🟢 **No tracking tones** / **No room for hidden tones** | Clean, or the phone's encoder already cut everything above the beacon band. |

> [!NOTE]
> The result is a warning, not proof. A faint beacon under loud full-range sound can be missed, and watermarks within the audible range are not detected. AFH does not remove tones; use desktop Scrubgnome's audio cleaning.

## Building

GitHub Actions builds the APK on push (`.github/workflows/build-apk.yml`). In Android Studio, open the folder, wait for Gradle sync and run with a phone connected (USB debugging enabled).

The self-tests require ffmpeg, plus Java 17+ (Android core) or Node 22+ (web version).

Shell:

```bash
bash tools/selftest.sh
```

Shell:

```bash
bash tools/web-selftest.sh
```

## Project layout

```
app/src/main/java/com/kultrshok/scrubgnome/
├── core/Mp4Scrubber.java         ← the scrubber (pure Java, no Android; reusable module)
├── core/UltrasonicAnalyzer.java  ← the tone detector (pure Java, no Android; reusable module)
├── AudioToneScanner.java         ← Android audio decoder that feeds the analyzer
└── MainActivity.java             ← the one-screen UI (Twig's voice lives here)
web/
├── index.html                    ← the web/iPhone app (one screen)
├── js/scrubber.js                ← JS port of the scrubber (lazy, streams from the File)
├── js/tone.js                    ← JS port of the tone detector + AAC audio extractor
├── js/app.js                     ← UI glue, Twig's voice
└── sw.js, manifest.webmanifest   ← offline + Add to Home Screen
tools/                            ← self-tests
```
No third-party libraries. The two `core/` classes drop straight into any Java/Kotlin project.

## License

MIT © kultrshok. See [LICENSE](LICENSE).

<sub>Generated with AI</sub>
