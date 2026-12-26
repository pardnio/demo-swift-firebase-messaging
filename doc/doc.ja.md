# demo-swift-firebase-messaging - ドキュメント

最終更新：2026-12-26

> [README](./README.ja.md) に戻る

## 前提条件

- Xcode 14.3 以降（iOS 16.4 SDK）を入れた macOS
- iOS 16.4 以降の実機またはシミュレーター（QR コードの読み取りには実機のカメラが必要）
- 次の設定を済ませた Firebase プロジェクト:
  - Authentication でメール / パスワードによるログインを有効化
  - Realtime Database を有効化
- Firebase Console からダウンロードした `GoogleService-Info.plist`

## インストール

### ソースから

```bash
git clone https://github.com/pardnio/demo-swift-firebase-messaging.git
cd demo-swift-firebase-messaging
open firebase-messaging-ios.xcodeproj
```

Xcode は Swift Package Manager で `firebase-ios-sdk` を解決し（`10.9.0` に固定、要件は `>= 10.0.0`）、`FirebaseAuth`、`FirebaseAuthCombine-Community`、`FirebaseDatabase`、`FirebaseDatabaseSwift` をリンクします。

## 設定

### GoogleService-Info.plist

テストの前に Firebase の設定ファイルを手動で追加します。このファイルは `.gitignore` でバージョン管理から除外されています。

```bash
cp ~/Downloads/GoogleService-Info.plist firebase-messaging-ios/
```

続いて Xcode でファイルを `firebase-messaging-ios` ターゲットに追加します。起動時に `AppDelegate` が `FirebaseApp.configure()` を呼び出して読み込みます。

### Bundle Identifier

| 設定 | 既定値 | 説明 |
|---------|---------|-------------|
| `PRODUCT_BUNDLE_IDENTIFIER` | `Pardn-Ltd.firebase-messaging-ios` | Firebase の iOS アプリに登録した Bundle ID と一致させる |
| `IPHONEOS_DEPLOYMENT_TARGET` | `16.4` | 対応する iOS の最低バージョン |
| `NSCameraUsageDescription` | `開啟相機權限掃描QRCode` | スキャナーが表示するカメラ権限の文言 |

### Realtime Database のルール（例）

アプリの読み書きはすべてログイン後に行われるため、最低限のルールとして認証済みユーザーを要求します。このルールではログイン済みのユーザーなら誰でも全データを読み書きできるので、テスト用に限って使ってください:

```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
```

## 使い方

### 基本

Xcode で `firebase-messaging-ios` スキームと対象デバイスを選んで実行するか（`⌘R`）、コマンドラインでビルドします:

```bash
xcodebuild \
  -project firebase-messaging-ios.xcodeproj \
  -scheme firebase-messaging-ios \
  -destination 'generic/platform=iOS Simulator' \
  build || { echo "Build failed: check that GoogleService-Info.plist is added to the target"; exit 1; }
```

### 応用: 2 つのアカウントでメッセージを送り合う

1. 登録画面でアカウント A を作成します（アバター、名前、メール、パスワード）
2. 別の実機またはシミュレーターでアカウント B を登録します
3. アカウント A は「アカウント」タブの下部メニューから QR コードを開きます。アカウント B は「友だち」タブからスキャナーを開いて（実機）読み取り、プロフィール画面で A を友だちに追加します
4. 友だち一覧からチャットルームを開いてメッセージを送ると、双方のチャット一覧で最後のメッセージがリアルタイムに更新されます
5. チャットルームで会話をアーカイブすると、アーカイブ一覧に移ります。どちらかが新しいメッセージを送ると解除されます

### 画面

| ライト | ダーク |
|-------|------|
| ![login](../image/login-light.png) | ![login](../image/login-dark.png) |
| ![chat list](../image/chat-list-light.png) | ![chat list](../image/chat-list-dark.png) |
| ![chat](../image/chat-light.png) | ![chat](../image/chat-dark.png) |
| ![qrcode](../image/qrcode-light.png) | ![qrcode](../image/qrcode-dark.png) |

## 環境設定リファレンス

### 画面（ViewController）

| クラス | 役割 |
|-------|---------|
| `loginVC` | メール / パスワードでログイン。ログイン済みならホームへ進む |
| `signupVC` | アカウントを作成し、名前、アバター、登録時刻を `users/{uid}` に書き込む |
| `homeVC` | チャット、友だち、アカウント、このアプリについてのタブを切り替えるホーム。友だちとチャットの一覧を監視する |
| `chatVC` | 1 対 1 のチャットルーム。メッセージの監視と送信、会話のアーカイブを行う |
| `archieveVC` | アーカイブ済みチャットの一覧。行をタップすると解除する |
| `qrcodeVC` | `CIFilter.qrCodeGenerator()` で自分の UID を QR コードにする |
| `scannerVC` | `AVCaptureSession` で QR コードを読み取り、相手のプロフィールを開く |
| `userVC` | 他のユーザーのプロフィール。友だちの追加と削除を行う |
| `headSelectVC` | 同梱の Userpics からアバターを選んで更新する |
| `webVC` | アプリ内の Web ビュー（ライセンス、連絡先リンク） |

### 下部メニュー（`bottomV`）

| ボタン | 動作 |
|--------|--------|
| QR コード | `qrcodeVC` を開く |
| スキャナー | `scannerVC` を開く |
| アーカイブ | `archieveVC` を開く |
| ダークモード | `window.overrideUserInterfaceStyle` を切り替える（ライト ↔ ダーク） |
| ライセンス | `webVC` で LICENSE を開く |
| ログアウト | Firebase Auth からログアウトする |

### アカウント設定（`accountV`）

| 項目 | 操作 |
|------|-----------|
| 名前 | `users/{uid}/name` を更新 |
| アバター | `headSelectVC` を開き、`users/{uid}/head` を更新 |
| メール | `Auth.auth().currentUser?.updateEmail(to:)` |
| パスワード | `Auth.auth().currentUser?.updatePassword(to:)` |

### Realtime Database の構造

| パス | フィールド | 書き込むタイミング |
|------|--------|--------------|
| `users/{uid}` | `name`、`head`、`signup` | 登録時、名前またはアバターの更新時 |
| `friends/{uid}/{friendUid}` | `uid`、`head`、`name` | 友だちの追加時（削除時は `nil` を設定） |
| `chats/{uid}/{peerUid}/{timestamp}` | `content`、`from`、`to`、`read`、`upload` | メッセージの送信時。双方に 1 件ずつ |
| `chatbox/{uid}/{peerUid}` | `uid`、`head`、`name`、`last`、`updated`、`read`、`isArchieve` | メッセージの送信時、アーカイブ時、解除時 |

### PDExtension

`firebase-messaging-ios/PDExtension/` には [PDExtension Swift](https://github.com/pardnchiu/PDExtension-swift) のソースが同梱されており、UIKit コンポーネントにチェーン式の初期化と Auto Layout の拡張を加えます:

| ファイル | 内容 |
|------|----------|
| `index.swift` | 画面サイズの `vw`/`vh`、セーフエリアの `safeT`/`safeB`、チェーン式の設定 `_ { }` |
| `Autolayout.swift` | チェーン式の制約メソッド（例: `.Beq(B:_:)`） |
| `UIView.swift`、`UIStackView.swift` | `child([...])` によるサブビューの入れ子、Stack の設定 |
| `UIButton.swift`、`UILabel.swift`、`UITextField.swift`、`UITextView.swift` | テキスト、色、画像のチェーン式設定 |
| `UIColor.swift` | 初期化 `UIColor(rgb:)`、`UIColor(hex:)`、`UIColor(name:)`。共通色 `_white`/`_black`/`_gray`/`_darkGray` は `UIColor(name:)` でカラーアセットを読み込む（`loginVC.swift`） |

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
