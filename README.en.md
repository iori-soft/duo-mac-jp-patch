# Duo Mac — Japanese Input (Romaji) & One-Handed Trackpad Optimization Patch

[🇯🇵 日本語](./README.md) | 🇺🇸 **English**

A custom patch for [Duo Mac](https://github.com/Fume-Finance/duo-mac) ([Website](https://duo-mac.vercel.app)) by Riccardo Conti that optimizes keyboard, trackpad, and multi-display operation for Japanese environments — adding `Eisu`/`Kana` and dedicated `Eisu` keys, plus one-handed trackpad zoom/pan/scroll gestures.

> Based on upstream Duo Mac (MIT License, Copyright (c) 2026 Riccardo Conti) commit `5968d64`. Contains no personal information, Apple Developer Team IDs, or Tailscale hostnames.

---

## Overview

Duo Mac consists of a **Mac-side helper (which also serves the Web UI)** and an **iPhone-side client**. On iPhone, it works **in a web browser (such as Safari) alone**, or as an **iPhone native app**. For details on features and differences between the two, please refer to the [official website](https://duo-mac.vercel.app) and the [upstream README](https://github.com/Fume-Finance/duo-mac#readme).

**All keyboard, trackpad, UI, and authentication enhancements are applied simply by replacing `web/` (the Web UI) on your Mac — no Xcode rebuild is required.**

---

## Key Changes

### 1. Japanese Input Keyboard Optimization
- **Reliable `英数/かな` two-way toggle**: Tracks the Mac's active input source name and sends `0x66` (Eisu) or `0x68` (Kana) directly, preventing cycling through extra input sources.
- **Dedicated `英数` key (row 2, far left)**: Always sends `0x66`, allowing double-tap conversion of mistyped Hiragana into alphanumeric text.
- **Japanese JIS keyboard-specific keys**: Adds `_` (`0x5E`) and `¥ |` (`0x5D`) so they can be typed directly just like on a JIS Mac keyboard.
- **Ergonomic arrow & dictation mic placement**: Places a 3-key-wide inverted-T arrow cluster (full-height left/right) at bottom-right and moves the dictation mic key to the left of `delete`.
- **QWERTY stagger margins**.
- **Top-row customization (configurable in Settings)**:
  - **Lock top row keys**: Keep the default top row (including Switch App `⌘Tab`) regardless of which Mac app is in front.
  - **Top row key count (10 / 12 keys)**: Switch between 10 and 12 total keys (always keeping `ESC` and `⚙︎` Settings).
  - **Two-row top bar**: Split the top bar into 2 rows of 8 keys (Row 1: `ESC` + 6 keys + `⚙︎`, Row 2: 8 keys).

### 2. Trackpad Enhancements (Left-Thumb 3-Zone, Interactive Pad & Zoom-Scaled Pointer)
- **Left-thumb 3-zone gestures (optional in Settings)**: Hold your left thumb on the left 1/3 of the trackpad while flicking the right 2/3 with your right thumb (you can lift and re-flick your right thumb repeatedly while keeping your left thumb down):
  - **Top-left (orange) + right vertical flick**: Zoom the displayed screen in / out.
  - **Bottom-left (green) + right drag**: Pan the zoomed viewport freely in any direction while keeping the Mac pointer fixed in place.
  - **Right half of left 1/3 (blue) + right flick**: Continuous mouse-wheel-style scrolling.
- **Interactive trackpad mode (optional in Settings)**: Touching the trackpad expands it upward over 30%–100% of the keyboard area (default 70%) to prevent accidental key taps, then shrinks back 0.2–5.0 s (default 1.0 s) after all fingers lift (orange/green zone height is also adjustable from `Normal` to `Full`, default 50%).
- **Zoom-scaled pointer precision**: Keeps normal pointer speed at 1.0× full view and automatically slows pointer movement proportionally when zoomed in.

### 3. Multi-Monitor Switching & Per-Display Zoom Memory
- **One-tap multi-monitor switching**: Cycle through multiple displays connected to your Mac with a single tap from the Display button on the keyboard top row or floating toolbar (can be toggled in Settings › Floating buttons).
- **Follow active app display (optional in Settings)**: Automatically switches Duo Mac to the display containing the newly activated app when switching tasks across monitors.
- **Per-display zoom & position memory**: Preserves each display's zoom scale and viewport position across display switches and reconnects.

### 4. Layout, UI & Authentication Improvements
- **Available across all layouts with per-layout memory**: Use the Kana layout in Laptop / Keyboard / Trackpad / Screen Only / Remote, with each layout remembering its own pad/keyboard mode (defaults: Laptop = KB+Pad, Keyboard = KB only).
- **Draggable split handle**: Drag the center bar between screen and deck to resize the split ratio live (double-tap to reset to automatic).
- **`Pad / Keyboard` ratio slider** in Settings.
- **Floating buttons sync**: Toggling buttons in Settings updates both the floating toolbar and the keyboard top row.
- **⌨︎ button toggle & improved Face ID auto-retry**.

### 5. Unlock Mac Lock Screen with iPhone Face ID
- **Passkey (Face ID) lock screen unlock**: While your Mac is locked, tap the "Unlock Mac with Face ID" button on your iPhone (or authenticate with Face ID on a fresh connection) to unlock the Mac's lock screen.
- **How to enable**: On your Mac, open `Duo Mac › Settings › Devices › Unlock this Mac with Face ID` and click **Set Up…** (click **Turn Off** to disable).

> This feature is optional. Using it requires storing your Mac's login password in that Mac's own keychain via the Mac Duo Mac app. Password data is never sent to your iPhone or anywhere external. Unless you register your password in Settings, the feature does nothing. Please use it only if you understand and accept the risk.

---

## How to Apply & Build

> **Note**: Keyboard, trackpad, manual multi-monitor switching, and UI improvements work with just the Mac `web/` update. To include active-app display auto-following and Face ID lock-screen unlock as well, simply run `./build.sh` in Step 3 and restart Duo Mac on your Mac (no iPhone app rebuild required).
> Step 4 (iOS native app rebuild) is recommended if you also want the portrait bottom-edge swipe adjustment (`WebViewController.swift`).

### 1. Clone upstream and do an initial build first (skip if Duo Mac is already installed)

```bash
git clone https://github.com/Fume-Finance/duo-mac.git
cd duo-mac

# Build & install the Mac helper (then launch Duo Mac.app to verify it works)
./build.sh

# Build & install the iPhone native app (not needed if using Safari only)
./tools/ios-app.sh
```

> Note: If `./tools/ios-app.sh` fails at the linking step by targeting an iOS Simulator instead of your physical iPhone, apply the patch first and run `./tools/ios-app.sh` in Step 4 (the patch includes the physical-device build fix).

### 2. Apply the Japanese keyboard & gesture patch

```bash
cd duo-mac

# Download the patch
curl -sLO https://raw.githubusercontent.com/iori-soft/duo-mac-jp-patch/main/duomac-jp-custom.patch

# Dry-run check
git apply --check duomac-jp-custom.patch

# Apply the patch
git apply duomac-jp-custom.patch
```

### 3. Build & deploy on your Mac (no iPhone app rebuild needed)

All you need to run is:

```bash
./build.sh
```

(Do **not** pass `--app`, or macOS will ask you to re-allow permissions.) Afterwards, **quit and reopen Duo Mac on your Mac**, then force-quit and reopen Duo Mac on your iPhone.

> Tip: If you only want to update the Web UI without Face ID lock-screen unlock, you can sync `web/` directly (backup is optional):
>
> ```bash
> # Back up existing web/ (optional)
> cp -a "$HOME/Library/Application Support/Duo Mac/web" "$HOME/Library/Application Support/Duo Mac/web.bak"
>
> # Deploy patched web/
> rsync -a --delete ./web/ "$HOME/Library/Application Support/Duo Mac/web/"
> ```

### 4. (Recommended) Rebuild & install the iOS native app

To also apply the portrait bottom-edge swipe improvement (`ios/DuoMac/WebViewController.swift`), run the bundled script while Duo Mac and Tailscale are running on your Mac:

```bash
# Tailscale host and Xcode Apple ID (Team) are auto-detected
./tools/ios-app.sh
```

> Note: `tools/ios-app.sh` automatically reads `~/Library/Application Support/Duo Mac/url.txt` (or `Tailscale status --json`) and your Xcode account to inject `DEVELOPMENT_TEAM`, `DUO_MAC_HOST`, `DUO_MAC_URL`, and `DUO_TAILNET` as build arguments. You do not need to edit `project.pbxproj`.

---

## Reverting

```bash
# Revert git working tree
git checkout -- .

# Restore web/ backup (if created)
rsync -a --delete "$HOME/Library/Application Support/Duo Mac/web.bak/" "$HOME/Library/Application Support/Duo Mac/web/"
```

---

## License

MIT License (follows the upstream [LICENSE](./LICENSE)).
