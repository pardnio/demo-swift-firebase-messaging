# demo-swift-firebase-messaging - Architecture

Last updated: 2026-10-26

> Back to [README](../README.md)

## Overview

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

## Module: App Lifecycle

Initializes Firebase at launch and builds the window in code with `loginVC` as the root screen.

```mermaid
graph TB
    subgraph Lifecycle
        AD[AppDelegate] -->|didFinishLaunching| FC[FirebaseApp.configure]
        SD[SceneDelegate] -->|willConnectTo| W[Create UIWindow]
        W --> R[rootViewController = loginVC]
    end
    Plist[GoogleService-Info.plist] --> FC
```

## Module: Authentication

Sign-in, signup, and account maintenance all go through Firebase Auth email/password.

```mermaid
graph TB
    subgraph Authentication
        L[loginVC] -->|signIn withEmail| A[(Firebase Auth)]
        L -->|viewDidAppear signed in| H[homeVC]
        S[signupVC] -->|createUser| A
        S -->|write users/uid| DB[(Realtime Database)]
        AC[accountV] -->|updateEmail / updatePassword| A
        AC -->|update name| DB
        B[bottomV] -->|signOut| A
    end
```

## Module: Home and Tabs

`homeVC` hosts four tabs and the bottom menu, and keeps listening to the friend and chat lists.

```mermaid
graph TB
    subgraph homeVC
        CV[chatsV Chats]
        FV[friendsV Friends]
        AV[accountV Account]
        RV[readmeV Readme]
        BV[bottomV Bottom Menu]
        GF[getFriends<br/>friends/uid childAdded / childRemoved] --> FV
        GC[getChats<br/>chatbox/uid childAdded / childChanged] --> CV
        GC --> ARR[_archieve array]
    end
    BV --> QR[qrcodeVC]
    BV --> SC[scannerVC]
    BV --> AR[archieveVC]
    BV --> MODE[Toggle overrideUserInterfaceStyle]
    BV --> WEB[webVC LICENSE]
    AV --> HS[headSelectVC]
    CV & FV --> CH[chatVC]
```

## Module: Chat Room

`chatVC` listens to a single conversation's message node and double-writes every message to both participants' paths.

```mermaid
graph TB
    subgraph chatVC
        GC[getChat] -->|observe childAdded| T[chatTableV]
        T --> OC[chatOwnerVCell self]
        T --> GU[chatGuestVCell peer]
        SM[sendMessage] --> W1[chats/me/peer/ts]
        SM --> W2[chats/peer/me/ts]
        SM --> B1[chatbox/me/peer]
        SM --> B2[chatbox/peer/me]
        ARC[Archive] -->|isArchieve = true| B1
    end
    W1 & W2 & B1 & B2 --> DB[(Realtime Database)]
```

## Module: QR Code Friend Adding

Uses the UID as the QR code payload; scanning looks up the user and opens the profile.

```mermaid
graph LR
    subgraph QR Code
        UID[currentUser.uid] --> F[CIFilter.qrCodeGenerator] --> IMG[Scaled UIImage]
    end
    subgraph Scanner
        CAM[AVCaptureSession back camera] --> MO[AVCaptureMetadataOutput .qr]
        MO --> Q[users/uid observeSingleEvent]
        Q --> U[userVC]
    end
    U -->|addFriend| FR[friends/me/uid]
    U -->|removeFriend| FRN[friends/me/uid = nil]
```

## Module: PDExtension

Bundled UIKit extensions for chained initialization, subview assembly, and Auto Layout.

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

## Data Flow

### Sending a Message

```mermaid
sequenceDiagram
    participant A as User A (chatVC)
    participant DB as Realtime Database
    participant B as User B (homeVC / chatVC)
    A->>DB: setValue chats/A/B/ts (read = 1)
    A->>DB: setValue chats/B/A/ts (read = 0)
    A->>DB: updateChildValues chatbox/A/B (last, updated, isArchieve = false)
    A->>DB: updateChildValues chatbox/B/A (last, updated, read = 0)
    DB-->>A: childAdded chats/A/B → insert message row
    DB-->>B: childAdded chats/B/A → insert message row
    DB-->>B: childChanged chatbox/B → re-sort chat list
```

### Adding a Friend by Scan

```mermaid
sequenceDiagram
    participant A as User A (qrcodeVC)
    participant B as User B (scannerVC)
    participant DB as Realtime Database
    A->>A: UID → CIFilter QR code
    B->>A: Camera scans QR code
    B->>DB: observeSingleEvent users/A
    DB-->>B: name, head
    B->>B: present userVC
    B->>DB: setValue friends/B/A
    DB-->>B: childAdded friends/B → friend list update
```

## State Machine

Conversation archive state stored in `chatbox/{uid}/{peerUid}.isArchieve`:

```mermaid
stateDiagram-v2
    [*] --> Active: First message
    Active --> Archived: Archive in chatVC (isArchieve = true)
    Archived --> Active: Tap in archieveVC (isArchieve = false)
    Archived --> Active: Either side sends a new message
```

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
