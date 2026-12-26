# demo-swift-firebase-messaging - 아키텍처

최종 업데이트: 2026-12-26

> [README](./README.ko.md)로 돌아가기

## 개요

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

## 모듈: 앱 생명주기

시작할 때 Firebase를 초기화하고 `loginVC`를 루트 화면으로 하는 윈도우를 코드로 만듭니다.

```mermaid
graph TB
    subgraph Lifecycle
        AD[AppDelegate] -->|didFinishLaunching| FC[FirebaseApp.configure]
        SD[SceneDelegate] -->|willConnectTo| W[UIWindow 생성]
        W --> R[rootViewController = loginVC]
    end
    Plist[GoogleService-Info.plist] --> FC
```

## 모듈: 인증

로그인, 가입, 계정 변경은 모두 Firebase Auth의 이메일/비밀번호 인증을 사용합니다.

```mermaid
graph TB
    subgraph Authentication
        L[loginVC] -->|signIn withEmail| A[(Firebase Auth)]
        L -->|viewDidAppear 로그인됨| H[homeVC]
        S[signupVC] -->|createUser| A
        S -->|users/uid 기록| DB[(Realtime Database)]
        AC[accountV] -->|updateEmail / updatePassword| A
        AC -->|이름 업데이트| DB
        B[bottomV] -->|signOut| A
    end
```

## 모듈: 홈과 탭

`homeVC`는 네 개의 탭과 하단 메뉴를 담고 친구와 채팅 목록을 계속 구독합니다.

```mermaid
graph TB
    subgraph homeVC
        CV[chatsV 채팅]
        FV[friendsV 친구]
        AV[accountV 계정]
        RV[readmeV 소개]
        BV[bottomV 하단 메뉴]
        GF[getFriends<br/>friends/uid childAdded / childRemoved] --> FV
        GC[getChats<br/>chatbox/uid childAdded / childChanged] --> CV
        GC --> ARR[_archieve 배열]
    end
    BV --> QR[qrcodeVC]
    BV --> SC[scannerVC]
    BV --> AR[archieveVC]
    BV --> MODE[overrideUserInterfaceStyle 전환]
    BV --> WEB[webVC LICENSE]
    AV --> HS[headSelectVC]
    CV & FV --> CH[chatVC]
```

## 모듈: 채팅방

`chatVC`는 한 대화의 메시지 노드를 구독하고, 보내는 메시지를 양쪽 사용자의 경로에 모두 기록합니다.

```mermaid
graph TB
    subgraph chatVC
        GC[getChat] -->|observe childAdded| T[chatTableV]
        T --> OC[chatOwnerVCell 나]
        T --> GU[chatGuestVCell 상대]
        SM[sendMessage] --> W1[chats/me/peer/ts]
        SM --> W2[chats/peer/me/ts]
        SM --> B1[chatbox/me/peer]
        SM --> B2[chatbox/peer/me]
        ARC[보관] -->|isArchieve = true| B1
    end
    W1 & W2 & B1 & B2 --> DB[(Realtime Database)]
```

## 모듈: QR 코드로 친구 추가

QR 코드에는 UID가 담깁니다. 스캔하면 사용자를 조회해 프로필을 엽니다.

```mermaid
graph LR
    subgraph QR 코드
        UID[currentUser.uid] --> F[CIFilter.qrCodeGenerator] --> IMG[크기를 조정한 UIImage]
    end
    subgraph 스캐너
        CAM[AVCaptureSession 후면 카메라] --> MO[AVCaptureMetadataOutput .qr]
        MO --> Q[users/uid observeSingleEvent]
        Q --> U[userVC]
    end
    U -->|addFriend| FR[friends/me/uid]
    U -->|removeFriend| FRN[friends/me/uid = nil]
```

## 모듈: PDExtension

체이닝 초기화, 하위 뷰 조립, Auto Layout을 담당하는 내장 UIKit 확장입니다.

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

## 데이터 흐름

### 메시지 전송

```mermaid
sequenceDiagram
    participant A as 사용자 A (chatVC)
    participant DB as Realtime Database
    participant B as 사용자 B (homeVC / chatVC)
    A->>DB: setValue chats/A/B/ts (read = 1)
    A->>DB: setValue chats/B/A/ts (read = 0)
    A->>DB: updateChildValues chatbox/A/B (last, updated, isArchieve = false)
    A->>DB: updateChildValues chatbox/B/A (last, updated, read = 0)
    DB-->>A: childAdded chats/A/B → 메시지 행 삽입
    DB-->>B: childAdded chats/B/A → 메시지 행 삽입
    DB-->>B: childChanged chatbox/B → 채팅 목록 재정렬
```

### QR 스캔으로 친구 추가

```mermaid
sequenceDiagram
    participant A as 사용자 A (qrcodeVC)
    participant B as 사용자 B (scannerVC)
    participant DB as Realtime Database
    A->>A: UID → CIFilter QR 코드
    B->>A: 카메라로 QR 코드 스캔
    B->>DB: observeSingleEvent users/A
    DB-->>B: name, head
    B->>B: userVC 표시
    B->>DB: setValue friends/B/A
    DB-->>B: childAdded friends/B → 친구 목록 갱신
```

## 상태 전이

대화의 보관 상태는 `chatbox/{uid}/{peerUid}.isArchieve`에 저장됩니다:

```mermaid
stateDiagram-v2
    [*] --> Active: 첫 메시지
    Active --> Archived: chatVC에서 보관 (isArchieve = true)
    Archived --> Active: archieveVC에서 탭 (isArchieve = false)
    Archived --> Active: 어느 쪽이든 새 메시지 전송
```

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
