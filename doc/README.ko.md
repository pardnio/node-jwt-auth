최종 업데이트: 2026-12-26

> [!NOTE]
> 이 README는 [SKILL](https://github.com/agenvoy/skill-readme-generate)로 생성되었습니다.

> [!WARNING]
> **2026-10-30에 보관 처리되었습니다.** node-jwt-auth는 더 이상 유지보수되지 않으며 최종 릴리스는 `0.1.10`입니다. `npm install @pardnchiu/jwt-auth` 명령은 계속 사용할 수 있지만 새 기능, 버그 수정, 보안 업데이트는 배포되지 않고 issue와 pull request도 더 이상 받지 않습니다.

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
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="https://node-jwt-auth.pardn.io/ko/">문서</a>
</p>

***

> 리프레시 토큰 로테이션, 기기 핑거프린트 연결, Redis 기반 폐기를 갖춘 Express용 Node.js JWT 인증 라이브러리

## 목차

- [기능](#기능)
- [아키텍처](#아키텍처)
- [라이선스](#라이선스)
- [Author](#author)

## 기능

> `npm install @pardnchiu/jwt-auth` · [전체 문서](./doc.ko.md)

- **이중 토큰 자동 갱신** — 액세스 토큰이 만료되면 같은 요청 안에서 리프레시 ID로 ES256 토큰을 다시 발급해 쿠키와 헤더로 돌려주므로 사용자가 다시 로그인할 필요가 없습니다.
- **기기 핑거프린트 연결** — 토큰은 OS, 브라우저, 기기 종류, Device ID로 만든 SHA-256 핑거프린트에 연결되므로 다른 기기에서 재사용된 토큰은 의심스러운 요청으로 표시됩니다.
- **리프레시 ID 자동 로테이션** — 5번 갱신하거나 남은 유효 기간이 절반 아래로 떨어지면 리프레시 ID를 다시 발급하며, 이전 ID는 동시 요청을 위해 5초 동안 유효합니다.
- **Redis 폐기 블랙리스트** — 로그아웃하면 액세스 토큰을 Redis 블랙리스트에 기록합니다. TTL이 토큰의 유효 기간과 같아 오래된 기록은 저절로 정리됩니다.
- **세 가지 상태의 검증 결과** — 검증할 때마다 인증됨, 이상, 게스트 상태를 한 번에 알려 주므로 오류 문자열을 파싱하지 않고 라우트에서 401과 400을 나눌 수 있습니다.

## 아키텍처

> [전체 아키텍처](./architecture.ko.md)

```mermaid
graph TB
    Client[클라이언트] -->|Cookie / Bearer / X-Refresh-ID| App[Express 라우트]
    App --> Auth[JWTAuth]
    Auth --> FP[CreateFingerprint]
    Auth --> RID[CreateRefreshId]
    Auth --> JWT[jsonwebtoken ES256]
    Auth --> Redis[(Redis refresh / revoke)]
    Auth --> Check[checkUserExists 콜백]
    Auth -->|Set-Cookie / X-New-*| Client
```

## 라이선스

이 프로젝트는 [MIT LICENSE](../LICENSE)로 배포됩니다.

## Author

Just [open an issue](https://github.com/pardnio/node-jwt-auth/issues/new) to share an idea.

<a href="https://github.com/pardnio/node-jwt-auth/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnio/node-jwt-auth&cache_bust=2026-12-26" alt="node-jwt-auth contributors" />
</a>

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
