最終更新：2026-12-26

> [!NOTE]
> この README は [SKILL](https://github.com/agenvoy/skill-readme-generate) によって生成されました。

> [!WARNING]
> **2026-10-30 にアーカイブしました。** demo-swift-firebase-messaging の保守は終了しています。ソースコードは GitHub に残りますが、新機能、不具合の修正、セキュリティ更新は公開せず、issue と pull request も受け付けません。

***

<p align="center">
<strong>REAL-TIME CHAT ON IOS, BUILT WITH PURE CODE AND FIREBASE!</strong>
</p>

<p align="center">
<a href="../LICENSE"><img src="https://img.shields.io/github/license/pardnio/demo-swift-firebase-messaging?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <strong>日本語</strong> · <a href="./README.ko.md">한국어</a> · <a href="https://demo-swift-firebase-messaging.pardn.io/ja/">ドキュメント</a>
</p>

***

> Firebase Realtime Database のチャット、QR コードでの友だち追加、ワンタップのダークモードを備えた Swift 製 iOS チャットアプリ

## 目次

- [特徴](#特徴)
- [アーキテクチャ](#アーキテクチャ)
- [ライセンス](#ライセンス)
- [Author](#author)

## 特徴

> `git clone https://github.com/pardnio/demo-swift-firebase-messaging.git` · [ドキュメント](./doc.ja.md)

- **Firebase リアルタイムチャット** — メッセージは送受信者双方の Realtime Database ノードに書き込まれ、リスナー経由で届くため、開いている会話は常に最新の状態になります。
- **QR コードで友だち追加** — Core Image が自分の UID を QR コードにし、カメラで読み取ると相手のプロフィールが開いてワンタップで友だちに追加できます。
- **アーカイブ付きチャット一覧** — 会話ごとに最後のメッセージ、更新時刻、既読状態を記録し、アーカイブした会話は新着メッセージで一覧に戻ります。
- **コードだけの UIKit** — 同梱の PDExtension が提供するチェーン式 Auto Layout とコンポーネント拡張で、Storyboard を使わずに全画面を組み立てます。
- **ワンタップのダークモード** — 下部メニューでライトとダークを切り替えられ、カラーアセットは両方の配色に対応しています。

## アーキテクチャ

> [詳細なアーキテクチャ](./architecture.ja.md)

```mermaid
graph TB
    App[AppDelegate / SceneDelegate] --> Login[ログイン / 登録]
    Login --> Home[ホームのタブ]
    Home --> Chat[チャットルーム]
    Home --> QR[QR コード / スキャナー]
    Home --> Account[アカウント / アバター]
    Login & Home & Chat & QR & Account --> PDX[PDExtension UI DSL]
    Login --> Auth[(Firebase Auth)]
    Home & Chat & QR & Account --> RTDB[(Firebase Realtime Database)]
```

## ライセンス

このプロジェクトは [GPL-3.0 LICENSE](../LICENSE) の下で公開されています。

## Author

Just [open an issue](https://github.com/pardnio/demo-swift-firebase-messaging/issues/new) to share an idea.

<a href="https://github.com/pardnio/demo-swift-firebase-messaging/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnio/demo-swift-firebase-messaging&cache_bust=2026-12-26" alt="demo-swift-firebase-messaging contributors" />
</a>

***

©️ 2023 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
