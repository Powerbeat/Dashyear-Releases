# Dashyear

Review Tesla Dashcam and Sentry Mode footage on a map, locally on your Mac or Linux PC. Footage never leaves the machine: no account, no telemetry, no uploads. Only map tiles use the network.

This repository hosts the installers. Download them from [Releases](https://github.com/Powerbeat/Dashyear-Releases/releases/latest).

## Install

**macOS 13.3+ with [Homebrew](https://brew.sh)** (recommended):

```bash
brew install --cask powerbeat/powerbeat/dashyear
```

Update with `brew upgrade --cask dashyear`.

**macOS, direct download:** `Dashyear_<version>_universal.dmg` (Apple silicon and Intel).

**Linux (WebKitGTK 4.1):** `.deb`, `.rpm` or `.AppImage`.

Windows is not supported for now.

## First launch on macOS

Version 1.0.0 is not yet notarized by Apple; notarization comes in 1.1.0. Homebrew installs open normally. If you installed from the DMG, macOS blocks the first launch: open **System Settings > Privacy & Security**, scroll to Security and click **Open Anyway** for Dashyear. You only need to do this once.

## Feedback

Report problems and ideas in [Issues](https://github.com/Powerbeat/Dashyear-Releases/issues).
