# node-jwt-auth - アーキテクチャ

最終更新：2026-12-26

> [README](./README.ja.md) に戻る

## 全体像

```mermaid
graph TB
    Client[クライアント] -->|Cookie / Bearer / X-Refresh-ID / X-Device-ID| App[Express ルート]
    App --> Auth[JWTAuth]
    Auth --> FP[CreateFingerprint]
    Auth --> RID[CreateRefreshId]
    Auth --> JWT[jsonwebtoken ES256]
    Auth --> Redis[(Redis)]
    Auth --> Check[checkUserExists コールバック]
    Auth -->|Set-Cookie / X-New-Access-Token / X-New-Refresh-ID| Client
```

## モジュール：JWTAuth

唯一の公開エントリーポイントです。設定と Redis 接続を static な状態として保持し、トークンの発行、検証、更新、失効を行います。

```mermaid
graph TB
    subgraph JWTAuth
        Init[init] --> State[(config / redisClient)]
        Close[close] --> State
        Create[CreateJWT]
        Verify[VerifyJWT]
        Revoke[RevokeJWT]
        GetAuth[GetAuth 旧形式の結果を変換]
        GetAT[getAccessToken]
        GetRID[getRefreshId]
        GetRD[getRefreshData]
        UpdRD[updateRefreshData]
        Verify --> GetAT
        Verify --> GetRID
        Verify --> GetRD
        Verify --> UpdRD
        Revoke --> GetAT
        Revoke --> GetRID
    end
    Keys[鍵ファイル / PEM] --> Init
    Init --> RedisConn[(Redis 接続)]
    Create --> FPMod[CreateFingerprint]
    Create --> RIDMod[CreateRefreshId]
    UpdRD --> RIDMod
    Verify --> UserCheck[checkUserExists]
    Signal[SIGINT / SIGTERM] --> Close
```

## モジュール：CreateFingerprint

リクエストの特徴からデバイスフィンガープリントを作ります。トークンとリフレッシュデータはこの値に紐付きます。

```mermaid
graph LR
    subgraph CreateFingerprint
        UA[User-Agent] --> OS[getOS]
        UA --> BR[getBrowser]
        UA --> DV[getDevice]
        DID[X-Device-ID / body.deviceId] --> Data
        OS --> Data[フィンガープリント JSON]
        BR --> Data
        DV --> Data
        Data --> Hash[SHA-256 hex]
    end
    Session[req.session.fp] -.あれば優先.-> Hash
```

## モジュール：CreateRefreshId

ユーザー情報、フィンガープリント、発行時刻からリフレッシュ ID を作ります。

```mermaid
graph LR
    subgraph CreateRefreshId
        User[AuthData] --> Payload[data + fp + issued_at]
        FP[フィンガープリント] --> Payload
        Payload --> Hash[SHA-256 hex]
    end
    Hash --> Key[Redis キー refresh:id]
```

## モジュール：型

```mermaid
classDiagram
    class Config {
        +string publicKeyPath
        +string privateKeyPath
        +string publicKey
        +string privateKey
        +number accessTokenExpires
        +number refreshTokenExpires
        +boolean isProd
        +string domain
        +redis
        +checkUserExists(userId) Promise~boolean~
        +string AccessTokenCookieKey
        +string RefreshTokenCookieKey
    }
    class AuthData {
        +string id
        +string name
        +string email
        +string thumbnail
        +number level
        +string role
        +string[] scope
    }
    class JWTPayload {
        +string fp
        +string refresh_id
    }
    class RefreshData {
        +AuthData data
        +number version
        +string fp
        +Date expires_at
        +Date issued_at
    }
    class VerifyResult {
        +AuthData data
        +boolean isAuth
        +boolean isError
        +boolean isGuest
    }
    class TokenResult {
        +string token
        +string refresh_id
    }
    AuthData <|-- JWTPayload
    RefreshData *-- AuthData
    VerifyResult o-- AuthData
```

## データの流れ

### 発行（CreateJWT）

```mermaid
sequenceDiagram
    participant C as クライアント
    participant A as JWTAuth
    participant F as CreateFingerprint
    participant R as Redis
    C->>A: POST /login（認証情報は確認済み）
    A->>F: フィンガープリントを計算
    F-->>A: fp
    A->>A: CreateRefreshId(user, fp)
    A->>A: ES256 アクセストークンに署名（fp、refresh_id を含む）
    A->>R: SETEX refresh:id (version=1)
    A-->>C: Set-Cookie access_token / refresh_id + TokenResult
```

### 検証と更新（VerifyJWT）

```mermaid
sequenceDiagram
    participant C as クライアント
    participant A as JWTAuth
    participant R as Redis
    participant U as checkUserExists
    C->>A: リクエスト（アクセストークン / リフレッシュ ID）
    A->>R: GET revoke:token
    alt 失効済み
        A-->>C: ゲスト
    else アクセストークンが有効でフィンガープリントが一致
        A-->>C: isAuth + data
    else 期限切れ、またはリフレッシュ ID のみ
        A->>R: GET refresh:id、フィンガープリントを照合
        A->>R: TTL refresh:id、version + 1
        opt version > 5 または TTL < 有効期間の半分
            A->>R: 古いキーを SETEX 5 秒
            A->>A: 新しいリフレッシュ ID、version を 0 に戻す
        end
        A->>R: SETEX refresh:id
        A->>U: ユーザーは存在するか
        alt 存在しない
            A-->>C: ゲスト
        else 存在する
            A-->>C: 新しいトークン（Set-Cookie + X-New-*）+ isAuth
        end
    end
```

### 失効（RevokeJWT）

```mermaid
sequenceDiagram
    participant C as クライアント
    participant A as JWTAuth
    participant R as Redis
    C->>A: POST /logout
    A-->>C: 両方の cookie を消去
    A->>R: GET refresh:id
    A->>R: SETEX refresh:id 5 秒
    A->>R: SETEX revoke:token (accessTokenExpires)
```

## 状態遷移

### リフレッシュ ID のライフサイクル

```mermaid
stateDiagram-v2
    [*] --> Active: CreateJWT (version=1)
    Active --> Active: 更新（version + 1）
    Active --> Grace: version > 5 または TTL < 半分
    Grace --> [*]: 5 秒後に期限切れ
    Active --> Grace: RevokeJWT
    Active --> [*]: refreshTokenExpires に到達
    note right of Grace: ローテーション時は新しい Active のリフレッシュ ID も作成
```

### 検証結果

```mermaid
stateDiagram-v2
    [*] --> CheckBlacklist
    CheckBlacklist --> Guest: 失効済み
    CheckBlacklist --> ReadToken
    ReadToken --> Guest: トークンなし
    ReadToken --> VerifySignature
    VerifySignature --> Authenticated: 有効でフィンガープリントが一致
    VerifySignature --> Error: フィンガープリントの不一致または不正な署名
    VerifySignature --> Refresh: jwt expired
    ReadToken --> Refresh: リフレッシュ ID のみ
    Refresh --> Authenticated: 成功
    Refresh --> Error: リフレッシュデータなし
    Refresh --> Guest: ユーザーなし
```

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
