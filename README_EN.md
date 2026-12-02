<p align="center">
  <img src="app/src/main/res/drawable-nodpi/ic_launcher_mark.png" width="112" alt="FlymeFreeform Icon" />
</p>

<h1 align="center">FlymeFreeform</h1>

<p align="center">
  <img src="https://img.shields.io/badge/ROM-ColorOS-00A862" alt="ColorOS" />
  <img src="https://img.shields.io/badge/minSdk-35-3DDC84?logo=android" alt="minSdk 35" />
  <img src="https://img.shields.io/badge/libxposed-API_102-4285F4" alt="libxposed API 102" />
</p>

<p align="center"><a href="README.md">简体中文</a> | <strong>English</strong></p>

> **ByteJuno Fork Notes**: Built on top of [Sillybomo/FlymeFreeform](https://github.com/Sillybomo/FlymeFreeform) (ColorOS 17 adaptation), porting [Yunnijian/FlymeFreeform@0405d81](https://github.com/Yunnijian/FlymeFreeform/commit/0405d81) ("claim corner gesture immediately on touch-down and replay tap if no menu item is selected") to prevent bottom-corner swipes from simultaneously triggering the system home/recents gesture and sending the active app to the background.
> Trade-off: system gestures inside the corner trigger zone are also suppressed, so keeping the trigger zone compact is recommended. APKs are built by this repository's GitHub Actions and signed with this repository's key — download from [**ByteJuno/FlymeFreeform Releases**](https://github.com/ByteJuno/FlymeFreeform/releases), and uninstall builds from other sources before installing.
> Also ports [Minessential's landscape / game-mode mistouch guard](https://github.com/Mangi-11/FlymeFreeform/pull/6) (commit `316d737`): once the corresponding "auto-pause" switch is turned off, enabling the guard prompts "Swipe again" on the first swipe and opens the menu only when you swipe the same side again within 2 seconds.
> New releases and build notifications from this fork are posted to the Telegram channel [@ByteJuno](https://t.me/ByteJuno).

> **Derivative Work Notice — Not Published by the Original Author.**
>
> Modified from [Mangi-11/FlymeFreeform](https://github.com/Mangi-11/FlymeFreeform), primarily adding **ColorOS 17 / Android 17 (SDK 37)** support and fixing several known issues.
> Copyright of the original project belongs to **Mangi-11**; as a derivative work, this repository is also licensed under **GPL-3.0**.
> Visit the upstream repository for the original version; see [Changes in This Derivative](#changes-in-this-derivative) below for details of the modifications.

Meizu Flyme's freeform window interaction makes summoning and dismissing floating windows effortless and fluid. A couple of quick swipes and taps are all it takes to handle quick tasks on the fly.

This Xposed module brings that lightweight, ready-when-you-need-it floating-window experience to ColorOS.

## Upstream Sillybomo 0.2.7 Notes

> This upstream fix (`6e64c34`) has been merged into `main`. For ByteJuno-signed builds, download from [ByteJuno/FlymeFreeform Releases](https://github.com/ByteJuno/FlymeFreeform/releases); see [Sillybomo v0.2.7](https://github.com/Sillybomo/FlymeFreeform/releases/tag/v0.2.7) for the upstream release.

Version `0.2.7` fixes system gesture bleed-through in the corner trigger zones after a ColorOS update: the newer ColorOS Launcher renamed its gesture entry class (`OplusBaseTouchInteractionService` → `TouchInteractionService`), causing legacy hooks to miss and stop suppressing system back/recents gestures in the trigger zone. This version resolves the entry class with a "legacy-first, new-class fallback" strategy so both older and newer launchers work while normal taps inside the corner area pass through cleanly.

Verified on hardware on `PLZ110` (OnePlus 15T), ColorOS 17 / Android 17: both left and right trigger zones open only the freeform radial menu without triggering system gestures, and regular taps inside the zone work normally. Other devices and OS builds have not been verified.

Verification: Launcher entry-class resolution unit tests, release build, and signing checks passed. See release notes for details.

## Preview

<p align="center">
  <img src="docs/images/preview.gif" width="360" alt="FlymeFreeform interaction preview" />
</p>

## Features

- **Quick Summon**: Swipe diagonally inward from either bottom corner to open a radial app menu; slide to an app and release to launch it in a freeform window.
- **Tap Outside to Close**: Single-tap or double-tap outside a freeform window to close it (can also be disabled).
- **Swipe Up to Mini Window**: Quickly swipe up on a freeform window's bottom handle to shrink it into a mini window.
- **App Management**: Pin up to 6 items on the outer ring and 5 on the inner ring with drag-to-reorder; access other apps and system tools via **More**.
- **Gesture Settings**: Independent toggles for left and right corners with customizable trigger area size.
- **Auto-Pause**: Automatically pauses corner triggers in landscape orientation or Game Mode and resumes afterward; each can be toggled independently.
- **Mistouch Guard**: Optional per-mode mistouch protection for landscape or Game Mode — the first valid swipe prompts "Swipe again", and swiping the same side again within 2 seconds opens the menu. Disabled by default and configurable when the matching Auto-Pause toggle is off.

*More features are under active development.*

## Changes in This Derivative

Based on upstream `dbbf0d5` (2026-09-10); modified on **2026-09-20** by **bomo**.
All OEM interfaces were verified directly against actual on-device APKs/JARs without guesswork; **ColorOS 16 compatibility paths remain unchanged**.

### Adaptations

- **ColorOS 17 / Android 17 (SDK 37) support**: Relocated four broken system hooks — corner input entry (`OplusBaseTouchInteractionService`), SystemUI application class (`application.impl.SystemUIApplicationImpl`), IME window field (`DisplayContent.mImeWindow`), and pointer-pilfering channel (`InputMonitorCompat` removed); expanded Smart Sidebar allowlist to `17.9.2 / 170009002`. Previously, partial hook failures on ColorOS 17 left both the radial menu and the "All Apps" panel unusable.
- **Tiered Smart Sidebar version checks**: The "All Apps" panel no longer demands an exact sidebar version match, allowing minor updates (e.g., `17.9.2` → `17.9.3`) to keep working, while true incompatibilities degrade gracefully during reflection with diagnostic codes instead of crashing.

### Fixes

- **Undersized radial menu icons & square icons looking "diamond-shaped" inside circular slots**: Upstream passed non-adaptive icons through unchanged, while ColorOS icon bitmaps carry ~7% transparent padding around the edges. Transparent padding is now cropped and icons are scaled uniformly to fill the frame.
- **Unresponsive top-left Close button in the "All Apps" panel**: ColorOS 17 renamed the button resource ID from `close` to `cancel`, causing lookups to fail and fall through to system logic. Rebound to the new ID so the panel closes properly.

### Optimizations

- **1:1 native frosted-glass rendering for the "All Apps" panel**: Replaced generic window blur with ColorOS's built-in `SidebarPlatformBlurHelper` (post-effect backdrop blur + AGSL dual-layer blending + material lighting) to match the stock panel's translucency and frostiness, falling back automatically to window blur if unavailable.
- **Tighter radial geometry**: Within the hard constraints of 7 items / 84° arc / 12° slot spacing, container radius is tightened by 2.5% and icon diameter increased by 8%, reaching 96% of the non-overlapping maximum.

## Design & Implementation

This module draws inspiration from Flyme's quick interaction model, recreating the radial menu's expansion animation and swipe-to-select feel while reusing ColorOS Smart Sidebar's "All Apps" panel for **More** and letting ColorOS's native freeform engine manage the windows themselves.

Transplanting an entire foreign UI creates visual and behavioral friction, and re-implementing a custom freeform manager adds steep maintenance costs across OS updates. Keeping Flyme's interaction polish atop ColorOS's native UI and windowing lets the feature feel right at home.

## Acknowledgements

- [Mangi-11/FlymeFreeform](https://github.com/Mangi-11/FlymeFreeform): Original project — thank you for open-sourcing the codebase and design.
- [Flyme](https://www.flyme.com/): Inspiration for the refined freeform window interaction.
- [libxposed API](https://github.com/libxposed/api): Modern Xposed API.
- [Miuix](https://github.com/compose-miuix-ui/miuix): UI component library.

## License

Licensed under GPL-3.0 — see [LICENSE](LICENSE) for details.

This repository is a derivative of [Mangi-11/FlymeFreeform](https://github.com/Mangi-11/FlymeFreeform) with modifications documented under [Changes in This Derivative](#changes-in-this-derivative). Original copyright remains with the original author; this derivative is likewise distributed under GPL-3.0.

> Disclaimer: Xposed / LSPosed modules modify low-level system behavior and carry risks of instability, app crashes, or bootloops. Ensure you have a recovery method ready before installing. Neither the maintainer nor the original author is liable for any damage resulting from use of this module.
> This module is completely free — resale or commercial use is strictly prohibited.
