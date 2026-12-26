# demo-swift-firebase-messaging - 技術文件

最後更新：2026-12-26

> 返回 [README](./README.zh.md)

## 前置需求

- macOS 搭配 Xcode 14.3 以上（需 iOS 16.4 SDK）
- iOS 16.4 以上的實機或模擬器（QR Code 掃描需實機相機）
- Firebase 專案，已啟用：
  - Authentication 的 Email／Password 登入
  - Realtime Database
- 從 Firebase Console 下載的 `GoogleService-Info.plist`

## 安裝

### 從原始碼

```bash
git clone https://github.com/pardnio/demo-swift-firebase-messaging.git
cd demo-swift-firebase-messaging
open firebase-messaging-ios.xcodeproj
```

Xcode 開啟後會透過 Swift Package Manager 自動解析 `firebase-ios-sdk`（鎖定 `10.9.0`，需求 `>= 10.0.0`），使用的產品為 `FirebaseAuth`、`FirebaseAuthCombine-Community`、`FirebaseDatabase`、`FirebaseDatabaseSwift`。

## 設定

### GoogleService-Info.plist

開始測試前必須手動加入 Firebase 設定檔；此檔已列入 `.gitignore`，不會進版控。

```bash
cp ~/Downloads/GoogleService-Info.plist firebase-messaging-ios/
```

放入後在 Xcode 將檔案加入 `firebase-messaging-ios` target。`AppDelegate` 於啟動時呼叫 `FirebaseApp.configure()` 讀取此檔。

### Bundle Identifier

| 設定 | 預設值 | 說明 |
|------|--------|------|
| `PRODUCT_BUNDLE_IDENTIFIER` | `Pardn-Ltd.firebase-messaging-ios` | 需與 Firebase iOS App 註冊的 Bundle ID 一致 |
| `IPHONEOS_DEPLOYMENT_TARGET` | `16.4` | 最低支援 iOS 版本 |
| `NSCameraUsageDescription` | `開啟相機權限掃描QRCode` | 掃描器所需的相機權限說明 |

### Realtime Database 規則（範例）

App 所有讀寫皆在登入後進行，最低限度可要求已驗證身分。此規則讓任何已登入的使用者讀寫全部資料，僅供測試使用：

```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
```

## 使用方式

### 基礎

在 Xcode 選擇 `firebase-messaging-ios` scheme 與目標裝置後執行（`⌘R`），或以命令列建置：

```bash
xcodebuild \
  -project firebase-messaging-ios.xcodeproj \
  -scheme firebase-messaging-ios \
  -destination 'generic/platform=iOS Simulator' \
  build || { echo "建置失敗：確認 GoogleService-Info.plist 已加入 target"; exit 1; }
```

### 進階：兩個帳號互傳訊息

1. 在註冊頁建立帳號 A（頭像、名稱、Email 與密碼）
2. 在另一台裝置或模擬器註冊帳號 B
3. 帳號 A 在帳戶分頁的底部選單開啟 QR Code；帳號 B 在好友分頁開啟掃描器掃描（需實機），在個人頁加為好友
4. 從好友列表進入聊天室傳送訊息，雙方的對話列表即時更新最後訊息
5. 在聊天室將對話封存，對話移至封存列表；任一方再傳訊息時自動解除封存

### 畫面

| 淺色 | 深色 |
|------|------|
| ![login](../image/login-light.png) | ![login](../image/login-dark.png) |
| ![chat list](../image/chat-list-light.png) | ![chat list](../image/chat-list-dark.png) |
| ![chat](../image/chat-light.png) | ![chat](../image/chat-dark.png) |
| ![qrcode](../image/qrcode-light.png) | ![qrcode](../image/qrcode-dark.png) |

## 偏好設定參考

### 畫面（ViewController）

| 類別 | 用途 |
|------|------|
| `loginVC` | Email／密碼登入，已登入時直接進入首頁 |
| `signupVC` | 註冊帳號並寫入 `users/{uid}` 的名稱、頭像與註冊時間 |
| `homeVC` | 首頁容器，切換對話、好友、帳號、說明分頁，並監聽好友與對話列表 |
| `chatVC` | 一對一聊天室，監聽訊息、傳送訊息、封存對話 |
| `archieveVC` | 封存對話列表，點選即解除封存 |
| `qrcodeVC` | 以 `CIFilter.qrCodeGenerator()` 產生自己 UID 的 QR Code |
| `scannerVC` | 以 `AVCaptureSession` 掃描 QR Code 並開啟對方個人頁 |
| `userVC` | 他人個人頁，加入或移除好友 |
| `headSelectVC` | 從內建 Userpics 頭像中挑選並更新 |
| `webVC` | 內嵌網頁（授權、聯絡連結） |

### 底部選單（`bottomV`）

| 按鈕 | 動作 |
|------|------|
| QR Code | 開啟 `qrcodeVC` |
| 掃描 | 開啟 `scannerVC` |
| 封存 | 開啟 `archieveVC` |
| 深色模式 | 切換 `window.overrideUserInterfaceStyle`（淺色 ↔ 深色） |
| 授權 | 以 `webVC` 開啟 LICENSE |
| 登出 | 登出 Firebase Auth |

### 帳號設定（`accountV`）

| 項目 | 對應操作 |
|------|----------|
| 名稱 | 更新 `users/{uid}/name` |
| 頭像 | 開啟 `headSelectVC`，更新 `users/{uid}/head` |
| Email | `Auth.auth().currentUser?.updateEmail(to:)` |
| 密碼 | `Auth.auth().currentUser?.updatePassword(to:)` |

### Realtime Database 結構

| 路徑 | 欄位 | 寫入時機 |
|------|------|----------|
| `users/{uid}` | `name`、`head`、`signup` | 註冊、更新名稱或頭像 |
| `friends/{uid}/{friendUid}` | `uid`、`head`、`name` | 加好友（移除時設為 `nil`） |
| `chats/{uid}/{peerUid}/{timestamp}` | `content`、`from`、`to`、`read`、`upload` | 傳送訊息，雙方各寫一份 |
| `chatbox/{uid}/{peerUid}` | `uid`、`head`、`name`、`last`、`updated`、`read`、`isArchieve` | 傳送訊息、封存或解除封存 |

### PDExtension

`firebase-messaging-ios/PDExtension/` 內建 [PDExtension Swift](https://github.com/pardnchiu/PDExtension-swift) 原始碼，提供 UIKit 元件的鏈式初始化與 Auto Layout 擴充：

| 檔案 | 內容 |
|------|------|
| `index.swift` | `vw`／`vh` 螢幕尺寸、`safeT`／`safeB` 安全區域、`_ { }` 鏈式設定 |
| `Autolayout.swift` | 鏈式約束方法（如 `.Beq(B:_:)`） |
| `UIView.swift`、`UIStackView.swift` | `child([...])` 巢狀組裝子視圖、Stack 設定 |
| `UIButton.swift`、`UILabel.swift`、`UITextField.swift`、`UITextView.swift` | 文字、顏色、圖片的鏈式設定 |
| `UIColor.swift` | `UIColor(rgb:)`、`UIColor(hex:)`、`UIColor(name:)` 初始化；共用色 `_white`／`_black`／`_gray`／`_darkGray` 由 `UIColor(name:)` 讀取色彩資源（`loginVC.swift`） |

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
