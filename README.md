# Dashyear

Review Tesla Dashcam and Sentry Mode recordings on a map on your Mac or Linux PC. Your footage stays on your computer. The app uses the network for online maps and update checks.

[Download the latest release](https://github.com/Dashyear/Dashyear-Releases/releases/latest)

## macOS 14 or later

Install with Homebrew on Apple silicon or Intel.

```sh
brew trust --cask dashyear/dashyear/dashyear
brew install --cask dashyear/dashyear/dashyear
```

Update with `brew upgrade --cask dashyear`.

If you installed from Powerbeat, run `brew update`. Homebrew may list Dashyear under `Deleted Installed Casks` because the cask moved. Your app stays installed. If you see a trust warning, follow the [tap migration instructions](https://github.com/Dashyear/homebrew-dashyear#moving-from-powerbeat).

You can also download the universal DMG and drag Dashyear into Applications. Since 1.1.0, Dashyear has been signed with a Developer ID and notarized by Apple. The last version for macOS Ventura (13.3 or later) is [1.3.0](https://github.com/Dashyear/Dashyear-Releases/releases/tag/1.3.0).

Starting with 1.5.0, Dashyear uses fresh settings on macOS. Choose your TeslaCam folder again. Your previous settings and recordings stay in place.

## Linux

Choose the deb, rpm or AppImage package for your system. Dashyear requires WebKitGTK 4.1.

## Feedback

[Report an issue or suggest an improvement](https://github.com/Dashyear/Dashyear-Releases/issues).
