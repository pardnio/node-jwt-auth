最終更新：2026-12-26

> [!NOTE]
> この README は [SKILL](https://github.com/agenvoy/skill-readme-generate) によって生成されました。

> [!WARNING]
> **2026-10-30 にアーカイブしました。** node-jwt-auth の保守は終了しています。最終リリースは `0.1.10` です。`npm install @pardnchiu/jwt-auth` は引き続き利用できますが、新機能、バグ修正、セキュリティ更新は公開されず、issue と pull request も受け付けません。

***

<p align="center">
<strong>DUAL-TOKEN JWT AUTH BOUND TO EVERY DEVICE!</strong>
</p>

<p align="center">
<a href="https://www.npmjs.com/package/@pardnchiu/jwt-auth"><img src="https://img.shields.io/npm/v/@pardnchiu/jwt-auth?include_prereleases&style=for-the-badge" alt="npm"></a>
<a href="https://www.jsdelivr.com/package/npm/@pardnchiu/jwt-auth"><img src="https://img.shields.io/jsdelivr/npm/hm/@pardnchiu/jwt-auth?include_prereleases&style=for-the-badge" alt="Downloads"></a>
<a href="https://www.npmjs.com/package/@pardnchiu/jwt-auth"><img src="https://img.shields.io/npm/l/@pardnchiu/jwt-auth?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <strong>日本語</strong> · <a href="./README.ko.md">한국어</a> · <a href="https://node-jwt-auth.pardn.io/ja/">ドキュメント</a>
</p>

***

> リフレッシュトークンのローテーション、デバイスフィンガープリントとの紐付け、Redis による失効を備えた Express 向け Node.js JWT 認証ライブラリ

## 目次

- [機能](#機能)
- [アーキテクチャ](#アーキテクチャ)
- [ライセンス](#ライセンス)
- [Author](#author)

## 機能

> `npm install @pardnchiu/jwt-auth` · [ドキュメント](./doc.ja.md)

- **2 種類のトークンによる自動更新** — アクセストークンが期限切れになると、同じリクエスト内でリフレッシュ ID から ES256 トークンを再発行し、cookie とヘッダーに書き戻すため、ユーザーは再ログインが不要です。
- **デバイスフィンガープリントとの紐付け** — トークンは OS、ブラウザー、デバイスの種類、Device ID から作る SHA-256 フィンガープリントに紐付くため、別のデバイスで使われたトークンは疑わしいリクエストと判定されます。
- **リフレッシュ ID の自動ローテーション** — 5 回更新するか残りの有効期間が半分を切ると、リフレッシュ ID を再発行します。古い ID は同時リクエストに備えて 5 秒間だけ有効です。
- **Redis の失効ブラックリスト** — ログアウト時にアクセストークンを Redis のブラックリストに登録します。TTL はトークンの有効期間と同じなので、古い記録は自動的に消えます。
- **3 状態の検証結果** — 検証のたびに認証済み、異常、ゲストの状態をまとめて返すため、エラー文字列を解析せずにルートで 401 と 400 を分けられます。

## アーキテクチャ

> [アーキテクチャの詳細](./architecture.ja.md)

```mermaid
graph TB
    Client[クライアント] -->|Cookie / Bearer / X-Refresh-ID| App[Express ルート]
    App --> Auth[JWTAuth]
    Auth --> FP[CreateFingerprint]
    Auth --> RID[CreateRefreshId]
    Auth --> JWT[jsonwebtoken ES256]
    Auth --> Redis[(Redis refresh / revoke)]
    Auth --> Check[checkUserExists コールバック]
    Auth -->|Set-Cookie / X-New-*| Client
```

## ライセンス

このプロジェクトは [MIT LICENSE](../LICENSE) で公開しています。

## Author

Just [open an issue](https://github.com/pardnio/node-jwt-auth/issues/new) to share an idea.

<a href="https://github.com/pardnio/node-jwt-auth/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnio/node-jwt-auth&cache_bust=2026-12-26" alt="node-jwt-auth contributors" />
</a>

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
