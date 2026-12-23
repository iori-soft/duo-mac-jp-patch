# Build Environment Guide (Duo Mac)

[🇯🇵 日本語](./BUILD_GUIDE.md) | 🇺🇸 **English**

Prerequisites for building Duo Mac from source.

## 1. Mac side (`./build.sh`)
- Requires **Xcode Command Line Tools** (`swift`, `codesign`, etc.). Full Xcode is not required.
- If you only use Duo Mac from **Safari (Web browser)** on iPhone, this is all you need.
- If Go is installed, the built-in Tailscale helper (`Duo Mac Tailscale.app`) is also built automatically.

## 2. iPhone native app (`./tools/ios-app.sh`)
- Uses `xcodebuild` and the iOS SDK, so **full Xcode (free)** must be installed.
- **Once on first setup**, open Xcode and sign in with your Apple ID under `Settings → Accounts` (a free Personal Team works).
- After signing in once, you do not need to open Xcode again — running `./tools/ios-app.sh` from the terminal handles building and installing to your iPhone automatically.

## 3. Automatic build-time injection
`./tools/ios-app.sh` injects the following values as `xcodebuild` arguments without modifying `project.pbxproj`:
- `DUO_MAC_HOST` / `DUO_MAC_URL` / `DUO_TAILNET`: Automatically read from `~/Library/Application Support/Duo Mac/url.txt` (or `Tailscale status --json`).
- `DEVELOPMENT_TEAM`: Automatically read from your signed-in Xcode account (or the `DUO_TEAM` environment variable).
