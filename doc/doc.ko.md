# node-jwt-auth - 문서

최종 업데이트: 2026-12-26

> [README](./README.ko.md)로 돌아가기

## 사전 요구 사항

- Node.js 20 이상(`package.json`의 `engines`)
- Express 4.18 이상(peer dependency)
- Redis 서버(리프레시 데이터와 폐기 블랙리스트 저장)
- `cookie-parser` 또는 동등한 미들웨어. 패키지는 `req.cookies`에서 토큰을 읽지만 Express는 기본적으로 쿠키를 파싱하지 않습니다
- EC P-256 키 쌍. 서명 알고리즘은 ES256으로 고정되어 있습니다

## 설치

### npm 사용

```bash
npm install @pardnchiu/jwt-auth
```

### 소스에서 빌드

```bash
git clone https://github.com/pardnio/node-jwt-auth.git
cd node-jwt-auth
npm install
npm run build
```

빌드 결과는 `dist/`에 출력됩니다.

### ES256 키 생성

```bash
mkdir -p keys
openssl ecparam -name prime256v1 -genkey -noout -out keys/private.pem
openssl ec -in keys/private.pem -pubout -out keys/public.pem
```

## 설정

`JWTAuth.init()` 메서드는 `Config` 객체를 받습니다. 환경 변수는 없습니다.

| 항목 | 타입 | 필수 | 기본값 | 설명 |
|---|---|---|---|---|
| `privateKeyPath` | `string` | 둘 중 하나 | — | 개인 키 파일 경로. `privateKey` 값보다 우선합니다 |
| `privateKey` | `string` | 둘 중 하나 | — | 개인 키 PEM 내용 |
| `publicKeyPath` | `string` | 둘 중 하나 | — | 공개 키 파일 경로. `publicKey` 값보다 우선합니다 |
| `publicKey` | `string` | 둘 중 하나 | — | 공개 키 PEM 내용 |
| `accessTokenExpires` | `number` | 예 | — | 액세스 토큰의 유효 기간(초). 폐기 블랙리스트의 TTL로도 쓰입니다 |
| `refreshTokenExpires` | `number` | 예 | — | 리프레시 ID의 유효 기간(초) |
| `isProd` | `boolean` | 예 | — | `true`: 쿠키에 `domain=<domain>`, `SameSite=None`, `Secure` 적용. `false`: `domain=localhost`, `SameSite=Lax` 적용 |
| `domain` | `string` | 아니요 | — | `isProd` 값이 `true`일 때의 쿠키 도메인. 생략하면 호스트 전용 쿠키가 됩니다 |
| `redis.host` | `string` | 예 | `localhost` | Redis 호스트 |
| `redis.port` | `number` | 예 | `6379` | Redis 포트 |
| `redis.password` | `string` | 아니요 | — | Redis 비밀번호 |
| `redis.db` | `number` | 아니요 | `0` | Redis 데이터베이스 번호 |
| `checkUserExists` | `(userId: string) => Promise<boolean>` | 예 | — | 갱신할 때 사용자가 여전히 존재하는지 확인합니다. `false` 반환 시 게스트 결과가 됩니다 |
| `AccessTokenCookieKey` | `string` | 아니요 | `access_token` | 액세스 토큰 쿠키 이름 |
| `RefreshTokenCookieKey` | `string` | 아니요 | `refresh_id` | 리프레시 ID 쿠키 이름 |

> `AccessTokenCookieKey`와 `RefreshTokenCookieKey`는 타입상 필수이지만 실행 시 기본값이 채워집니다. TypeScript 프로젝트에서는 명시적으로 전달하세요.

## 사용법

### 기본: 초기화

```typescript
import express from "express";
import cookieParser from "cookie-parser";
import { JWTAuth } from "@pardnchiu/jwt-auth";

const app = express();
app.use(express.json());
app.use(cookieParser());

async function bootstrap() {
  try {
    await JWTAuth.init({
      privateKeyPath: "./keys/private.pem",
      publicKeyPath: "./keys/public.pem",
      accessTokenExpires: 900,
      refreshTokenExpires: 604800,
      isProd: false,
      domain: "example.com",
      AccessTokenCookieKey: "access_token",
      RefreshTokenCookieKey: "refresh_id",
      redis: { host: "localhost", port: 6379 },
      checkUserExists: async (userId: string): Promise<boolean> => {
        // 데이터베이스를 조회해 사용자가 여전히 존재하는지 확인
        return true;
      },
    });
  } catch (err) {
    // 키 누락 또는 Redis 연결 실패
    console.error(err);
    process.exit(1);
  }

  app.listen(3000);
}

bootstrap();
```

> 패키지를 가져오면 `SIGINT`와 `SIGTERM` 핸들러가 등록되며, `JWTAuth.close()` 호출 후 프로세스를 종료합니다.

### 로그인: 토큰 발급

```typescript
import { Request, Response } from "express";
import { JWTAuth, AuthData } from "@pardnchiu/jwt-auth";

app.post("/login", async (req: Request, res: Response) => {
  // 자격 증명을 확인한 뒤
  const user: AuthData = {
    id: "user123",
    name: "John",
    email: "john@example.com",
    role: "user",
    level: 1,
    scope: ["read", "write"],
  };

  try {
    // access_token과 refresh_id 쿠키를 자동으로 설정
    const { token, refresh_id } = await JWTAuth.CreateJWT(req, res, user);
    res.json({ token, refresh_id });
  } catch (err) {
    res.status(500).json({ error: (err as Error).message });
  }
});
```

### 검증: 라우트 보호 미들웨어

```typescript
import { NextFunction, Request, Response } from "express";
import { JWTAuth } from "@pardnchiu/jwt-auth";

async function requireAuth(req: Request, res: Response, next: NextFunction) {
  try {
    const result = await JWTAuth.VerifyJWT(req, res);

    if (!result.isAuth) {
      // isError: 핑거프린트 불일치, 잘못된 토큰 등 의심스러운 요청. 그 외에는 일반 게스트
      return res.status(result.isError ? 400 : 401).json({
        error: result.isError ? "Bad Request" : "Unauthorized",
      });
    }

    res.locals.user = result.data;
    next();
  } catch (err) {
    // JWTAuth.init()을 호출하지 않음
    res.status(500).json({ error: (err as Error).message });
  }
}

app.get("/me", requireAuth, (req, res) => {
  res.json({ user: res.locals.user });
});
```

### 로그아웃: 토큰 폐기

```typescript
app.post("/logout", async (req: Request, res: Response) => {
  try {
    // 쿠키를 지우고 리프레시 ID를 5초로 줄이며 액세스 토큰을 블랙리스트에 추가
    await JWTAuth.RevokeJWT(req, res);
    res.json({ message: "Successfully logged out" });
  } catch (err) {
    res.status(500).json({ error: (err as Error).message });
  }
});
```

### 고급: 브라우저 외 클라이언트

모바일 앱처럼 쿠키를 쓰지 않는 클라이언트는 토큰을 헤더로 보내고 갱신된 값을 응답 헤더에서 받습니다.

```typescript
async function callApi(state: { accessToken: string; refreshId: string; deviceId: string }) {
  const res = await fetch("https://api.example.com/me", {
    headers: {
      Authorization: `Bearer ${state.accessToken}`,
      "X-Refresh-ID": state.refreshId,
      // 핑거프린트의 일부. 로그인할 때와 같은 값이어야 함
      "X-Device-ID": state.deviceId,
    },
  });

  // 갱신이 일어나면 서버가 새 토큰을 반환
  const newToken = res.headers.get("X-New-Access-Token");
  const newRefreshId = res.headers.get("X-New-Refresh-ID");
  if (newToken) state.accessToken = newToken;
  if (newRefreshId) state.refreshId = newRefreshId;

  if (!res.ok) {
    throw new Error(`HTTP ${res.status}`);
  }
  return res.json();
}
```

### 고급: 세션 핑거프린트 재사용

`req.session.fp` 값이 있으면(예: `express-session` 패키지로 계산해 저장한 경우) 모든 API가 요청 헤더로 다시 계산하지 않고 그 값을 사용합니다.

## API 레퍼런스

### JWTAuth

모두 static 메서드입니다. 생성자가 private이므로 클래스를 인스턴스화할 수 없습니다.

| 메서드 | 시그니처 | 설명 |
|---|---|---|
| `init` | `init(config: Config): Promise<void>` | 키를 읽고 쿠키 이름의 기본값을 적용한 뒤 Redis에 연결합니다. 키가 없거나 연결에 실패하면 예외를 던집니다 |
| `close` | `close(): Promise<void>` | Redis 연결을 끊습니다 |
| `CreateJWT` | `CreateJWT(req: Request, res: Response, user: AuthData): Promise<TokenResult>` | 액세스 토큰에 서명하고 리프레시 데이터를 저장한 뒤 두 쿠키를 설정합니다 |
| `VerifyJWT` | `VerifyJWT(req: Request, res: Response): Promise<VerifyResult>` | 토큰을 검증합니다. 만료되었으면 갱신해 쿠키와 `X-New-*` 헤더에 돌려줍니다. 초기화하지 않았거나 Redis 블랙리스트 조회가 실패하면 예외를 던집니다 |
| `RevokeJWT` | `RevokeJWT(req: Request, res: Response, refresh_id?: string): Promise<void>` | 쿠키를 지우고 리프레시 데이터의 TTL을 5초로 줄이며 액세스 토큰을 블랙리스트에 넣습니다. 리프레시 ID가 없으면 아무 작업 없이 반환합니다. Redis 오류는 기록만 하고 예외를 던지지 않습니다 |
| `GetAuth` | `GetAuth(auth: AuthData \| number)` | 이전 방식의 결과(`AuthData` 또는 `400`/`401`)를 `{ ...data, isAuth, isError, isGuest }` 형태로 변환합니다 |

### VerifyResult 읽는 법

| 상황 | `isAuth` | `isError` | `isGuest` | `data` |
|---|---|---|---|---|
| 유효한 액세스 토큰 | `true` | `false` | `false` | 사용자 정보 |
| 만료되었으나 갱신 성공 | `true` | `false` | `false` | 사용자 정보 |
| 토큰 없음, 폐기됨, 사용자 없음, 리프레시 데이터의 핑거프린트 불일치 | `false` | `false` | `true` | — |
| 액세스 토큰의 핑거프린트 불일치, 잘못된 서명, 리프레시 데이터 없음 | `false` | `true` | `true` | — |

### 타입

```typescript
interface AuthData {
  id: string;
  name: string;
  email: string;
  thumbnail?: string;
  level?: number;
  role?: string;
  scope?: string[];
}

interface VerifyResult {
  data?: AuthData;
  isAuth: boolean;
  isError: boolean;
  isGuest: boolean;
}

interface TokenResult {
  token: string;
  refresh_id: string;
}

interface RefreshData {
  data: AuthData;
  version: number;
  fp: string;
  expires_at: Date;
  issued_at: Date;
}
```

`Config` 항목은 [설정](#설정)을 참고하세요. `JWTPayload` 타입은 `AuthData` 필드에 `fp`와 `refresh_id`를 더한 것입니다.

### 토큰을 읽는 곳과 돌려주는 곳

| 방향 | 위치 | 설명 |
|---|---|---|
| 읽기 | `Authorization: Bearer <token>` | 액세스 토큰. 쿠키보다 우선합니다 |
| 읽기 | 쿠키 `AccessTokenCookieKey` | 액세스 토큰 |
| 읽기 | `X-Refresh-ID` 헤더 | 리프레시 ID. 쿠키보다 우선합니다 |
| 읽기 | 쿠키 `RefreshTokenCookieKey` | 리프레시 ID |
| 읽기 | `X-Device-ID` 헤더 또는 `body.deviceId` | 핑거프린트에 포함되는 기기 ID |
| 쓰기 | `X-New-Access-Token` 헤더 | 갱신된 액세스 토큰 |
| 쓰기 | `X-New-Refresh-ID` 헤더 | 갱신된 리프레시 ID |
| 쓰기 | `Set-Cookie` | 두 쿠키 모두 `httpOnly`, `path=/` 속성을 가집니다 |

### Redis 키

| 키 | TTL | 값 |
|---|---|---|
| `refresh:<refresh_id>` | `refreshTokenExpires`(로테이션 또는 폐기 후 이전 키는 5초) | `RefreshData` JSON |
| `revoke:<access_token>` | `accessTokenExpires` | `"1"` |

### 갱신 규칙

| 조건 | 동작 |
|---|---|
| 갱신할 때마다 | `version + 1`, `expires_at` 연장 |
| `version > 5` 또는 남은 TTL < `refreshTokenExpires / 2` | 새 리프레시 ID를 발급하고 `version` 값을 0으로 되돌립니다. 이전 ID는 5초 동안 유지됩니다 |

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
