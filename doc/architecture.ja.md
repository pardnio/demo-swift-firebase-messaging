# demo-swift-firebase-messaging - アーキテクチャ

最終更新：2026-12-26

> [README](./README.ja.md) に戻る

## 概要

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

## モジュール: アプリのライフサイクル

起動時に Firebase を初期化し、`loginVC` をルート画面とするウィンドウをコードで作成します。

```mermaid
graph TB
    subgraph Lifecycle
        AD[AppDelegate] -->|didFinishLaunching| FC[FirebaseApp.configure]
        SD[SceneDelegate] -->|willConnectTo| W[UIWindow を作成]
        W --> R[rootViewController = loginVC]
    end
    Plist[GoogleService-Info.plist] --> FC
```

## モジュール: 認証

ログイン、登録、アカウントの変更はすべて Firebase Auth のメール / パスワード認証を使います。

```mermaid
graph TB
    subgraph Authentication
        L[loginVC] -->|signIn withEmail| A[(Firebase Auth)]
        L -->|viewDidAppear ログイン済み| H[homeVC]
        S[signupVC] -->|createUser| A
        S -->|users/uid に書き込み| DB[(Realtime Database)]
        AC[accountV] -->|updateEmail / updatePassword| A
        AC -->|名前を更新| DB
        B[bottomV] -->|signOut| A
    end
```

## モジュール: ホームとタブ

`homeVC` は 4 つのタブと下部メニューを持ち、友だちとチャットの一覧を監視し続けます。

```mermaid
graph TB
    subgraph homeVC
        CV[chatsV チャット]
        FV[friendsV 友だち]
        AV[accountV アカウント]
        RV[readmeV このアプリについて]
        BV[bottomV 下部メニュー]
        GF[getFriends<br/>friends/uid childAdded / childRemoved] --> FV
        GC[getChats<br/>chatbox/uid childAdded / childChanged] --> CV
        GC --> ARR[_archieve 配列]
    end
    BV --> QR[qrcodeVC]
    BV --> SC[scannerVC]
    BV --> AR[archieveVC]
    BV --> MODE[overrideUserInterfaceStyle を切り替え]
    BV --> WEB[webVC LICENSE]
    AV --> HS[headSelectVC]
    CV & FV --> CH[chatVC]
```

## モジュール: チャットルーム

`chatVC` は 1 つの会話のメッセージノードを監視し、送信するメッセージを双方のパスに書き込みます。

```mermaid
graph TB
    subgraph chatVC
        GC[getChat] -->|observe childAdded| T[chatTableV]
        T --> OC[chatOwnerVCell 自分]
        T --> GU[chatGuestVCell 相手]
        SM[sendMessage] --> W1[chats/me/peer/ts]
        SM --> W2[chats/peer/me/ts]
        SM --> B1[chatbox/me/peer]
        SM --> B2[chatbox/peer/me]
        ARC[アーカイブ] -->|isArchieve = true| B1
    end
    W1 & W2 & B1 & B2 --> DB[(Realtime Database)]
```

## モジュール: QR コードで友だち追加

QR コードの中身は UID です。読み取るとユーザーを検索してプロフィールを開きます。

```mermaid
graph LR
    subgraph QR コード
        UID[currentUser.uid] --> F[CIFilter.qrCodeGenerator] --> IMG[拡大した UIImage]
    end
    subgraph スキャナー
        CAM[AVCaptureSession 背面カメラ] --> MO[AVCaptureMetadataOutput .qr]
        MO --> Q[users/uid observeSingleEvent]
        Q --> U[userVC]
    end
    U -->|addFriend| FR[friends/me/uid]
    U -->|removeFriend| FRN[friends/me/uid = nil]
```

## モジュール: PDExtension

同梱の UIKit 拡張。チェーン式の初期化、サブビューの組み立て、Auto Layout を担当します。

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

## データフロー

### メッセージの送信

```mermaid
sequenceDiagram
    participant A as ユーザー A (chatVC)
    participant DB as Realtime Database
    participant B as ユーザー B (homeVC / chatVC)
    A->>DB: setValue chats/A/B/ts (read = 1)
    A->>DB: setValue chats/B/A/ts (read = 0)
    A->>DB: updateChildValues chatbox/A/B (last, updated, isArchieve = false)
    A->>DB: updateChildValues chatbox/B/A (last, updated, read = 0)
    DB-->>A: childAdded chats/A/B → メッセージ行を挿入
    DB-->>B: childAdded chats/B/A → メッセージ行を挿入
    DB-->>B: childChanged chatbox/B → チャット一覧を並べ替え
```

### QR コードの読み取りで友だち追加

```mermaid
sequenceDiagram
    participant A as ユーザー A (qrcodeVC)
    participant B as ユーザー B (scannerVC)
    participant DB as Realtime Database
    A->>A: UID → CIFilter QR コード
    B->>A: カメラで QR コードを読み取る
    B->>DB: observeSingleEvent users/A
    DB-->>B: name, head
    B->>B: userVC を表示
    B->>DB: setValue friends/B/A
    DB-->>B: childAdded friends/B → 友だち一覧を更新
```

## 状態遷移

会話のアーカイブ状態は `chatbox/{uid}/{peerUid}.isArchieve` に保存されます:

```mermaid
stateDiagram-v2
    [*] --> Active: 最初のメッセージ
    Active --> Archived: chatVC でアーカイブ (isArchieve = true)
    Archived --> Active: archieveVC でタップ (isArchieve = false)
    Archived --> Active: どちらかが新しいメッセージを送信
```

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
