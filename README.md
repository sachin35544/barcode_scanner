<p align="center">
  <img src="docs/readme-assets/hero.svg" alt="QR Scan & Generate — Scan. Create. Share." width="100%" />
</p>

<h1 align="center">QR Scan &amp; Generate</h1>

<p align="center">
  A Flutter-powered QR and barcode utility for fast camera scanning, gallery image recognition, and custom QR code creation.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-Framework-02569B?logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-Language-0175C2?logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/UI-Material%203-6750A4" alt="Material 3" />
</p>

<p align="center">
  <a href="https://github.com/sachin35544">Developer GitHub</a>
  &nbsp;·&nbsp;
  <a href="mailto:sachinkumawat.n@gmail.com">Contact</a>
</p>

---

## ✦ Overview

**QR Scan &amp; Generate** brings QR code and barcode scanning together with simple QR creation in one Android-focused mobile app. Scan codes with the camera or from an image in your gallery, then copy or open the decoded content. Enter text in the generator to create a QR code and export it as a PNG.

## ◈ Screenshots

Add the real screenshots captured from the current app build to the `screenshots/` folder using these filenames.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/scanner.png" alt="Live QR and barcode scanner" width="260" />
      <br /><strong>Live Scanner</strong>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/scan-result.png" alt="Decoded scan result and actions" width="260" />
      <br /><strong>Scan Result</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="screenshots/qr-generator.png" alt="QR code generator and PNG export" width="260" />
      <br /><strong>QR Generator</strong>
    </td>
    <td align="center" width="50%">
      <img src="screenshots/settings.png" alt="Settings and app information" width="260" />
      <br /><strong>Settings</strong>
    </td>
  </tr>
</table>

## ✧ Features

| Feature | What it does |
|---|---|
| **Live QR & barcode scanning** | Reads codes through the device camera with `mobile_scanner`. |
| **Custom scan overlay** | Displays a framed scan area with corner guides and an animated laser. |
| **Torch & camera controls** | Toggles the flashlight and switches between available cameras. |
| **Gallery image scanning** | Selects an image and searches it for a readable code. |
| **Scan-result actions** | Selects and copies decoded text, opens supported links, or falls back to a Google search. |
| **Live QR generation** | Creates a QR code as text is entered, using `qr_flutter`. |
| **PNG export** | Captures the rendered QR widget and saves a timestamped PNG on Android. |
| **App settings & links** | Includes sharing, rating, policy, disclaimer, and feedback actions. |

## ⌘ How it works

<p align="center">
  <img src="docs/readme-assets/architecture.svg" alt="QR Scan & Generate app flow" width="100%" />
</p>

**Scanning:** Camera detections and gallery-image analysis are handled by `mobile_scanner`. The decoded value is presented in a result sheet, where it can be copied or opened.

**Generating:** Text input is rendered as a QR widget with `qr_flutter`. The widget is captured through a `RepaintBoundary` and converted into PNG bytes for Android file output.

## ◇ Tech Stack

- **App:** Flutter, Dart, Material 3
- **Android integration:** Kotlin `MainActivity`, Gradle Kotlin DSL
- **Scanning:** `mobile_scanner` 7.0.0
- **QR generation:** `qr_flutter` ^4.1.0
- **Gallery picker:** `image_picker` ^1.2.1
- **External actions:** `url_launcher` ^6.3.2, `share_plus` ^12.0.1
- **Build configuration:** Android Gradle Plugin 8.11.1, Kotlin Android plugin 2.2.20, Gradle 8.14, compile SDK 36, target SDK 35

## ⚙️ Engineering Highlights

- Combined live camera scanning and still-image code recognition in a single scanner workflow.
- Managed camera start/stop behavior around Flutter app lifecycle changes.
- Built a custom animated scanner overlay with `CustomPainter`.
- Added result handling for selectable text, clipboard copying, URI/email launching, and search fallback.
- Generated QR codes from changing user input and captured the rendered widget for PNG export.
- Kept the app lightweight with screen-level state and no application backend or database.

## ▣ Project Structure

```text
QR-Scan-Generate/
├── lib/
│   ├── main.dart                 # App entry, theme, splash and tab navigation
│   ├── ...                       # Scanner, generator and settings screens
├── android/
│   ├── app/
│   │   ├── build.gradle.kts      # Android build and release configuration
│   │   └── src/main/             # Manifest, Kotlin activity and resources
├── assets/                       # App assets, if configured
├── test/                         # Flutter tests
├── pubspec.yaml                  # Flutter dependencies and SDK constraints
├── pubspec.lock
└── README.md
```

> The exact screen filenames should be reflected in this tree when the repository's current `lib/` folder is finalized. The app's reviewed organization is screen-focused, with shared theme values and app links in `main.dart`.

## ⬇️ Download

Get the Android APK from the repository's **Releases** page. Attach the APK to a GitHub Release to make it available here.

**Suggested release asset name:** `QR-Scan-and-Generate.apk`

> Replace the Releases link with the repository's actual release URL once the GitHub repository name is confirmed.

## ⚠️ Compatibility & Release Notes

- The Android project is the platform configuration covered by this project overview.
- Live scanning requires camera access. Gallery scanning requires selecting an image.
- PNG export currently writes to a fixed `/storage/emulated/0/Download` path. Validate saving on the Android versions you intend to support; the current legacy storage permission configuration may not cover modern Android storage behavior.
- The reviewed Gradle configuration uses **debug signing for the release build**. Configure a dedicated release keystore before treating an APK as a production-signed release.
- The current `test/widget_test.dart` contains the default Flutter counter-app assertions and should be replaced with tests for the actual scanner, generator, and settings flows.
- No backend, database, or remote application data store is included in the reviewed implementation.

## ◌ License

Add the project's chosen license file and update this section before redistributing the source code. No license grant is asserted here.

---

## Contact

**Sachin Kumawat**  
[✉️ sachinkumawat.n@gmail.com](mailto:sachinkumawat.n@gmail.com)  
[⌘ github.com/sachin35544](https://github.com/sachin35544)
