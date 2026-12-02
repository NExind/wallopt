<div align="center">
  <img src="assets/logo.png" alt="wallopt logo" width="120" />
  <h1>wallopt</h1>
  <p><strong>Ultra-lightweight native Windows 10 &amp; 11 live wallpaper engine</strong><br/>Built in native C++20, Direct3D 11 &amp; DirectComposition for <strong>Windows 10 &amp; 11 (ARM64 &amp; x64)</strong>.</p>
  <p>
    <a href="https://apps.microsoft.com/detail/9P9LF085SCTQ"><strong>wallopt on Microsoft Store ($0.99)</strong></a>
    &nbsp;•&nbsp;
    <a href="PRIVACY.md">Privacy Policy</a>
    &nbsp;•&nbsp;
    <a href="https://github.com/NExind/wallopt/issues">Support &amp; Issues</a>
  </p>
</div>

---

## Live Preview

<div align="center">
  <img src="assets/preview-desktop.jpg" alt="wallopt Live Desktop Layer & Runtime Footprint" width="860" />
  <br/><br/>
  <img src="assets/preview-library.jpg" alt="wallopt Library & One-Click 4K Optimizer" width="424" />
  &nbsp;
  <img src="assets/preview-settings.jpg" alt="wallopt Deep Pause & Power Rules" width="424" />
</div>

---

## Availability (`v0.1.0`)

`wallopt` is distributed **exclusively through the Microsoft Store** (**$0.99 USD**, currently completing Store certification & launch):

- **Microsoft Store Product ID**: [`9P9LF085SCTQ`](https://apps.microsoft.com/detail/9P9LF085SCTQ) (`ms-windows-store://pdp/?ProductId=9P9LF085SCTQ`, **$0.99 USD**)
- **Supported Architectures**: Native **ARM64** *(Snapdragon X Plus/Elite, Copilot+ PCs)* and **x64** *(Intel / AMD)* — automatically delivered by Microsoft Store
- **Supported OS**: **Windows 10** (version 2004 / build 19041+) and **Windows 11** Desktop

No standalone application installers are provided through GitHub. See [LICENSE](LICENSE).

---

## Why `wallopt`?

Many feature-rich wallpaper applications use multiple runtime components to support different wallpaper formats and interactive experiences. wallopt takes a different approach: a native, on-demand architecture that starts only the components required by the active wallpaper.

- **Static / Idle**: **`0.3 MiB` RAM, `0.00 MiB` GPU** (hands off directly to Windows desktop via `IDesktopWallpaper` and unloads all D3D11 contexts).
- **Video Wallpapers (Muted Default)**: Streams directly in hardware **NV12** via Windows Media Foundation (`IMFSourceReader` + `ID3D11VideoContext::VideoProcessorBlt`) — **`~3–7 MiB` Task Manager RAM** (`PrivateWorkingSet`), **`~79–90 MiB` GPU UMA** at 1080p, cleanly freeing the decoder after 5s of fullscreen pause (**Deep Pause** drops GPU to **`~18.7 MiB`** and Commit to **`~22.2 MiB`** while keeping the frozen wallpaper visible).
- **WebGL & Interactive Wallpapers**: Spawns Edge WebView2 **only** while a Web wallpaper is active, and terminates it completely (**`0 MiB` residue**) the moment you switch back to Video, GIF, Static, or Clear.
- **Zero Background UI Overhead**: Closing the Library & Settings window exits the UI process completely (**`0 MiB` UI RAM**), leaving only the tiny tray engine running.
- **One-Click Video Optimizer (`Opt`)**: Downscales oversized 4K/60 FPS videos into a cached display-matched (`<= 30 FPS`) copy without touching originals.

---

## Performance Comparison

### wallopt vs. Lively Wallpaper (v2.5.6.0)

Both applications were benchmarked on the same hardware under documented testing conditions. All figures represent measurements from our own testing and may vary depending on hardware, wallpaper configuration and system settings.

| Scenario | `wallopt` (`PrivWS` / `Commit` / `GPU`) | Lively Wallpaper (`PrivWS` / `Commit` / `GPU`) |
| :--- | :---: | :---: |
| **Idle (`0` Active Wallpapers)** | **`0.32` / `2.66` / `0.00 MiB`** | `137.47` / `189.52` / `110.48 MiB` |
| **Static Wallpaper (`img0.jpg`)** | **`0.32` / `2.66` / `0.00 MiB`** *(Windows `IDesktopWallpaper` handoff)* | `435.00` / `546.17` / `304.02 MiB` *(`mpv.exe`)* |
| **Animated GIF (`30 FPS` cap)** | **`5.26` / `25.91` / `6.64 MiB`** | `243.98` / `352.98` / `173.51 MiB` |
| **1080p MP4 Active (Muted)** | **`6.69` / `101.77` / `89.79 MiB`** *(or **`3.13 MiB`** `PrivWS` / **`79.29 MiB`** GPU via `Opt`)* | `361.92` / `519.46` / `297.85 MiB` |
| **1080p MP4 Paused (`> 5s` Deep Pause)** | **`1.09` / `22.17` / `18.72 MiB`** | `366.75` / `524.20` / `315.65 MiB` |
| **WebGL Shader (`jellyfish.html`)** | **`71.06` / `583.99` / `251.79 MiB`** *(Paused: **`30.39 MiB`** PrivWS)* | `802.08` / `947.47` / `416.67 MiB` *(Paused: `550.51 MiB` PrivWS)* |

### Test Environment, Workloads & Methodology

- **Test System**: Qualcomm Snapdragon X Plus (`X1P42100`), Adreno `X1-45` integrated GPU (unified UMA memory), `1920x1200` primary display, Windows 11 ARM64 (Build `26300`).
- **Baseline Application & Configuration**: Lively Wallpaper Microsoft Store Edition (`v2.5.6.0`, Store package `12030rocksdanister.LivelyWallpaper_20262.5.6.0_arm64__97hta09mmv6hy`) launched cleanly with an empty wallpaper layout and muted audio (`app --volume 0`), using its default Store configuration (`mpv.exe` with `VideoPlayerHwAccel: true` hardware acceleration for static, GIF, and video workloads; `Lively.Player.WebView2.exe` + `msedgewebview2.exe` for WebGL; `Lively.Watchdog.exe` resident).
- **Identical Test Workloads (`30 FPS` cap)**:
  - *Idle*: Clean start with `0` active wallpapers.
  - *Static*: Standard Windows wallpaper (`C:\Windows\Web\Wallpaper\Windows\img0.jpg`). Inside interactive desktop sessions, `wallopt` delegates static wallpapers via `IDesktopWallpaper` and unloads D3D11 engines back to idle memory.
  - *Animated GIF*: `588x331`, `12.5 FPS`, `60`-frame animated GIF (`1.38 MB` loop).
  - *1080p MP4*: `1920x1080` H.264, `30 FPS`, `~6.07 Mbps` (`11.97 MB`, muted) — sampled both active and paused (`app --play false` for Lively; `>5s` Deep Pause release for `wallopt`, plus 1-click cached `Opt` display-matched transcode).
  - *WebGL Shader*: *Medusae* soft-body jellyfish WebGL simulation (`jellyfish.html`, bundled with Lively), sampled active and paused/suspended.
- **Measurement Tool & Sampling**: Collected via `wallopt-bench`, enumerating complete descendant and named process trees (`CreateToolhelp32Snapshot`), sampling `PROCESS_MEMORY_COUNTERS_EX2::PrivateWorkingSetSize` (matching Windows Task Manager's *Memory* column) and `PrivateUsage` (`PrivateCommit`) via Windows `psapi`, and sampling per-PID `GPU Adapter Memory\Local Usage` via Windows PDH (`PdhGetFormattedCounterArrayW`). Each metric averages `500 ms` steady-state samples after a `2.5–3.0s` warmup window; during automated sweeps, `wallopt` ran its DirectComposition/WebView2 render pipeline in benchmark swap-chain mode (excluding Explorer shell overhead), while Lively ran via its Store AUMID.

> Lively Wallpaper is an independent third-party application. wallopt is not affiliated with, endorsed by, or associated with its developers. All trademarks belong to their respective owners.

---

## Supported Formats & Tips

- **Video**: `.mp4`, `.m4v`, `.mov`, `.webm`, `.mkv`, `.wmv`, `.avi` *(tip: click **`Opt`** on any high-res 4K/60 FPS card in Library to create a cached display-matched `<= 30 FPS` copy, and keep **`Muted: ON`** for lowest RAM/GPU).*
- **Animated Images**: `.gif`, animated `.webp`
- **Static Images**: `.png`, `.jpg`, `.jpeg`, `.bmp`, `.tif`, `.tiff`
- **Interactive Web / Shaders / URLs**: Built-in HLSL Shader Demo, `.html`, `LivelyInfo.json` Web wallpaper folders, `http(s)://` URLs (supports audio reactivity & mouse interaction)

## Privacy & Support

- **100% Local Execution**: Zero telemetry, analytics, accounts, or crash uploads — see [PRIVACY.md](PRIVACY.md) and [SECURITY.md](SECURITY.md).
- **Bug Reports & Feature Requests**: [Open an Issue](https://github.com/NExind/wallopt/issues).

---

Copyright © 2026 [Palugula Tharun Kumar](https://github.com/NExind). All rights reserved — see [LICENSE](LICENSE).
