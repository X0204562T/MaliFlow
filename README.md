<p align="center">
  <img src="docs/assets/banner.png" width="100%" alt="MaliFlow Engine — real-time graphics processing for Arm Mali GPUs">
</p>

<h1 align="center">MaliFlow Engine</h1>

<p align="center">
  <strong>More fluid motion. Cleaner frames. Smarter presentation.</strong><br>
  An Android graphics suite engineered by <strong>NML</strong> for the Arm Mali-G610 MC6.
</p>

<p align="center">
  <a href="../../releases"><img src="https://img.shields.io/badge/Download-Releases-6C5CE7?style=for-the-badge&logo=github&logoColor=white" alt="Download releases"></a>
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android only">
  <img src="https://img.shields.io/badge/GPU-Arm_Mali--G610_MC6-00B8D9?style=for-the-badge" alt="Arm Mali-G610 MC6">
  <img src="https://img.shields.io/badge/License-Proprietary-555B66?style=for-the-badge" alt="Proprietary license">
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#configuration">Configuration</a> ·
  <a href="#diagnostics">Diagnostics</a> ·
  <a href="#compatibility--limitations">Compatibility</a> ·
  <a href="#faq">FAQ</a>
</p>

---

## Overview

**MaliFlow** is a proprietary, Android-focused graphics suite designed around the **Arm Mali-G610 MC6**. Its primary target device is the **Infinix GT 20 Pro**, powered by the MediaTek Dimensity 8200 Ultimate and tested against the project's target environment: XOS 16, Linux 6.12, Vulkan 1.3 and OpenGL ES 3.2.

The engine combines motion analysis, frame interpolation and spatial reconstruction in a GPU-oriented pipeline. Depending on the selected profile and presentation path, it can synthesize **up to five intermediate frames** between rendered frames and apply reconstruction or sharpening to the output.

MaliFlow is built around a conservative principle: **if the graphics device cannot be identified with sufficient confidence, it should not force the processing path.** At startup, the engine checks Vulkan device information, the Arm vendor identifier and the OpenGL ES renderer. It also validates the reported six-core GPU configuration when that information is available. Missing or conflicting evidence keeps presentation on the native path, with the companion app reporting the reason.

> [!IMPORTANT]
> MaliFlow is an **Android-only project**. Windows is not a supported target platform. This README is structured to remain readable on both desktop browsers and mobile GitHub clients; that does not imply Windows application support.

## At a glance

<p align="center">
  <img src="docs/assets/chip_emblem.png" width="150" alt="MaliFlow processor emblem">
</p>

- **Target GPU:** Arm Mali-G610 MC6
- **Primary device:** Infinix GT 20 Pro
- **Graphics interfaces:** Vulkan 1.3 and OpenGL ES 3.2
- **Kernel environment:** Linux 6.12
- **Processing:** Optical flow, frame synthesis, HUD-aware handling, scene-cut detection and spatial reconstruction
- **Android components:** Companion app, Vulkan layer, GLES wrapper and Magisk module
- **Distribution:** Compiled release binaries

## Features

### Motion processing
- Four-level RG16F image pyramids for motion analysis.
- Forward and backward matching with normalized cross-correlation and Census comparisons.
- Three-frame motion history to estimate velocity changes while preserving motion endpoints.
- Confidence checks based on forward/backward disagreement to identify unreliable motion paths.

### Frame synthesis and visual stability
- x2–x6 presentation modes using fractional time steps.
- HUD and subtitle protection using persistent color and motion checks.
- Scene-cut detection using luma/chroma histograms, color differences and edge changes.
- Motion-history reset when a hard cut is detected.
- Animation-cadence handling for repeated drawings, including animation on twos or threes.

### Spatial reconstruction
- Directional Lanczos-like reconstruction.
- Anti-ringing and debanding stages.
- An original four-channel residual CNN for luma refinement, inspired by the general Anime4K approach.
- Compact INT8 model weights with FP16 arithmetic on capable Valhall drivers.
- A lower-resolution host color framebuffer is required for actual spatial enlargement. At equal input and output resolution, the filter is used for sharpening instead.

### Companion and controls
- Per-application profiles.
- Precision, multiplier, de-ghosting, HUD sensitivity and sharpness controls.
- Predictive motion, scene-cut sensitivity, anime cadence and frame-drop guard settings.
- OLED-friendly dark interface with a floating edge-panel option.
- Copyable AI Debug & Optimization Report.

## Architecture

MaliFlow is composed of a GPU processing layer and companion-side controls. The following overview describes the intended data path, not a guarantee that every host application exposes an eligible surface.

```mermaid
flowchart TD
    A["Host application"] --> B["Eligible SDR render surface"]
    B --> C["Device and renderer validation"]
    C --> D["Frame history"]
    D --> E["Optical-flow analysis"]
    E --> F["Visibility and HUD protection"]
    F --> G["Scene-cut and cadence checks"]
    G --> H["Frame synthesis"]
    H --> I["Spatial reconstruction and sharpening"]
    I --> J["Presentation"]
    K["MaliFlow Companion"] -. "Profiles and controls" .-> C
    K -. "Diagnostics" .-> E
    K -. "Runtime settings" .-> H
```

### Processing stages

| Stage | Purpose |
| --- | --- |
| **Optical flow** | Builds multi-scale motion estimates from frame history. |
| **Visibility checks** | Uses forward/backward consistency to reduce unreliable motion. |
| **HUD protection** | Detects persistent screen-space elements such as HUDs and subtitles. |
| **Scene analysis** | Detects hard cuts and resets motion history when needed. |
| **Frame synthesis** | Generates intermediate presentation steps in the selected multiplier mode. |
| **Spatial filtering** | Reconstructs or sharpens the image before presentation. |

### Runtime paths

- **Vulkan:** `VK_LAYER_NML_MaliFlow` handles eligible SDR FIFO swapchains and acquires a separate image for each additional present.
- **OpenGL ES:** The wrapper shares images with Vulkan through `EGLImageKHR` and `AHardwareBuffer`, avoiding a CPU pixel-copy path.
- **Host integrations:** GLES, libmpv and emulator integrations can call the companion wrapper at their final swap. A WebView media host needs an app-controlled render surface.

## Installation

### Requirements

Before installing, make sure you have:

- An Android device matching the supported target hardware.
- Magisk with permission to install the supplied module.
- The MaliFlow APK and matching Magisk package from the same release.
- An application and render surface that permit the selected graphics integration.

### Install the companion and module

1. Open the [MaliFlow Releases](../../releases) page.
2. Download **MaliFlow.apk** and **MaliFlow-Magisk-arm64.zip** from the same release.
3. Install the APK.
4. In Magisk, choose **Modules → Install from storage** and select the ZIP.
5. Reboot when the module installation asks you to.
6. Open MaliFlow and review the hardware status before enabling an application profile.

The module also provides the companion APK and native libraries systemlessly. Use the APK and module package from the same release to avoid version mismatches.

### Enable the Vulkan layer for a test application

For a Vulkan test build that permits external GPU layers, select the target package with:

```sh
adb shell su -c '/data/adb/modules/maliflow/target.sh enable com.example.benchmark'
```

Replace `com.example.benchmark` with the actual package name of your test application.

Android selects one debug-layer target at a time. Restart the target application after changing the loader selection.

To disable the selection and restore the preceding Android loader configuration:

```sh
adb shell su -c '/data/adb/modules/maliflow/target.sh disable'
```

### OpenGL ES integrations

For a host application that integrates the GLES wrapper, call `mfEglSwapBuffers` or `mfEglSwapFramebuffer` at the presentation point. This requires an integration in the host; installing the companion app alone does not inject the wrapper into every application.

## Configuration

MaliFlow uses per-application profiles so settings can be adjusted for the content and render path being tested.

| Control | What it affects |
| --- | --- |
| **Precision** | Processing precision and quality/performance trade-offs. |
| **Multiplier** | Selected x2–x6 synthesis mode. |
| **De-ghosting** | Handling of trails and unreliable motion. |
| **HUD sensitivity** | Detection and protection of persistent screen-space elements. |
| **Sharpness** | Final image sharpening strength. |
| **Predictive motion** | Motion prediction behavior. |
| **Scene-cut sensitivity** | How readily abrupt transitions are detected. |
| **Anime cadence** | Handling of repeated animation drawings. |
| **Frame-drop guard** | Response to presentation or processing pressure. |

Start with conservative settings and change one control at a time. Compare the same scene and capture conditions when evaluating a change; otherwise, differences in source cadence or GPU load can make results difficult to interpret.

### Floating sidebar permissions

The floating edge panel requires Android permissions for:

- **Display over other apps**
- **Usage access**

Grant these from Android settings, then start the sidebar from the MaliFlow companion.

## Diagnostics

The built-in **Diagnostics & Profiler** groups Vulkan timestamp measurements into:

- Pyramid generation
- Optical-flow processing
- Visibility-mask processing
- Synthesis and spatial reconstruction

Where the driver exposes the required information, the profiler can also report submitted presentation rate, GPU clock, load and temperature.

Use **Copy AI Debug & Optimization Report** to copy a Markdown report containing measured timings, active settings, native errors and scoped crash lines.

> [!NOTE]
> Timing-derived bandwidth pressure is identified separately from sampled hardware stall counters. A timing estimate is not the same thing as a direct hardware-counter measurement.

## Compatibility & limitations

MaliFlow is designed for a narrow graphics target. Do not assume that a device is compatible simply because it runs Android or supports Vulkan.

- The primary target is the **Arm Mali-G610 MC6** in the Infinix GT 20 Pro.
- Hardware validation checks the Vulkan device, Arm vendor identifier and OpenGL ES renderer. Uncertain or conflicting results keep the renderer on its native presentation path.
- Vulkan processing requires an eligible SDR FIFO swapchain and a host application that allows the external layer.
- DRM-protected surfaces bypass processing.
- Browser-owned compositors and hardware video overlays may bypass the app-controlled render path.
- GLES, libmpv and emulator support requires the relevant host integration.
- Multiplayer applications may restrict overlays or graphics layers through their anti-cheat policies. Follow each application's rules and use permitted test environments.
- Actual frame rate, latency, artifact visibility and stability depend on the source content, driver behavior and display timing.

MaliFlow does not promise a fixed multiplier, latency or performance improvement on every workload. Frame synthesis adds processing work and may introduce artifacts in difficult scenes.

## FAQ

<details>
<summary><strong>Does MaliFlow support Windows?</strong></summary>

No. MaliFlow is an Android-only graphics project. The README is formatted for comfortable viewing on both desktop and mobile screens, but there is no Windows application release described here.
</details>

<details>
<summary><strong>Does installing the APK automatically enable frame processing in every app?</strong></summary>

No. The companion app manages profiles and controls. The target application must expose a compatible render path, and Vulkan or GLES integration requirements still apply.
</details>

<details>
<summary><strong>Why does hardware validation keep the native presentation path?</strong></summary>

MaliFlow avoids forcing the processing path when device identification is missing, inconsistent or insufficient. Review the hardware status in the companion app.
</details>

<details>
<summary><strong>Why is a Vulkan application not being processed?</strong></summary>

The application may not permit external GPU layers, may use an ineligible swapchain or surface, or may present through a path that bypasses the layer. DRM-protected content is not processed.
</details>

<details>
<summary><strong>Why does a browser or video player behave differently?</strong></summary>

A browser-owned compositor or hardware video overlay can bypass the app-controlled render surface. WebView media hosting also requires access to an eligible surface.
</details>

<details>
<summary><strong>Where can I get the APK and Magisk module?</strong></summary>

Use the [Releases page](../../releases). Download both packages from the same release.
</details>

## Release automation

<details>
<summary><strong>Build and publishing workflow (maintainers)</strong></summary>

The repository's GitHub Actions workflow builds the Android companion and arm64 Magisk module from the prepared `maliflow.zip` source bundle. The workflow uses JDK 17, Android SDK 34, NDK r27c and Gradle 8.9.

The pipeline runs native tests, builds the release APK, packages the module, validates the candidate artifacts, signs the APK and publishes both release assets.

To configure a stable signing identity, add these GitHub Actions secrets:

- `MALIFLOW_KEYSTORE_BASE64`
- `MALIFLOW_STORE_PASSWORD`
- `MALIFLOW_KEY_ALIAS`
- `MALIFLOW_KEY_PASSWORD`

For an encrypted source bundle, configure `MALIFLOW_SOURCE_KEY` with the Base64-encoded 32-byte AES key.

A non-empty `CHANGELOG.md` inside the source bundle is used as the release body; otherwise, GitHub-generated release notes are used.

Keep private source material and signing credentials out of public commits and release artifacts.
</details>

## Credits & license

**Engineered by NML.**

© 2026 NML. All rights reserved.

MaliFlow Engine, its original shaders, trained coefficients and brand artwork are proprietary. Public releases distribute compiled binaries. Third-party components remain subject to their respective licenses.

---

<p align="center">
  <img src="docs/assets/app_icon.png" width="76" alt="MaliFlow app icon"><br>
  <strong>MaliFlow Engine</strong><br>
  <sub>Designed for motion. Engineered for Mali.</sub>
</p>
