# Changelog

All notable changes to **wallopt** will be documented in this file.

## [0.1.0] - 2026-12-02

### Added
- **Hybrid Native Video Engine**: Pull-on-demand `IMFSourceReader` (`D3D11VA` direct `NV12` -> `ID3D11VideoContext::VideoProcessorBlt` + BT.709 `Nv12QuadPS` HLSL fallback) for muted local video playback, with automatic live switching to `IMFMediaEngine` for unmuted audio or HTTP(S) streams.
- **Zero-Residue On-Demand WebView2 Engine**: Out-of-process `wallopt-web.exe` spawned strictly during Web/HTML/URL wallpapers with `--renderer-process-limit=1`, `TrySuspend()` pause, WASAPI loopback 128-bin FFT audio reactivity, conditional RawInput forwarding, and subprocess-tree working-set trimming.
- **Built-In Display-Capped Video Optimizer (`Opt` & `wallopt-cli library optimize`)**: Media Foundation hardware H.264 transcoder caching display-resolution-capped (`<= 30 FPS`) `.mp4` copies while leaving originals untouched.
- **Deep-Pause Video Release (`5s` default, configurable)**: Preserves `< 1 ms` instant resume for brief pauses, then unloads MF decoders and calls `IDXGIDevice3::Trim()` while keeping the frozen last frame visible in DirectComposition.
- **Zero-Residue Out-of-Process Management UI (`wallopt-ui.exe`)**: Pure Win32 + Direct2D software-rendered Library, Displays & Layout, and Performance & Rules interface that exits to `0 MiB` background RAM on close.
- **Packaging & Store Support**: Packaged MSIX `StartupTask` support and dual-architecture Windows 10 & 11 (ARM64 & x64) `.msixbundle` built for Microsoft Store distribution.
