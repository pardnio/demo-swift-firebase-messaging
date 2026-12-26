最後更新：2026-12-26

> [!NOTE]
> 此 README 由 [SKILL](https://github.com/agenvoy/skill-readme-generate) 生成。

> [!WARNING]
> **已於 2026-10-30 封存。** demo-swift-firebase-messaging 不再維護。原始碼仍保留在 GitHub，但不再發布新功能、錯誤修正或安全性更新，也不再受理 issue 與 pull request。

***

<p align="center">
<strong>REAL-TIME CHAT ON IOS, BUILT WITH PURE CODE AND FIREBASE!</strong>
</p>

<p align="center">
<a href="../LICENSE"><img src="https://img.shields.io/github/license/pardnio/demo-swift-firebase-messaging?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <strong>繁體中文</strong> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="https://demo-swift-firebase-messaging.pardn.io/zh/">文件</a>
</p>

***

> Swift iOS 聊天 App，具備 Firebase 即時聊天室、QR Code 加好友與一鍵深色模式

## 目錄

- [功能特點](#功能特點)
- [架構](#架構)
- [授權](#授權)
- [Author](#author)

## 功能特點

> `git clone https://github.com/pardnio/demo-swift-firebase-messaging.git` · [完整文件](./doc.zh.md)

- **Firebase 即時聊天** — 訊息同時寫入雙方的 Realtime Database 節點並以監聽器即時推送，開啟對話即看到最新內容。
- **QR Code 加好友** — 以 Core Image 將自己的 UID 產生 QR Code，對方用相機掃描即可開啟個人頁並加為好友。
- **對話列表與封存** — 每段對話維護最後訊息、更新時間與已讀狀態，可封存收起，收到新訊息時自動回到列表。
- **純程式碼 UIKit** — 不依賴 Storyboard，以內建的 PDExtension 鏈式 Auto Layout 與元件擴充組出全部畫面。
- **一鍵深色模式** — 底部選單一鍵切換淺色／深色外觀，色彩資源同時提供兩種配色。

## 架構

> [完整架構](./architecture.zh.md)

```mermaid
graph TB
    App[AppDelegate / SceneDelegate] --> Login[登入 / 註冊]
    Login --> Home[首頁分頁]
    Home --> Chat[聊天室]
    Home --> QR[QR Code / 掃描器]
    Home --> Account[帳號 / 頭像]
    Login & Home & Chat & QR & Account --> PDX[PDExtension UI DSL]
    Login --> Auth[(Firebase Auth)]
    Home & Chat & QR & Account --> RTDB[(Firebase Realtime Database)]
```

## 授權

本專案採用 [GPL-3.0 LICENSE](../LICENSE)。

## Author

Just [open an issue](https://github.com/pardnio/demo-swift-firebase-messaging/issues/new) to share an idea.

<a href="https://github.com/pardnio/demo-swift-firebase-messaging/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnio/demo-swift-firebase-messaging&cache_bust=2026-12-26" alt="demo-swift-firebase-messaging contributors" />
</a>

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
