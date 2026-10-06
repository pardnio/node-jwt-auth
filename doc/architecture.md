# node-jwt-auth - Architecture

Last updated: 2026-10-07

> Back to [README](../README.md)

## Overview

```mermaid
graph TB
    Client[Client] -->|Cookie / Bearer / X-Refresh-ID / X-Device-ID| App[Express Route]
    App --> Auth[JWTAuth]
    Auth --> FP[CreateFingerprint]
    Auth --> RID[CreateRefreshId]
    Auth --> JWT[jsonwebtoken ES256]
    Auth --> Redis[(Redis)]
    Auth --> Check[checkUserExists callback]
    Auth -->|Set-Cookie / X-New-Access-Token / X-New-Refresh-ID| Client
```

## Module: JWTAuth

The single public entry point; it holds config and the Redis connection as static state and handles issuing, verifying, refreshing, and revoking tokens.

```mermaid
graph TB
    subgraph JWTAuth
        Init[init] --> State[(config / redisClient)]
        Close[close] --> State
        Create[CreateJWT]
        Verify[VerifyJWT]
        Revoke[RevokeJWT]
        GetAuth[GetAuth legacy result adapter]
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
    Keys[Key files / PEM] --> Init
    Init --> RedisConn[(Redis connection)]
    Create --> FPMod[CreateFingerprint]
    Create --> RIDMod[CreateRefreshId]
    UpdRD --> RIDMod
    Verify --> UserCheck[checkUserExists]
    Signal[SIGINT / SIGTERM] --> Close
```

## Module: CreateFingerprint

Derives a device fingerprint from request traits; tokens and refresh data are bound to it.

```mermaid
graph LR
    subgraph CreateFingerprint
        UA[User-Agent] --> OS[getOS]
        UA --> BR[getBrowser]
        UA --> DV[getDevice]
        DID[X-Device-ID / body.deviceId] --> Data
        OS --> Data[Fingerprint JSON]
        BR --> Data
        DV --> Data
        Data --> Hash[SHA-256 hex]
    end
    Session[req.session.fp] -.overrides when present.-> Hash
```

## Module: CreateRefreshId

Generates a Refresh ID from user data, fingerprint, and issue time.

```mermaid
graph LR
    subgraph CreateRefreshId
        User[AuthData] --> Payload[data + fp + issued_at]
        FP[Fingerprint] --> Payload
        Payload --> Hash[SHA-256 hex]
    end
    Hash --> Key[Redis key refresh:id]
```

## Module: Types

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

## Data Flow

### Issue (CreateJWT)

```mermaid
sequenceDiagram
    participant C as Client
    participant A as JWTAuth
    participant F as CreateFingerprint
    participant R as Redis
    C->>A: POST /login (credentials verified)
    A->>F: Compute fingerprint
    F-->>A: fp
    A->>A: CreateRefreshId(user, fp)
    A->>A: Sign ES256 Access Token (with fp, refresh_id)
    A->>R: SETEX refresh:id (version=1)
    A-->>C: Set-Cookie access_token / refresh_id + TokenResult
```

### Verify and Refresh (VerifyJWT)

```mermaid
sequenceDiagram
    participant C as Client
    participant A as JWTAuth
    participant R as Redis
    participant U as checkUserExists
    C->>A: Request (Access Token / Refresh ID)
    A->>R: GET revoke:token
    alt Revoked
        A-->>C: Guest
    else Access Token valid and fingerprint matches
        A-->>C: isAuth + data
    else Expired or Refresh ID only
        A->>R: GET refresh:id, compare fingerprint
        A->>R: TTL refresh:id, version + 1
        opt version > 5 or TTL < half lifetime
            A->>R: SETEX old key 5 seconds
            A->>A: New Refresh ID, version reset to 0
        end
        A->>R: SETEX refresh:id
        A->>U: Does the user exist
        alt Missing
            A-->>C: Guest
        else Exists
            A-->>C: New tokens (Set-Cookie + X-New-*) + isAuth
        end
    end
```

### Revoke (RevokeJWT)

```mermaid
sequenceDiagram
    participant C as Client
    participant A as JWTAuth
    participant R as Redis
    C->>A: POST /logout
    A-->>C: Clear both cookies
    A->>R: GET refresh:id
    A->>R: SETEX refresh:id 5 seconds
    A->>R: SETEX revoke:token (accessTokenExpires)
```

## State Machine

### Refresh ID Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Active: CreateJWT (version=1)
    Active --> Active: Refresh (version + 1)
    Active --> Grace: version > 5 or TTL < half
    Grace --> [*]: Expires after 5 seconds
    Active --> Grace: RevokeJWT
    Active --> [*]: refreshTokenExpires reached
    note right of Grace: Rotation also creates a new Active Refresh ID
```

### Verification Result

```mermaid
stateDiagram-v2
    [*] --> CheckBlacklist
    CheckBlacklist --> Guest: Revoked
    CheckBlacklist --> ReadToken
    ReadToken --> Guest: No token
    ReadToken --> VerifySignature
    VerifySignature --> Authenticated: Valid and fingerprint matches
    VerifySignature --> Error: Fingerprint mismatch or invalid signature
    VerifySignature --> Refresh: jwt expired
    ReadToken --> Refresh: Refresh ID only
    Refresh --> Authenticated: Success
    Refresh --> Error: Refresh data missing
    Refresh --> Guest: User missing
```

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
