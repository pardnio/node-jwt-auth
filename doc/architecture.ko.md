# node-jwt-auth - 아키텍처

최종 업데이트: 2026-12-26

> [README](./README.ko.md)로 돌아가기

## 개요

```mermaid
graph TB
    Client[클라이언트] -->|Cookie / Bearer / X-Refresh-ID / X-Device-ID| App[Express 라우트]
    App --> Auth[JWTAuth]
    Auth --> FP[CreateFingerprint]
    Auth --> RID[CreateRefreshId]
    Auth --> JWT[jsonwebtoken ES256]
    Auth --> Redis[(Redis)]
    Auth --> Check[checkUserExists 콜백]
    Auth -->|Set-Cookie / X-New-Access-Token / X-New-Refresh-ID| Client
```

## 모듈: JWTAuth

유일한 공개 진입점입니다. 설정과 Redis 연결을 static 상태로 보관하고 토큰의 발급, 검증, 갱신, 폐기를 처리합니다.

```mermaid
graph TB
    subgraph JWTAuth
        Init[init] --> State[(config / redisClient)]
        Close[close] --> State
        Create[CreateJWT]
        Verify[VerifyJWT]
        Revoke[RevokeJWT]
        GetAuth[GetAuth 이전 방식 결과 변환]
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
    Keys[키 파일 / PEM] --> Init
    Init --> RedisConn[(Redis 연결)]
    Create --> FPMod[CreateFingerprint]
    Create --> RIDMod[CreateRefreshId]
    UpdRD --> RIDMod
    Verify --> UserCheck[checkUserExists]
    Signal[SIGINT / SIGTERM] --> Close
```

## 모듈: CreateFingerprint

요청의 특징으로 기기 핑거프린트를 만듭니다. 토큰과 리프레시 데이터는 이 값에 연결됩니다.

```mermaid
graph LR
    subgraph CreateFingerprint
        UA[User-Agent] --> OS[getOS]
        UA --> BR[getBrowser]
        UA --> DV[getDevice]
        DID[X-Device-ID / body.deviceId] --> Data
        OS --> Data[핑거프린트 JSON]
        BR --> Data
        DV --> Data
        Data --> Hash[SHA-256 hex]
    end
    Session[req.session.fp] -.있으면 우선.-> Hash
```

## 모듈: CreateRefreshId

사용자 정보, 핑거프린트, 발급 시각으로 리프레시 ID를 만듭니다.

```mermaid
graph LR
    subgraph CreateRefreshId
        User[AuthData] --> Payload[data + fp + issued_at]
        FP[핑거프린트] --> Payload
        Payload --> Hash[SHA-256 hex]
    end
    Hash --> Key[Redis 키 refresh:id]
```

## 모듈: 타입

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

## 데이터 흐름

### 발급(CreateJWT)

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant A as JWTAuth
    participant F as CreateFingerprint
    participant R as Redis
    C->>A: POST /login(자격 증명 확인됨)
    A->>F: 핑거프린트 계산
    F-->>A: fp
    A->>A: CreateRefreshId(user, fp)
    A->>A: ES256 액세스 토큰 서명(fp, refresh_id 포함)
    A->>R: SETEX refresh:id (version=1)
    A-->>C: Set-Cookie access_token / refresh_id + TokenResult
```

### 검증과 갱신(VerifyJWT)

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant A as JWTAuth
    participant R as Redis
    participant U as checkUserExists
    C->>A: 요청(액세스 토큰 / 리프레시 ID)
    A->>R: GET revoke:token
    alt 폐기됨
        A-->>C: 게스트
    else 액세스 토큰이 유효하고 핑거프린트 일치
        A-->>C: isAuth + data
    else 만료 또는 리프레시 ID만
        A->>R: GET refresh:id, 핑거프린트 비교
        A->>R: TTL refresh:id, version + 1
        opt version > 5 또는 TTL < 유효 기간의 절반
            A->>R: 이전 키 SETEX 5초
            A->>A: 새 리프레시 ID, version을 0으로 초기화
        end
        A->>R: SETEX refresh:id
        A->>U: 사용자 존재 여부 확인
        alt 없음
            A-->>C: 게스트
        else 있음
            A-->>C: 새 토큰(Set-Cookie + X-New-*) + isAuth
        end
    end
```

### 폐기(RevokeJWT)

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant A as JWTAuth
    participant R as Redis
    C->>A: POST /logout
    A-->>C: 두 쿠키 모두 삭제
    A->>R: GET refresh:id
    A->>R: SETEX refresh:id 5초
    A->>R: SETEX revoke:token (accessTokenExpires)
```

## 상태 머신

### 리프레시 ID 수명 주기

```mermaid
stateDiagram-v2
    [*] --> Active: CreateJWT (version=1)
    Active --> Active: 갱신(version + 1)
    Active --> Grace: version > 5 또는 TTL < 절반
    Grace --> [*]: 5초 후 만료
    Active --> Grace: RevokeJWT
    Active --> [*]: refreshTokenExpires 도달
    note right of Grace: 로테이션 시 새 Active 리프레시 ID도 생성
```

### 검증 결과

```mermaid
stateDiagram-v2
    [*] --> CheckBlacklist
    CheckBlacklist --> Guest: 폐기됨
    CheckBlacklist --> ReadToken
    ReadToken --> Guest: 토큰 없음
    ReadToken --> VerifySignature
    VerifySignature --> Authenticated: 유효하고 핑거프린트 일치
    VerifySignature --> Error: 핑거프린트 불일치 또는 잘못된 서명
    VerifySignature --> Refresh: jwt expired
    ReadToken --> Refresh: 리프레시 ID만
    Refresh --> Authenticated: 성공
    Refresh --> Error: 리프레시 데이터 없음
    Refresh --> Guest: 사용자 없음
```

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
