# HUDder

A replacement for macOS's system volume/brightness HUD. Media keys pop up a themeable overlay instead of the built-in one, with support for external display brightness over DDC/CI, software dimming for displays that don't support DDC, and themes that can match your wallpaper.

HUDder lives in the menu bar — there's no Dock icon.

## Requirements

- macOS 14.0 or later

## Installation

1. Download the latest `HUDder-x.y.zip` from [Releases](../../releases), unzip it, and drag `HUDder.app` to `/Applications`.
2. **First launch:** this build is signed but not notarized (that requires a paid Apple Developer Program membership). macOS will refuse to open it with a normal double-click the first time. Right-click `HUDder.app` → **Open** → **Open** in the confirmation dialog. You only need to do this once per version. (Or: **System Settings → Privacy & Security**, scroll down, click **Open Anyway**.)
3. HUDder needs **Accessibility** permission to intercept media keys — grant it when prompted, or later via **System Settings → Privacy & Security → Accessibility**. Because this build isn't signed with a Developer ID, the grant is tied to this specific build; you may need to re-approve it after installing a future update.

## Building from source

Requires Xcode 15+ and [XcodeGen](https://github.com/yonaskolb/XcodeGen):

```bash
xcodegen generate
open HUDder.xcodeproj
```

## License

MIT — see [LICENSE](LICENSE).
