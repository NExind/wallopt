# Privacy Policy — wallopt

**Effective Date:** December 2, 2026  
**Publisher:** Palugula Tharun Kumar  
**Repository & Support:** https://github.com/NExind/wallopt

## 1. Overview

`wallopt` is a native Windows desktop live wallpaper engine designed to run completely locally on your device. **We do not collect, store, sell, or transmit your personal information.**

## 2. Data We Do Not Collect

`wallopt` contains:
- No user accounts or sign-in tracking
- No telemetry, usage analytics, or ad identifiers
- No crash-dump uploads or background phone-home requests

## 3. Local Files & Settings

`wallopt` stores configuration settings (`config.json`), cached optimized wallpaper files, and thumbnails locally on your PC under Windows per-user application data directories (`%LOCALAPPDATA%\Wallopt` and packaged app local state). Original media files you import remain strictly under your control and never leave your machine.

## 4. Network Capability (`internetClient`) & Web Wallpapers

`wallopt` declares Windows network access (`internetClient`) solely so you can optionally load user-specified web/HTML URLs as live wallpapers inside an isolated Microsoft Edge WebView2 surface (`wallopt-web.exe`) with popups and file downloads disabled.

- `wallopt` never makes background requests unless you explicitly configure a remote Web/URL wallpaper or manually click external documentation/support links.
- Any remote website you choose to load as a wallpaper is governed by that third-party site's own privacy policy.

## 5. Desktop Integration (`runFullTrust`)

`wallopt` requires Windows `runFullTrust` desktop capability strictly to host hardware-accelerated DirectComposition / Direct3D 11 wallpaper layers behind Windows desktop icons (`Progman`/`WorkerW`), run the lightweight background tray daemon (`wallopt-core.exe`), and communicate locally with its companion control window (`wallopt-ui.exe`).

## 6. Contact

For privacy or support questions, please open an issue at https://github.com/NExind/wallopt/issues.
