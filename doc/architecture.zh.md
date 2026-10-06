# node-jwt-auth - 架構

最後更新：2026-10-07

> 返回 [README](./README.zh.md)

## 概覽

```mermaid
graph TB
    Client[客戶端] -->|Cookie / Bearer / X-Refresh-ID / X-Device-ID| App[Express 路由]
    App --> Auth[JWTAuth]
    Auth --> FP[CreateFingerprint 裝置指紋]
    Auth --> RID[CreateRefreshId]
    Auth --> JWT[jsonwebtoken ES256]
    Auth --> Redis[(Redis)]
    Auth --> Check[checkUserExists 回呼]
    Auth -->|Set-Cookie / X-New-Access-Token / X-New-Refresh-ID| Client
```

## Module: JWTAuth

對外唯一入口，以 static 狀態保存設定與 Redis 連線，提供簽發、驗證、續期與撤銷。

```mermaid
graph TB
    subgraph JWTAuth
        Init[init] --> State[(config / redisClient)]
        Close[close] --> State
        Create[CreateJWT]
        Verify[VerifyJWT]
        Revoke[RevokeJWT]
        GetAuth[GetAuth 舊版結果轉換]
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
    Keys[金鑰檔案 / PEM] --> Init
    Init --> RedisConn[(Redis 連線)]
    Create --> FPMod[CreateFingerprint]
    Create --> RIDMod[CreateRefreshId]
    UpdRD --> RIDMod
    Verify --> UserCheck[checkUserExists]
    Signal[SIGINT / SIGTERM] --> Close
```

## Module: CreateFingerprint

依請求特徵產生裝置指紋，作為 Token 與 Refresh 資料的綁定依據。

```mermaid
graph LR
    subgraph CreateFingerprint
        UA[User-Agent] --> OS[getOS]
        UA --> BR[getBrowser]
        UA --> DV[getDevice]
        DID[X-Device-ID / body.deviceId] --> Data
        OS --> Data[指紋資料 JSON]
        BR --> Data
        DV --> Data
        Data --> Hash[SHA-256 hex]
    end
    Session[req.session.fp] -.存在時取代.-> Hash
```

## Module: CreateRefreshId

以使用者資料、指紋與簽發時間產生 Refresh ID。

```mermaid
graph LR
    subgraph CreateRefreshId
        User[AuthData] --> Payload[資料 + fp + issued_at]
        FP[指紋] --> Payload
        Payload --> Hash[SHA-256 hex]
    end
    Hash --> Key[Redis 鍵 refresh:id]
```

## Module: 型別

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

## 資料流

### 簽發（CreateJWT）

```mermaid
sequenceDiagram
    participant C as 客戶端
    participant A as JWTAuth
    participant F as CreateFingerprint
    participant R as Redis
    C->>A: POST /login（已驗證帳密）
    A->>F: 計算指紋
    F-->>A: fp
    A->>A: CreateRefreshId(user, fp)
    A->>A: 以 ES256 簽發 Access Token（含 fp、refresh_id）
    A->>R: SETEX refresh:id（version=1）
    A-->>C: Set-Cookie access_token / refresh_id + TokenResult
```

### 驗證與續期（VerifyJWT）

```mermaid
sequenceDiagram
    participant C as 客戶端
    participant A as JWTAuth
    participant R as Redis
    participant U as checkUserExists
    C->>A: 請求（Access Token / Refresh ID）
    A->>R: GET revoke:token
    alt 已撤銷
        A-->>C: 訪客
    else Access Token 有效且指紋相符
        A-->>C: isAuth + data
    else 過期或僅有 Refresh ID
        A->>R: GET refresh:id，比對指紋
        A->>R: TTL refresh:id，version + 1
        opt version > 5 或 TTL < 壽命一半
            A->>R: 舊鍵 SETEX 5 秒
            A->>A: 產生新 Refresh ID，version 歸零
        end
        A->>R: SETEX refresh:id
        A->>U: 使用者是否存在
        alt 不存在
            A-->>C: 訪客
        else 存在
            A-->>C: 新 Token（Set-Cookie + X-New-*）+ isAuth
        end
    end
```

### 撤銷（RevokeJWT）

```mermaid
sequenceDiagram
    participant C as 客戶端
    participant A as JWTAuth
    participant R as Redis
    C->>A: POST /logout
    A-->>C: 清除兩個 cookie
    A->>R: GET refresh:id
    A->>R: SETEX refresh:id 5 秒
    A->>R: SETEX revoke:token（accessTokenExpires）
```

## 狀態機

### Refresh ID 生命週期

```mermaid
stateDiagram-v2
    [*] --> 有效: CreateJWT（version=1）
    有效 --> 有效: 續期（version + 1）
    有效 --> 寬限期: version > 5 或剩餘 TTL < 一半
    寬限期 --> [*]: 5 秒後過期
    有效 --> 寬限期: RevokeJWT
    有效 --> [*]: refreshTokenExpires 到期
    note right of 寬限期: 輪替時同時產生新的有效 Refresh ID
```

### 驗證結果

```mermaid
stateDiagram-v2
    [*] --> 檢查黑名單
    檢查黑名單 --> 訪客: 已撤銷
    檢查黑名單 --> 讀取Token
    讀取Token --> 訪客: 無 Token
    讀取Token --> 驗證簽章
    驗證簽章 --> 已登入: 有效且指紋相符
    驗證簽章 --> 異常: 指紋不符或簽章無效
    驗證簽章 --> 續期: jwt expired
    讀取Token --> 續期: 僅有 Refresh ID
    續期 --> 已登入: 成功
    續期 --> 異常: Refresh 資料不存在
    續期 --> 訪客: 使用者不存在
```

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
