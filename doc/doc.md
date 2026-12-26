# node-jwt-auth - Documentation

Last updated: 2026-12-26

> Back to [README](../README.md)

## Prerequisites

- Node.js 20 or higher (`package.json` `engines`)
- Express 4.18 or higher (peer dependency)
- A Redis server (stores refresh data and the revocation blacklist)
- `cookie-parser` or an equivalent middleware: the package reads tokens from `req.cookies`, which Express does not parse by default
- An EC P-256 key pair: the signing algorithm is fixed to ES256

## Installation

### Using npm

```bash
npm install @pardnchiu/jwt-auth
```

### From Source

```bash
git clone https://github.com/pardnio/node-jwt-auth.git
cd node-jwt-auth
npm install
npm run build
```

Build output goes to `dist/`.

### Generate ES256 Keys

```bash
mkdir -p keys
openssl ecparam -name prime256v1 -genkey -noout -out keys/private.pem
openssl ec -in keys/private.pem -pubout -out keys/public.pem
```

## Configuration

`JWTAuth.init()` takes a `Config` object; there are no environment variables.

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `privateKeyPath` | `string` | One of two | — | Private key file path; takes precedence over `privateKey` |
| `privateKey` | `string` | One of two | — | Private key PEM content |
| `publicKeyPath` | `string` | One of two | — | Public key file path; takes precedence over `publicKey` |
| `publicKey` | `string` | One of two | — | Public key PEM content |
| `accessTokenExpires` | `number` | Yes | — | Access Token lifetime in seconds; also the revocation blacklist TTL |
| `refreshTokenExpires` | `number` | Yes | — | Refresh ID lifetime in seconds |
| `isProd` | `boolean` | Yes | — | `true`: cookie `domain=<domain>`, `SameSite=None`, `Secure`; `false`: `domain=localhost`, `SameSite=Lax` |
| `domain` | `string` | No | — | Cookie domain when `isProd` is `true`; cookies are host-only when omitted |
| `redis.host` | `string` | Yes | `localhost` | Redis host |
| `redis.port` | `number` | Yes | `6379` | Redis port |
| `redis.password` | `string` | No | — | Redis password |
| `redis.db` | `number` | No | `0` | Redis database index |
| `checkUserExists` | `(userId: string) => Promise<boolean>` | Yes | — | Confirms the user still exists during refresh; `false` yields a guest result |
| `AccessTokenCookieKey` | `string` | No | `access_token` | Access Token cookie name |
| `RefreshTokenCookieKey` | `string` | No | `refresh_id` | Refresh ID cookie name |

> `AccessTokenCookieKey` and `RefreshTokenCookieKey` are typed as required but defaulted at runtime; pass them explicitly in TypeScript projects.

## Usage

### Basic: Initialize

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
        // Look up the database to confirm the user still exists
        return true;
      },
    });
  } catch (err) {
    // Missing keys or Redis connection failure
    console.error(err);
    process.exit(1);
  }

  app.listen(3000);
}

bootstrap();
```

> Importing the package registers `SIGINT` and `SIGTERM` handlers that call `JWTAuth.close()` and exit the process.

### Login: Issue Tokens

```typescript
import { Request, Response } from "express";
import { JWTAuth, AuthData } from "@pardnchiu/jwt-auth";

app.post("/login", async (req: Request, res: Response) => {
  // After verifying credentials
  const user: AuthData = {
    id: "user123",
    name: "John",
    email: "john@example.com",
    role: "user",
    level: 1,
    scope: ["read", "write"],
  };

  try {
    // Sets the access_token and refresh_id cookies automatically
    const { token, refresh_id } = await JWTAuth.CreateJWT(req, res, user);
    res.json({ token, refresh_id });
  } catch (err) {
    res.status(500).json({ error: (err as Error).message });
  }
});
```

### Verify: Protected Route Middleware

```typescript
import { NextFunction, Request, Response } from "express";
import { JWTAuth } from "@pardnchiu/jwt-auth";

async function requireAuth(req: Request, res: Response, next: NextFunction) {
  try {
    const result = await JWTAuth.VerifyJWT(req, res);

    if (!result.isAuth) {
      // isError: fingerprint mismatch, invalid token, or other suspicious request; otherwise a plain guest
      return res.status(result.isError ? 400 : 401).json({
        error: result.isError ? "Bad Request" : "Unauthorized",
      });
    }

    res.locals.user = result.data;
    next();
  } catch (err) {
    // JWTAuth.init() was not called
    res.status(500).json({ error: (err as Error).message });
  }
}

app.get("/me", requireAuth, (req, res) => {
  res.json({ user: res.locals.user });
});
```

### Logout: Revoke Tokens

```typescript
app.post("/logout", async (req: Request, res: Response) => {
  try {
    // Clears cookies, shortens the Refresh ID to 5 seconds, blacklists the Access Token
    await JWTAuth.RevokeJWT(req, res);
    res.json({ message: "Successfully logged out" });
  } catch (err) {
    res.status(500).json({ error: (err as Error).message });
  }
});
```

### Advanced: Non-Browser Clients

Mobile apps or cookie-less clients send tokens through headers and pick up refreshed values from response headers.

```typescript
async function callApi(state: { accessToken: string; refreshId: string; deviceId: string }) {
  const res = await fetch("https://api.example.com/me", {
    headers: {
      Authorization: `Bearer ${state.accessToken}`,
      "X-Refresh-ID": state.refreshId,
      // Part of the fingerprint; must match the value used at login
      "X-Device-ID": state.deviceId,
    },
  });

  // The server returns new tokens when a refresh happens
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

### Advanced: Reuse a Session Fingerprint

When `req.session.fp` exists (for example, computed and stored with `express-session`), every API uses it instead of recomputing the fingerprint from request headers.

## API Reference

### JWTAuth

All methods are static; the constructor is private and the class cannot be instantiated.

| Method | Signature | Description |
|---|---|---|
| `init` | `init(config: Config): Promise<void>` | Loads keys, applies cookie name defaults, and connects to Redis; throws on missing keys or connection failure |
| `close` | `close(): Promise<void>` | Disconnects from Redis |
| `CreateJWT` | `CreateJWT(req: Request, res: Response, user: AuthData): Promise<TokenResult>` | Signs an Access Token, stores refresh data, and sets both cookies |
| `VerifyJWT` | `VerifyJWT(req: Request, res: Response): Promise<VerifyResult>` | Verifies the token; on expiry, refreshes and writes back cookies and `X-New-*` headers; throws when not initialized or when the Redis blacklist lookup fails |
| `RevokeJWT` | `RevokeJWT(req: Request, res: Response, refresh_id?: string): Promise<void>` | Clears cookies, shortens refresh data TTL to 5 seconds, and blacklists the Access Token; returns without doing anything when there is no Refresh ID; Redis errors are logged, not thrown |
| `GetAuth` | `GetAuth(auth: AuthData \| number)` | Converts a legacy result (`AuthData` or `400`/`401`) into `{ ...data, isAuth, isError, isGuest }` |

### Reading VerifyResult

| Scenario | `isAuth` | `isError` | `isGuest` | `data` |
|---|---|---|---|---|
| Valid Access Token | `true` | `false` | `false` | User data |
| Expired but refreshed | `true` | `false` | `false` | User data |
| No token, revoked, user missing, or refresh data fingerprint mismatch | `false` | `false` | `true` | — |
| Access Token fingerprint mismatch, invalid signature, or refresh data missing | `false` | `true` | `true` | — |

### Types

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

See [Configuration](#configuration) for `Config` fields; `JWTPayload` is `AuthData` plus `fp` and `refresh_id`.

### Token Sources and Responses

| Direction | Location | Description |
|---|---|---|
| Read | `Authorization: Bearer <token>` | Access Token, takes precedence over the cookie |
| Read | cookie `AccessTokenCookieKey` | Access Token |
| Read | `X-Refresh-ID` header | Refresh ID, takes precedence over the cookie |
| Read | cookie `RefreshTokenCookieKey` | Refresh ID |
| Read | `X-Device-ID` header or `body.deviceId` | Device ID included in the fingerprint |
| Write | `X-New-Access-Token` header | Refreshed Access Token |
| Write | `X-New-Refresh-ID` header | Refreshed Refresh ID |
| Write | `Set-Cookie` | Both cookies are `httpOnly` with `path=/` |

### Redis Keys

| Key | TTL | Value |
|---|---|---|
| `refresh:<refresh_id>` | `refreshTokenExpires` (5 seconds for the old key after rotation or revocation) | `RefreshData` JSON |
| `revoke:<access_token>` | `accessTokenExpires` | `"1"` |

### Refresh Rules

| Condition | Behavior |
|---|---|
| Every refresh | `version + 1`, `expires_at` extended |
| `version > 5` or remaining TTL < `refreshTokenExpires / 2` | New Refresh ID issued, `version` reset to 0; old ID kept for 5 seconds |

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
