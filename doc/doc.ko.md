# demo-swift-firebase-messaging - 문서

최종 업데이트: 2026-12-26

> [README](./README.ko.md)로 돌아가기

## 사전 요구 사항

- Xcode 14.3 이상(iOS 16.4 SDK)이 설치된 macOS
- iOS 16.4 이상의 기기 또는 시뮬레이터(QR 코드 스캔에는 실제 카메라 필요)
- 다음을 설정한 Firebase 프로젝트:
  - Authentication에서 이메일/비밀번호 로그인 활성화
  - Realtime Database 활성화
- Firebase Console에서 내려받은 `GoogleService-Info.plist`

## 설치

### 소스에서 설치

```bash
git clone https://github.com/pardnio/demo-swift-firebase-messaging.git
cd demo-swift-firebase-messaging
open firebase-messaging-ios.xcodeproj
```

Xcode는 Swift Package Manager로 `firebase-ios-sdk`를 가져오고(`10.9.0`으로 고정, 요구 버전 `>= 10.0.0`) `FirebaseAuth`, `FirebaseAuthCombine-Community`, `FirebaseDatabase`, `FirebaseDatabaseSwift`를 링크합니다.

## 설정

### GoogleService-Info.plist

테스트하기 전에 Firebase 설정 파일을 직접 추가합니다. 이 파일은 `.gitignore`로 버전 관리에서 제외됩니다.

```bash
cp ~/Downloads/GoogleService-Info.plist firebase-messaging-ios/
```

그런 다음 Xcode에서 파일을 `firebase-messaging-ios` 타깃에 추가합니다. 앱이 시작될 때 `AppDelegate`가 `FirebaseApp.configure()`를 호출해 파일을 읽습니다.

### Bundle Identifier

| 설정 | 기본값 | 설명 |
|---------|---------|-------------|
| `PRODUCT_BUNDLE_IDENTIFIER` | `Pardn-Ltd.firebase-messaging-ios` | Firebase iOS 앱에 등록한 Bundle ID와 같아야 함 |
| `IPHONEOS_DEPLOYMENT_TARGET` | `16.4` | 지원하는 최소 iOS 버전 |
| `NSCameraUsageDescription` | `開啟相機權限掃描QRCode` | 스캐너의 카메라 권한 안내 문구 |

### Realtime Database 규칙(예시)

앱은 로그인한 뒤에만 데이터를 읽고 쓰므로 최소 규칙으로 인증된 사용자를 요구합니다. 이 규칙은 로그인한 사용자라면 누구나 모든 데이터를 읽고 쓸 수 있으므로 테스트 용도로만 사용하세요:

```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
```

## 사용법

### 기본

Xcode에서 `firebase-messaging-ios` 스킴과 대상 기기를 선택해 실행하거나(`⌘R`) 명령줄에서 빌드합니다:

```bash
xcodebuild \
  -project firebase-messaging-ios.xcodeproj \
  -scheme firebase-messaging-ios \
  -destination 'generic/platform=iOS Simulator' \
  build || { echo "Build failed: check that GoogleService-Info.plist is added to the target"; exit 1; }
```

### 심화: 두 계정으로 메시지 주고받기

1. 가입 화면에서 계정 A를 만듭니다(아바타, 이름, 이메일, 비밀번호)
2. 다른 기기나 시뮬레이터에서 계정 B를 가입합니다
3. 계정 A는 계정 탭의 하단 메뉴에서 QR 코드를 엽니다. 계정 B는 친구 탭에서 스캐너를 열어(실제 기기) 스캔하고 프로필 화면에서 A를 친구로 추가합니다
4. 친구 목록에서 채팅방을 열어 메시지를 보내면 양쪽 채팅 목록의 마지막 메시지가 실시간으로 갱신됩니다
5. 채팅방에서 대화를 보관하면 보관 목록으로 이동하며, 어느 쪽이든 새 메시지를 보내면 보관이 해제됩니다

### 화면

| 라이트 | 다크 |
|-------|------|
| ![login](../image/login-light.png) | ![login](../image/login-dark.png) |
| ![chat list](../image/chat-list-light.png) | ![chat list](../image/chat-list-dark.png) |
| ![chat](../image/chat-light.png) | ![chat](../image/chat-dark.png) |
| ![qrcode](../image/qrcode-light.png) | ![qrcode](../image/qrcode-dark.png) |

## 환경설정 참조

### 화면(ViewController)

| 클래스 | 역할 |
|-------|---------|
| `loginVC` | 이메일/비밀번호 로그인. 이미 로그인했다면 홈으로 이동 |
| `signupVC` | 계정을 만들고 이름, 아바타, 가입 시각을 `users/{uid}`에 기록 |
| `homeVC` | 채팅, 친구, 계정, 소개 탭을 전환하는 홈 컨테이너. 친구와 채팅 목록을 구독 |
| `chatVC` | 일대일 채팅방. 메시지 구독, 메시지 전송, 대화 보관을 처리 |
| `archieveVC` | 보관된 채팅 목록. 행을 탭하면 보관 해제 |
| `qrcodeVC` | `CIFilter.qrCodeGenerator()`로 내 UID를 QR 코드로 표시 |
| `scannerVC` | `AVCaptureSession`으로 QR 코드를 스캔해 해당 프로필을 열기 |
| `userVC` | 다른 사용자의 프로필. 친구 추가 또는 삭제 |
| `headSelectVC` | 함께 들어 있는 Userpics에서 아바타를 골라 변경 |
| `webVC` | 앱 안의 웹 뷰(라이선스, 연락처 링크) |

### 하단 메뉴(`bottomV`)

| 버튼 | 동작 |
|--------|--------|
| QR 코드 | `qrcodeVC` 열기 |
| 스캐너 | `scannerVC` 열기 |
| 보관함 | `archieveVC` 열기 |
| 다크 모드 | `window.overrideUserInterfaceStyle` 전환(라이트 ↔ 다크) |
| 라이선스 | `webVC`에서 LICENSE 열기 |
| 로그아웃 | Firebase Auth에서 로그아웃 |

### 계정 설정(`accountV`)

| 항목 | 작업 |
|------|-----------|
| 이름 | `users/{uid}/name` 업데이트 |
| 아바타 | `headSelectVC`를 열고 `users/{uid}/head` 업데이트 |
| 이메일 | `Auth.auth().currentUser?.updateEmail(to:)` |
| 비밀번호 | `Auth.auth().currentUser?.updatePassword(to:)` |

### Realtime Database 구조

| 경로 | 필드 | 기록 시점 |
|------|--------|--------------|
| `users/{uid}` | `name`, `head`, `signup` | 가입, 이름 또는 아바타 변경 |
| `friends/{uid}/{friendUid}` | `uid`, `head`, `name` | 친구 추가(삭제 시 `nil`로 설정) |
| `chats/{uid}/{peerUid}/{timestamp}` | `content`, `from`, `to`, `read`, `upload` | 메시지 전송. 양쪽에 하나씩 |
| `chatbox/{uid}/{peerUid}` | `uid`, `head`, `name`, `last`, `updated`, `read`, `isArchieve` | 메시지 전송, 보관, 보관 해제 |

### PDExtension

`firebase-messaging-ios/PDExtension/`에는 [PDExtension Swift](https://github.com/pardnchiu/PDExtension-swift) 소스가 들어 있으며, UIKit 컴포넌트에 체이닝 초기화와 Auto Layout 확장을 더합니다:

| 파일 | 내용 |
|------|----------|
| `index.swift` | 화면 크기 `vw`/`vh`, 안전 영역 `safeT`/`safeB`, 체이닝 설정 `_ { }` |
| `Autolayout.swift` | 체이닝 제약 메서드(예: `.Beq(B:_:)`) |
| `UIView.swift`, `UIStackView.swift` | `child([...])`로 하위 뷰 중첩, 스택 설정 |
| `UIButton.swift`, `UILabel.swift`, `UITextField.swift`, `UITextView.swift` | 텍스트, 색상, 이미지 체이닝 설정 |
| `UIColor.swift` | 초기화 `UIColor(rgb:)`, `UIColor(hex:)`, `UIColor(name:)`. 공용 색상 `_white`/`_black`/`_gray`/`_darkGray`는 `UIColor(name:)`로 색상 에셋을 읽음(`loginVC.swift`) |

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
