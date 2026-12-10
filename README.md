<p align="center">
  <img src="docs/assets/banner.png" width="840" alt="MaliFlow Engine by NML">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Target_GPU-Arm_Mali--G610_MC6-1677bd?style=flat-square" alt="Target GPU: ARM Mali-G610 MC6">
  <img src="https://img.shields.io/badge/Device-Infinix_GT_20_Pro-35363a?style=flat-square" alt="Device: Infinix GT 20 Pro">
  <img src="https://img.shields.io/badge/Graphics_API-Vulkan_1.3_%26_OpenGL_ES_3.2-217ca3?style=flat-square" alt="Graphics API: Vulkan 1.3 and OpenGL ES 3.2">
  <img src="https://img.shields.io/badge/Kernel-Linux_6.12-35363a?style=flat-square" alt="Kernel: Linux 6.12">
  <img src="https://img.shields.io/badge/License-Proprietary_Closed--Source-54545c?style=flat-square" alt="License: Proprietary Closed-Source">
  <img src="https://img.shields.io/badge/Credit-Engineered_by_NML-604db8?style=flat-square" alt="Credit: Engineered by NML">
</p>

# MaliFlow Engine

MaliFlow is a proprietary Android graphics suite engineered by **NML** exclusively for the **Arm Mali-G610 MC6**. Its target handset is the Infinix GT 20 Pro with the Dimensity 8200 Ultimate, XOS 16, Linux 6.12 and Vulkan 1.3. The engine synthesizes up to five intermediate images between rendered frames and sharpens the result for the display. Its design targets near-native motion clarity, especially where a moving silhouette crosses a HUD or an anime sequence cuts to a new shot.

At startup, MaliFlow checks the Vulkan device, Arm vendor ID and OpenGL ES renderer. It verifies six shader cores through the Arm Vulkan property when exposed, or an explicit native renderer core count. Missing or contradictory evidence leaves the renderer on its native presentation path. The companion shows the reason.

## Core graphics architecture

<img align="right" src="docs/assets/chip_emblem.png" width="165" alt="MaliFlow glowing microchip emblem">

| Stage | What it does |
| --- | --- |
| **Predictive optical flow** | Four RG16F pyramid levels drive forward and backward matching with normalized cross-correlation and Census comparisons. Three distinct frames provide the velocity change used to bend a trajectory while preserving its endpoints. |
| **Visibility & HUD protection** | Forward/backward disagreement identifies unreliable paths. Edge-aware selection favors a visible source. A three-frame color and motion check locks persistent HUD pixels and subtitles to screen space. |
| **Scene cuts & animation cadence** | Downsampled luma and chroma histograms, color differences and edge changes detect hard transitions. A cut resets motion history and presents the new scene. Repeated drawings can share a measured motion interval for animation on twos or threes. |
| **Spatial & neural upscaling** | Directional Lanczos-like reconstruction, anti-ringing and debanding preserve high-contrast lines. An original, four-channel residual CNN in the style of Anime4K sharpens luma. Its compact INT8 weights feed FP16 arithmetic on capable Valhall drivers. |
| **Presentation & pacing** | The x2–x6 modes synthesize fractional timesteps. GPU time and input cadence govern search radius and effective multiplier. Deeper interpolation trades latency for smoother motion. |

The Vulkan layer, `VK_LAYER_NML_MaliFlow`, processes eligible SDR FIFO swapchains and acquires a separate image for each extra present. The GLES wrapper shares images with Vulkan through `EGLImageKHR` and `AHardwareBuffer`, keeping pixels off the CPU. A host-provided lower-resolution color framebuffer enables actual spatial enlargement. Equal-resolution presentation uses the same filter for sharpening.

Android test applications select the layer through the Android GPU debug-layer loader. The module also includes an implicit-layer manifest for loaders that support manifests. GLES, libmpv and emulator integrations can call the companion wrapper at their final swap. A WebView media host needs access to an eligible app-controlled render surface. A browser-owned compositor or hardware video overlay can bypass that path.

## Companion app & floating sidebar

<img align="right" src="docs/assets/app_icon.png" width="118" alt="MaliFlow glass MF app icon">

The companion uses frosted panels, segmented controls and an OLED dark appearance. Choose a profile for each app, then adjust precision, multiplier, de-ghosting, HUD sensitivity, sharpness, predictive motion, scene-cut sensitivity, anime cadence and the frame-drop guard. The edge pill opens a compact control panel when a selected app is in the foreground.

**Diagnostics & Profiler** groups Vulkan timestamps into pyramid, flow, visibility masks and synthesis/upscaling. The sheet reports submitted presentation rate, GPU clock, load and temperature where the driver exposes them. **Copy AI Debug & Optimization Report** copies measured timings, active settings, native errors and scoped crash lines as Markdown. Frequent cut or HUD changes are indications to inspect a clip. Bandwidth pressure inferred from timings is labeled separately from sampled hardware stall counters.

## Installation

1. Download **MaliFlow.apk** and **MaliFlow-Magisk-arm64.zip** from this repository’s **Releases** tab. [View releases](../../releases)
2. Install the APK and flash the matching ZIP in **Magisk → Modules → Install from storage**. Reboot. The module also supplies the same companion APK and native libraries systemlessly.
3. Open MaliFlow and check the hardware status. Select a test application, enable its profile and grant Magisk access to publish the settings. For the sidebar, grant **Display over other apps** and **Usage access**, then start it from the companion.
4. For a Vulkan test build that permits external GPU layers, select its package with the command below and restart that app. Android selects one debug-layer target at a time. For GLES, link the wrapper into the host and call `mfEglSwapBuffers` or `mfEglSwapFramebuffer` at presentation.

   ```sh
   adb shell su -c '/data/adb/modules/maliflow/target.sh enable com.example.benchmark'
   ```

   Restore the preceding Android loader selection with the following command.

   ```sh
   adb shell su -c '/data/adb/modules/maliflow/target.sh disable'
   ```

Use unprotected SDR content and applications that permit graphics layers. DRM-protected surfaces bypass processing. Multiplayer anti-cheat systems can restrict overlays or graphics layers. Observe the title’s rules and use a permitted test build. Actual frame rate, artifact visibility and latency depend on the source, driver and display timing.

<details>
<summary><strong>Release automation for maintainers</strong></summary>

Push a prepared **maliflow.zip** to `main`, or dispatch the workflow while the archive is on that branch. The build uses JDK 17, SDK 34, NDK r27c and the three public brand images. It publishes an R8-optimized APK and a flashable module with the same signed APK. A `CHANGELOG.md` inside the archive supplies the release body. Otherwise GitHub generates the notes.

Configure `MALIFLOW_KEYSTORE_BASE64`, `MALIFLOW_STORE_PASSWORD`, `MALIFLOW_KEY_ALIAS` and `MALIFLOW_KEY_PASSWORD` as Actions secrets for a stable signing identity. For the encrypted source bundle produced by the private checkout, set `MALIFLOW_SOURCE_KEY` to its Base64-encoded 32-byte key. Allow the publishing job to write repository contents and force-update `main`.

The release tag points to a parentless commit containing this README, the workflow and the three images. After publication, a force-with-lease moves `main` to that same commit if its tip still matches the triggering upload. Keep the authoring checkout private and upload the encrypted bundle. Removing a public Git reference cannot recall downloaded archives, forks, other refs or cached Git objects.

</details>

## Credits & proprietary notice

**Engineered by NML.** © 2026 NML. All rights reserved. MaliFlow Engine, its original shaders, trained coefficients and brand artwork are proprietary. Public releases distribute compiled binaries. Third-party components remain subject to their respective licenses.
