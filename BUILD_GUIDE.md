# ビルド環境ガイド（Duo Mac）

🇯🇵 **日本語** | [🇺🇸 English](./BUILD_GUIDE.en.md)

Duo Mac をソースからビルドする際に必要な環境の目安です。

## 1. Mac 側（`./build.sh`）
- **Xcode Command Line Tools**（`swift`・`codesign` など）が入っていればビルドできます。Xcode 本体は不要です。
- iPhone を **Safari（Web ブラウザ）のみ** で使う場合は、これだけで完結します。
- Go がインストールされていれば、内蔵 Tailscale（`Duo Mac Tailscale.app`）も自動でビルドされます。

## 2. iPhone ネイティブアプリ側（`./tools/ios-app.sh`）
- `xcodebuild` と iOS SDK を使うため、**Xcode 本体（無料）のインストール** が必要です。
- **初回に 1 回だけ** Xcode を開き、`Settings → Accounts` で自分の Apple ID にサインインしてください（無料の Personal Team で動作します）。
- 一度サインインしてしまえば、以降は Xcode を開かずにターミナルから `./tools/ios-app.sh` を実行するだけで、自動ビルド＆iPhone 転送が行われます。

## 3. ビルド時の自動注入について
`./tools/ios-app.sh` は、`project.pbxproj` を書き換えずに以下の値を自動取得してビルド引数として渡します：
- `DUO_MAC_HOST` / `DUO_MAC_URL` / `DUO_TAILNET`: `~/Library/Application Support/Duo Mac/url.txt`（または `Tailscale status --json`）から自動取得
- `DEVELOPMENT_TEAM`: Xcode のサインイン済みアカウント（または環境変数 `DUO_TEAM`）から自動取得
