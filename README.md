# Stardust Stacker — Offline Android Astrophotography Suite

**Deep-sky Milky Way stacking (RAW DNG & JPEG), Wind-Safe Foreground Freeze, Rolling Stack timelapses, Star Trails, Moon Stack, and Meteor Studio — 100% offline on Android.**

[![Official Website](https://img.shields.io/badge/Website-Stardust%20Stacker-00F2FE?style=for-the-badge)](https://akhilkprakashan.github.io/Stardust-Stacker/)
[![Download Latest APK](https://img.shields.io/badge/Download-APK%20v2.1-10E5A5?style=for-the-badge&logo=android&logoColor=white)](https://github.com/akhilkprakashan/Stardust-Stacker/releases/latest/download/StardustStacker-v2.1.apk)
[![Report a Bug](https://img.shields.io/badge/Support-Report%20Bug-FFD166?style=for-the-badge)](https://github.com/akhilkprakashan/Stardust-Stacker/issues/new/choose)

> **Official Download Website:** [akhilkprakashan.github.io/Stardust-Stacker](https://akhilkprakashan.github.io/Stardust-Stacker/) &bull; **Creator:** Akhil K Prakashan ([Instagram `@akhil_k_prakashan`](https://www.instagram.com/akhil_k_prakashan/) &bull; `thestardustexplorer@gmail.com`)

---

## Download & Install (Android)

1. Tap the download link on [**Latest Release (`v2.1`)**](https://github.com/akhilkprakashan/Stardust-Stacker/releases/latest) (direct APK: [**`StardustStacker-v2.1.apk`**](https://github.com/akhilkprakashan/Stardust-Stacker/releases/latest/download/StardustStacker-v2.1.apk)).
2. Open the downloaded `.apk` from your browser downloads or Files app.
3. If Android asks for **"Install unknown apps"** permission for Chrome/Files, allow it once to install.
4. *(First-time sideloads outside Google Play may show a quick Google Play Protect scan notice before installing.)*

**Device Requirements:** Android 8.0+ (`arm64-v8a`, 64-bit phones).

### Release Integrity (v2.1)
- **File:** `StardustStacker-v2.1.apk` (`27,252,587` bytes)
- **SHA-256:** `71D6BF3C7C4CA644C9CC4CB0E1D662EF8C31F7671C715D42EA6576A81B6F706C`

---

## Key Features

- **Sky Stack (Deep-Sky Milky Way — Mobile Sequator Alternative):**
  - Supports **16-bit linear Bayer RAW DNGs** as well as JPEG images (plus optional Dark & Flat calibration frames).
  - Auto-aligns drifted and rotated frames via **8-DOF wide-angle homography** and rejects airplane/satellite streaks via sigma-clipping.
  - **Wind-Safe Foreground Freeze:** Guided-Filter sky/horizon matting keeps palm fronds, trees, and mountain silhouettes razor-sharp while stacking stars cleanly in thin sky gaps.
  - **Flat-less Vignette & Gradient Removal:** Radial vignette division + skyglow polynomial subtraction, SCNR green airglow removal, MTF + Asinh auto-stretch, star light enhancement, and wavelet dust-lane sharpening.
  - Before/After comparison slider, live **Fine-Tune** sliders, **48-bit uncompressed TIFF / 16-bit PNG** masters, and **Android 14+ Ultra HDR** export.
- **Rolling Stack (Milky Way Timelapses):**
  - Stacks every frame with its surrounding temporal window (`K` frames) while locking white balance and stretch curves so timelapses have zero brightness pumping.
  - Exports stacked photo sequences and optional hardware-encoded **MP4 timelapse videos**.
- **Star Trails:**
  - Blends hundreds of frames cleanly (`Lighten`, `Comet`, `Vortex Warp`, `Reverse Comet`) with tripod wind stabilization, streak suppression, deflickering, and MP4 export.
- **Moon Stack:**
  - Subpixel lunar phase-correlation alignment and multi-scale wavelet sharpening for crater clarity.
- **Meteor Radiant Studio:**
  - Brush-mask fireballs and shooting stars from single exposures and star-lock composite them onto your stacked sky with Bayer de-zippering.

---

## Report a Problem or Request a Feature

Ran into a crash, alignment issue, or visual artifact? **[Open a Bug Report](https://github.com/akhilkprakashan/Stardust-Stacker/issues/new/choose)** or email [`thestardustexplorer@gmail.com`](mailto:thestardustexplorer@gmail.com) and include:
- Your **phone model & Android version**
- Which mode you used (**Sky Stack / Rolling Stack / Star Trails / Moon Stack**) and **RAW DNG vs JPEG**
- A **screenshot** of the issue *(for Sky Stack edge or vignette checks, enabling `Debug: Save Mask & Vignette Plots` in Advanced Settings and attaching those images helps fastest)*

---

## Privacy & Permissions

- **100% On-Device Processing:** All DNG decoding, alignment, stacking, and MP4/TIFF exports happen locally on your device. No internet permission, zero ads, and no photos or telemetry ever leave your phone.

---

> *Note: This repository is the official public release & documentation portal for **Stardust Stacker**. Source code is closed-source and maintained privately.*
