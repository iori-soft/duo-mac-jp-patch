# Duo Mac — 日本語入力（ローマ字入力）・片手トラックパッド最適化パッチ

🇯🇵 **日本語** | [🇺🇸 English](./README.en.md)

Riccardo Conti さん作、[Duo Mac](https://github.com/Fume-Finance/duo-mac)（[Website](https://duo-mac.vercel.app)）のキーボード・トラックパッド・マルチディスプレイ操作を、英数・かなキーと専用英数キーの追加、トラックパッド操作での画面拡大・縮小機能などを含めて日本語環境向けに最適化するカスタムパッチです。

> 本パッチは本家 Duo Mac（MIT License, Copyright (c) 2026 Riccardo Conti）のコミット `5968d64` をベースに作成しています。個人情報・開発者 Team ID・Tailscale ホスト名などの環境固有値は一切含まれていません。

---

## 特徴

Duo Mac は **Mac 側で動く部分（ヘルパー／Web UI 配信）** と **iPhone 側で動く部分** に分かれており、iPhone 側は **Web ブラウザ（Safari など）のみ** でも、**iPhone ネイティブアプリ** でも動作可能です。両者の機能の違いやできることの詳細については、本家の [公式ウェブサイト](https://duo-mac.vercel.app) および [本家 README](https://github.com/Fume-Finance/duo-mac#readme) を参照してください。

**キーボード・トラックパッド・UI・認証まわりの機能は、すべて Mac 側の `web/`（Web UI）の差し替えだけで完了し、Xcode 再ビルドは不要です。**

---

## 主な変更点

### 1. 日本語入力向けキーボード最適化
- **`英数/かな` 2択トグル**: Mac から届く入力ソース名を見て `0x66`（英数）/ `0x68`（かな）を直接送信（複数入力ソースの巡回を防止）
- **専用 `英数` キー（2段目左端）**: 常に `0x66` を送信するため、かな入力中に2回押しで英字変換が可能
- **JIS日本語キーボード固有キー対応**: `_`（`0x5E`）・`¥ |`（`0x5D`）を配置し、JIS キーボードの Mac と同じく直接入力可能
- **矢印キー（左右フルサイズ）・マイクキーを使いやすい位置に配置**: 最下段右に3キー幅の逆T字矢印、`delete` 左に音声入力マイクを配置
- **QWERTY スタッガード余白**

### 2. トラックパッド「左親指 3ゾーン」操作（設定でオン／オフ可）
左親指でパッド左 1/3 を押さえたまま、右親指で右 2/3 を何度も弾いて操作できます（右親指を離しても左親指を押さえている間は連続操作可能）：
- **左上（オレンジ）＋ 右上下**: 表示画面の拡大・縮小
- **左下（緑）＋ 右上下左右**: マウスポインタを固定したまま拡大中の表示エリアを自由移動
- **左 1/3 の右半分（青）＋ 右上下左右**: ホイールマウス風の連続スクロール

### 3. 複数モニター（マルチディスプレイ）切り替え・ズーム記憶
- **ワンタップ複数モニター切り替え**: キーボード1段目・フローティングバーのディスプレイボタンから、Mac に接続された複数ディスプレイをワンタップで順次切り替え可能（設定の Floating buttons で表示オン／オフ可）
- **ディスプレイ別ズーム記憶**: マルチディスプレイ切替や再接続時も、各ディスプレイごとの拡大倍率と表示位置を保持

### 4. iPhone の Face ID で Mac のロック画面を解除（任意・オプトイン）
- **Passkey（Face ID）によるロック解除**: Mac がロック中のとき、iPhone の「Unlock Mac with Face ID」ボタン（または新規接続時の Face ID 認証）で Mac のロック画面を解除可能
- **安全設計**: Mac がロック中だけ 1 回限りの乱数チャレンジを発行し、iPhone の Secure Enclave 署名を検証した場合のみ動作（PIN・自動再接続では動作せず、1文字ごとにロック画面表示を確認、3回連続失敗で自動停止）
- **設定方法**: Mac のメニューバー `Duo Mac › Settings › Devices › Unlock this Mac with Face ID` の「Set Up…」で有効化（オフに戻すときは「Turn Off」）

> この機能は任意です。使う場合、Mac のログインパスワードをその Mac のキーチェーンに保存します。iPhone や外部には送信しません。「Set Up…」で登録しない限り、何も保存されず、動作もしません。
> ※ 再起動直後やログアウト後のログイン画面では Duo Mac が起動前のため使用できません。Mac 側ヘルパーを再ビルドした場合や Mac のパスワードを変更した場合は「Set Up Again…」が必要です。

### 5. レイアウト・UI・認証の改善
- **全レイアウト対応 & レイアウト別設定記憶**: Laptop / Keyboard / Trackpad / Screen Only / Remote のすべてで「かな」配列を使え、パッドあり／なし設定をレイアウトごとに記憶（Laptop はデフォルト「KB＋Pad」、Keyboard はデフォルト「KBのみ」）
- **境界ドラッグで比率調整**: 画面とキーボード／パッドの境界中央バーを上下ドラッグして比率変更（ダブルタップで自動リセット）
- **`Pad / Keyboard` 割合スライダー**を設定メニューに追加
- **Floating buttons 連動**: 設定のオン／オフをキーボード1段目とフローティングバーに反映
- **⌨︎ ボタンのトグル開閉 & Face ID 自動認証のリトライ改善**

---

## 適用・ビルド手順

> **ポイント**: キーボード・トラックパッド・複数モニター切り替え・UI の改善は Mac 側の `web/` 差し替えだけで動作します。Face ID による Mac ロック解除も含めてすべて反映する場合は、手順 3 の `./build.sh` を実行して Mac の Duo Mac を再起動してください（iPhone アプリの再ビルドは不要）。
> iOS 側のビルド（手順 4）は、縦持ち時の下端スワイプ改善（`WebViewController.swift`）も入れたい場合におすすめです。

### 1. 本家リポジトリをクローンして、まず一度ビルドしてみる（導入済みの場合はスキップ可）

```bash
git clone https://github.com/Fume-Finance/duo-mac.git
cd duo-mac

# Mac 側のビルド＆インストール（完了後、Duo Mac.app を起動して動作確認）
./build.sh

# iPhone ネイティブアプリのビルド（Safari のみで使う場合は不要）
./tools/ios-app.sh
```

> ※ iPhone ネイティブアプリのビルド（`./tools/ios-app.sh`）で、最後にシミュレータ向けにリンクしようとしてエラーになる場合は、実機向けビルド修正を含むパッチ適用後（手順 4）にこのアプリのビルドを実行してください。

### 2. 日本語キーボード対応パッチを当てる

```bash
cd duo-mac

# パッチを取得
curl -sLO https://raw.githubusercontent.com/iori-soft/duo-mac-jp-patch/main/duomac-jp-custom.patch

# パッチが問題なく当たるか事前確認
git apply --check duomac-jp-custom.patch

# パッチを適用
git apply duomac-jp-custom.patch
```

### 3. Mac 側へ反映する（これで iPhone アプリ再ビルド不要で完了）

実行するのは

```bash
./build.sh
```

のみです（`--app` は付けないでください。付けると macOS の権限許可がやり直しになります）。完了後、**Mac の Duo Mac を一度終了して開き直し**、iPhone 側の Duo Mac アプリも一度終了して開き直せば完了です。

> 補足: Face ID ロック解除を使わず Web UI の変更だけを即時反映したい場合は、以下のコマンドでも反映できます（バックアップは任意）。
>
> ```bash
> # 既存の web/ をバックアップ（任意）
> cp -a "$HOME/Library/Application Support/Duo Mac/web" "$HOME/Library/Application Support/Duo Mac/web.bak"
>
> # パッチ適用済みの web/ を反映
> rsync -a --delete ./web/ "$HOME/Library/Application Support/Duo Mac/web/"
> ```

### 4. （おすすめ）iOS アプリ側もビルド・インストールする場合

縦持ち時の下端スワイプ改善（`ios/DuoMac/WebViewController.swift`）も反映したい場合は、Mac で Duo Mac と Tailscale を起動した状態で付属スクリプトを実行してください。

```bash
# Tailscale ホスト名と Xcode の Apple ID (Team) は自動取得されます
./tools/ios-app.sh
```

> 補足: `tools/ios-app.sh` は `~/Library/Application Support/Duo Mac/url.txt`（または `Tailscale status --json`）と Xcode のサインイン情報から `DEVELOPMENT_TEAM` / `DUO_MAC_HOST` / `DUO_MAC_URL` / `DUO_TAILNET` を自動取得し、ビルド引数として注入します。`project.pbxproj` を手で書き換える必要はありません。

---

## 元に戻す方法

```bash
# リポジトリの変更を元に戻す
git checkout -- .

# Web 配信先をバックアップから戻す場合
rsync -a --delete "$HOME/Library/Application Support/Duo Mac/web.bak/" "$HOME/Library/Application Support/Duo Mac/web/"
```

---

## License

MIT License（元プロジェクトの [LICENSE](./LICENSE) に準拠します）
