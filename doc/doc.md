# demo-swift-firebase-messaging - Documentation

Last updated: 2026-12-26

> Back to [README](../README.md)

## Prerequisites

- macOS with Xcode 14.3 or later (iOS 16.4 SDK)
- An iOS 16.4+ device or simulator (QR code scanning requires a physical camera)
- A Firebase project with:
  - Email/Password sign-in enabled in Authentication
  - Realtime Database enabled
- `GoogleService-Info.plist` downloaded from the Firebase Console

## Installation

### From Source

```bash
git clone https://github.com/pardnio/demo-swift-firebase-messaging.git
cd demo-swift-firebase-messaging
open firebase-messaging-ios.xcodeproj
```

Xcode resolves `firebase-ios-sdk` through Swift Package Manager (pinned at `10.9.0`, requirement `>= 10.0.0`) and links `FirebaseAuth`, `FirebaseAuthCombine-Community`, `FirebaseDatabase`, and `FirebaseDatabaseSwift`.

## Configuration

### GoogleService-Info.plist

Add the Firebase config file manually before testing; `.gitignore` excludes it from version control.

```bash
cp ~/Downloads/GoogleService-Info.plist firebase-messaging-ios/
```

Then add the file to the `firebase-messaging-ios` target in Xcode. `AppDelegate` calls `FirebaseApp.configure()` at launch to load it.

### Bundle Identifier

| Setting | Default | Description |
|---------|---------|-------------|
| `PRODUCT_BUNDLE_IDENTIFIER` | `Pardn-Ltd.firebase-messaging-ios` | Must match the Bundle ID registered in the Firebase iOS app |
| `IPHONEOS_DEPLOYMENT_TARGET` | `16.4` | Minimum supported iOS version |
| `NSCameraUsageDescription` | `開啟相機權限掃描QRCode` | Camera permission prompt for the scanner |

### Realtime Database Rules (Example)

The app reads and writes only after sign-in, so the minimum rule requires an authenticated user. This rule lets any signed-in user read and write all data, so use it for testing only:

```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
```

## Usage

### Basic

Select the `firebase-messaging-ios` scheme and a target device in Xcode, then run (`⌘R`), or build from the command line:

```bash
xcodebuild \
  -project firebase-messaging-ios.xcodeproj \
  -scheme firebase-messaging-ios \
  -destination 'generic/platform=iOS Simulator' \
  build || { echo "Build failed: check that GoogleService-Info.plist is added to the target"; exit 1; }
```

### Advanced: Messaging Between Two Accounts

1. Create account A on the signup screen (avatar, name, email, and password)
2. Sign up account B on another device or simulator
3. Account A opens the QR code from the bottom menu of the Account tab; account B opens the scanner from the Friends tab (physical device), scans it, and adds A as a friend on the profile screen
4. Open the chat room from the friend list and send a message; both chat lists update the last message in real time
5. Archive the conversation from the chat room to move it to the archive list; a new message from either side unarchives it

### Screens

| Light | Dark |
|-------|------|
| ![login](../image/login-light.png) | ![login](../image/login-dark.png) |
| ![chat list](../image/chat-list-light.png) | ![chat list](../image/chat-list-dark.png) |
| ![chat](../image/chat-light.png) | ![chat](../image/chat-dark.png) |
| ![qrcode](../image/qrcode-light.png) | ![qrcode](../image/qrcode-dark.png) |

## Preferences Reference

### Screens (ViewController)

| Class | Purpose |
|-------|---------|
| `loginVC` | Email/password sign-in; skips to home when already signed in |
| `signupVC` | Creates an account and writes name, avatar, and signup time to `users/{uid}` |
| `homeVC` | Home container that switches chats, friends, account, and readme tabs, and listens to friend and chat lists |
| `chatVC` | One-to-one chat room that listens for messages, sends messages, and archives the conversation |
| `archieveVC` | Archived chat list; tapping a row unarchives it |
| `qrcodeVC` | Renders your UID as a QR code with `CIFilter.qrCodeGenerator()` |
| `scannerVC` | Scans QR codes with `AVCaptureSession` and opens the matching profile |
| `userVC` | Another user's profile for adding or removing a friend |
| `headSelectVC` | Picks and updates an avatar from the bundled Userpics set |
| `webVC` | Embedded web view (license, contact links) |

### Bottom Menu (`bottomV`)

| Button | Action |
|--------|--------|
| QR Code | Opens `qrcodeVC` |
| Scanner | Opens `scannerVC` |
| Archive | Opens `archieveVC` |
| Dark Mode | Toggles `window.overrideUserInterfaceStyle` (light ↔ dark) |
| License | Opens LICENSE in `webVC` |
| Logout | Signs out of Firebase Auth |

### Account Settings (`accountV`)

| Item | Operation |
|------|-----------|
| Name | Updates `users/{uid}/name` |
| Avatar | Opens `headSelectVC` and updates `users/{uid}/head` |
| Email | `Auth.auth().currentUser?.updateEmail(to:)` |
| Password | `Auth.auth().currentUser?.updatePassword(to:)` |

### Realtime Database Schema

| Path | Fields | Written When |
|------|--------|--------------|
| `users/{uid}` | `name`, `head`, `signup` | Signup, name or avatar update |
| `friends/{uid}/{friendUid}` | `uid`, `head`, `name` | Adding a friend (set to `nil` on removal) |
| `chats/{uid}/{peerUid}/{timestamp}` | `content`, `from`, `to`, `read`, `upload` | Sending a message, one copy per participant |
| `chatbox/{uid}/{peerUid}` | `uid`, `head`, `name`, `last`, `updated`, `read`, `isArchieve` | Sending a message, archiving, or unarchiving |

### PDExtension

`firebase-messaging-ios/PDExtension/` bundles the [PDExtension Swift](https://github.com/pardnchiu/PDExtension-swift) source, which adds chainable initializers and Auto Layout extensions to UIKit components:

| File | Contents |
|------|----------|
| `index.swift` | `vw`/`vh` screen size, `safeT`/`safeB` safe area, `_ { }` chained configuration |
| `Autolayout.swift` | Chainable constraint methods (e.g. `.Beq(B:_:)`) |
| `UIView.swift`, `UIStackView.swift` | `child([...])` nested subview assembly, stack configuration |
| `UIButton.swift`, `UILabel.swift`, `UITextField.swift`, `UITextView.swift` | Chained text, color, and image setup |
| `UIColor.swift` | `UIColor(rgb:)`, `UIColor(hex:)`, `UIColor(name:)` initializers; shared colors `_white`/`_black`/`_gray`/`_darkGray` load color assets via `UIColor(name:)` (`loginVC.swift`) |

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
