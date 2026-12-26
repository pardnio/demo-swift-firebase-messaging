# demo-swift-firebase-messaging - 架構

最後更新：2026-12-26

> 返回 [README](./README.zh.md)

## 概覽

```mermaid
graph TB
    App[AppDelegate<br/>FirebaseApp.configure] --> Scene[SceneDelegate]
    Scene --> Login[loginVC]
    Login --> Signup[signupVC]
    Login --> Home[homeVC]
    Home --> Chat[chatVC]
    Home --> QR[qrcodeVC]
    Home --> Scan[scannerVC]
    Home --> Archive[archieveVC]
    Scan --> User[userVC]
    Home --> Head[headSelectVC]
    Login & Signup & Home --> Auth[(Firebase Auth)]
    Signup & Home & Chat & Archive & Scan & User & Head --> RTDB[(Realtime Database)]
    Home & Chat --> PDX[PDExtension]
```

## Module: 應用程式生命週期

啟動時初始化 Firebase，並以純程式碼建立視窗，根畫面為 `loginVC`。

```mermaid
graph TB
    subgraph 生命週期
        AD[AppDelegate] -->|didFinishLaunching| FC[FirebaseApp.configure]
        SD[SceneDelegate] -->|willConnectTo| W[建立 UIWindow]
        W --> R[rootViewController = loginVC]
    end
    Plist[GoogleService-Info.plist] --> FC
```

## Module: 驗證

登入、註冊與帳號維護皆透過 Firebase Auth 的 Email／Password。

```mermaid
graph TB
    subgraph 驗證
        L[loginVC] -->|signIn withEmail| A[(Firebase Auth)]
        L -->|viewDidAppear 已登入| H[homeVC]
        S[signupVC] -->|createUser| A
        S -->|寫入 users/uid| DB[(Realtime Database)]
        AC[accountV] -->|updateEmail / updatePassword| A
        AC -->|更新 name| DB
        B[bottomV] -->|signOut| A
    end
```

## Module: 首頁與分頁

`homeVC` 承載四個分頁與底部選單，並持續監聽好友與對話列表。

```mermaid
graph TB
    subgraph homeVC
        CV[chatsV 對話]
        FV[friendsV 好友]
        AV[accountV 帳號]
        RV[readmeV 說明]
        BV[bottomV 底部選單]
        GF[getFriends<br/>friends/uid childAdded / childRemoved] --> FV
        GC[getChats<br/>chatbox/uid childAdded / childChanged] --> CV
        GC --> ARR[_archieve 封存陣列]
    end
    BV --> QR[qrcodeVC]
    BV --> SC[scannerVC]
    BV --> AR[archieveVC]
    BV --> MODE[切換 overrideUserInterfaceStyle]
    BV --> WEB[webVC LICENSE]
    AV --> HS[headSelectVC]
    CV & FV --> CH[chatVC]
```

## Module: 聊天室

`chatVC` 監聽單一對話的訊息節點，並將每則訊息雙寫到雙方路徑。

```mermaid
graph TB
    subgraph chatVC
        GC[getChat] -->|observe childAdded| T[chatTableV]
        T --> OC[chatOwnerVCell 自己]
        T --> GU[chatGuestVCell 對方]
        SM[sendMessage] --> W1[chats/me/peer/ts]
        SM --> W2[chats/peer/me/ts]
        SM --> B1[chatbox/me/peer]
        SM --> B2[chatbox/peer/me]
        ARC[封存] -->|isArchieve = true| B1
    end
    W1 & W2 & B1 & B2 --> DB[(Realtime Database)]
```

## Module: QR Code 加好友

以 UID 作為 QR Code 內容，掃描後查詢對方資料並開啟個人頁。

```mermaid
graph LR
    subgraph QR Code
        UID[currentUser.uid] --> F[CIFilter.qrCodeGenerator] --> IMG[縮放後 UIImage]
    end
    subgraph 掃描器
        CAM[AVCaptureSession 後鏡頭] --> MO[AVCaptureMetadataOutput .qr]
        MO --> Q[users/uid observeSingleEvent]
        Q --> U[userVC]
    end
    U -->|addFriend| FR[friends/me/uid]
    U -->|removeFriend| FRN[friends/me/uid = nil]
```

## Module: PDExtension

內建的 UIKit 擴充，提供鏈式初始化、子視圖組裝與 Auto Layout。

```mermaid
classDiagram
    class PDExtension {
        <<protocol>>
        +_(closure) Self
    }
    class UIView {
        +child(views) Self
    }
    class UIStackView {
        +child(views) Self
        +child(unsort) Self
    }
    class Autolayout {
        +Beq(B, val) Self
        +Req(R) Self
    }
    class UIColor {
        +init(rgb)
        +init(hex)
        +init?(name)
    }
    NSObject ..|> PDExtension
    UIView <|-- UIStackView
    UIView ..> Autolayout
```

## 資料流

### 傳送訊息

```mermaid
sequenceDiagram
    participant A as 使用者 A（chatVC）
    participant DB as Realtime Database
    participant B as 使用者 B（homeVC / chatVC）
    A->>DB: setValue chats/A/B/ts（read = 1）
    A->>DB: setValue chats/B/A/ts（read = 0）
    A->>DB: updateChildValues chatbox/A/B（last、updated、isArchieve = false）
    A->>DB: updateChildValues chatbox/B/A（last、updated、read = 0）
    DB-->>A: childAdded chats/A/B → 插入訊息列
    DB-->>B: childAdded chats/B/A → 插入訊息列
    DB-->>B: childChanged chatbox/B → 重排對話列表
```

### 掃描加好友

```mermaid
sequenceDiagram
    participant A as 使用者 A（qrcodeVC）
    participant B as 使用者 B（scannerVC）
    participant DB as Realtime Database
    A->>A: UID → CIFilter QR Code
    B->>A: 相機掃描 QR Code
    B->>DB: observeSingleEvent users/A
    DB-->>B: name、head
    B->>B: present userVC
    B->>DB: setValue friends/B/A
    DB-->>B: childAdded friends/B → 好友列表更新
```

## 狀態機

`chatbox/{uid}/{peerUid}.isArchieve` 的對話封存狀態：

```mermaid
stateDiagram-v2
    [*] --> 進行中: 第一則訊息
    進行中 --> 已封存: chatVC 封存（isArchieve = true）
    已封存 --> 進行中: archieveVC 點選（isArchieve = false）
    已封存 --> 進行中: 任一方傳送新訊息
```

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
