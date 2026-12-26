최종 업데이트: 2026-12-26

> [!NOTE]
> 이 README는 [SKILL](https://github.com/agenvoy/skill-readme-generate)로 생성되었습니다.

> [!WARNING]
> **2026-10-30에 보관 처리되었습니다.** demo-swift-firebase-messaging은 더 이상 유지보수되지 않습니다. 소스 코드는 GitHub에 남아 있지만 새 기능, 버그 수정, 보안 업데이트는 배포되지 않으며 issue와 pull request도 더 이상 받지 않습니다.

***

<p align="center">
<strong>REAL-TIME CHAT ON IOS, BUILT WITH PURE CODE AND FIREBASE!</strong>
</p>

<p align="center">
<a href="../LICENSE"><img src="https://img.shields.io/github/license/pardnio/demo-swift-firebase-messaging?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="https://demo-swift-firebase-messaging.pardn.io/ko/">문서</a>
</p>

***

> Firebase Realtime Database 채팅, QR 코드 친구 추가, 원탭 다크 모드를 갖춘 Swift iOS 채팅 앱

## 목차

- [주요 기능](#주요-기능)
- [아키텍처](#아키텍처)
- [라이선스](#라이선스)
- [Author](#author)

## 주요 기능

> `git clone https://github.com/pardnio/demo-swift-firebase-messaging.git` · [문서](./doc.ko.md)

- **Firebase 실시간 채팅** — 메시지를 양쪽 사용자의 Realtime Database 노드에 모두 기록하고 리스너로 전달하므로 열려 있는 대화가 항상 최신 상태로 유지됩니다.
- **QR 코드로 친구 추가** — Core Image가 내 UID를 QR 코드로 만들고, 카메라로 스캔하면 해당 프로필이 열려 한 번의 탭으로 친구를 추가합니다.
- **보관 기능이 있는 채팅 목록** — 대화마다 마지막 메시지, 업데이트 시각, 읽음 상태를 기록하며, 보관한 대화는 새 메시지가 오면 목록으로 돌아옵니다.
- **코드로만 만든 UIKit** — 함께 들어 있는 PDExtension의 체이닝 Auto Layout과 컴포넌트 확장으로 스토리보드 없이 모든 화면을 만듭니다.
- **원탭 다크 모드** — 하단 메뉴에서 라이트와 다크를 전환하며, 색상 에셋은 두 가지 배색을 모두 제공합니다.

## 아키텍처

> [전체 아키텍처](./architecture.ko.md)

```mermaid
graph TB
    App[AppDelegate / SceneDelegate] --> Login[로그인 / 가입]
    Login --> Home[홈 탭]
    Home --> Chat[채팅방]
    Home --> QR[QR 코드 / 스캐너]
    Home --> Account[계정 / 아바타]
    Login & Home & Chat & QR & Account --> PDX[PDExtension UI DSL]
    Login --> Auth[(Firebase Auth)]
    Home & Chat & QR & Account --> RTDB[(Firebase Realtime Database)]
```

## 라이선스

이 프로젝트는 [GPL-3.0 LICENSE](../LICENSE)에 따라 배포됩니다.

## Author

Just [open an issue](https://github.com/pardnio/demo-swift-firebase-messaging/issues/new) to share an idea.

<a href="https://github.com/pardnio/demo-swift-firebase-messaging/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnio/demo-swift-firebase-messaging&cache_bust=2026-12-26" alt="demo-swift-firebase-messaging contributors" />
</a>

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
