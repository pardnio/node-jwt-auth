# node-jwt-auth - 技術文件

最後更新：2026-12-26

> 返回 [README](./README.zh.md)

## 前置需求

- Node.js 20 以上（`package.json` `engines`）
- Express 4.18 以上（peer dependency）
- Redis 伺服器（儲存 Refresh 資料與撤銷黑名單）
- `cookie-parser` 或同等中介軟體：套件從 `req.cookies` 讀取 Token，Express 預設不解析 cookie
- 一組 EC P-256 金鑰對：簽章演算法固定為 ES256

## 安裝

### 使用 npm

```bash
npm install @pardnchiu/jwt-auth
```

### 從原始碼建置

```bash
git clone https://github.com/pardnio/node-jwt-auth.git
cd node-jwt-auth
npm install
npm run build
```

建置產物輸出至 `dist/`。

### 產生 ES256 金鑰

```bash
mkdir -p keys
openssl ecparam -name prime256v1 -genkey -noout -out keys/private.pem
openssl ec -in keys/private.pem -pubout -out keys/public.pem
```

## 設定

`JWTAuth.init()` 接收一個 `Config` 物件，無環境變數。

| 欄位 | 型別 | 必要 | 預設值 | 說明 |
|---|---|---|---|---|
| `privateKeyPath` | `string` | 二擇一 | — | 私鑰檔案路徑；設定時優先於 `privateKey` |
| `privateKey` | `string` | 二擇一 | — | 私鑰 PEM 內容 |
| `publicKeyPath` | `string` | 二擇一 | — | 公鑰檔案路徑；設定時優先於 `publicKey` |
| `publicKey` | `string` | 二擇一 | — | 公鑰 PEM 內容 |
| `accessTokenExpires` | `number` | 是 | — | Access Token 壽命（秒），同時作為撤銷黑名單 TTL |
| `refreshTokenExpires` | `number` | 是 | — | Refresh ID 壽命（秒） |
| `isProd` | `boolean` | 是 | — | `true`：cookie `domain=<domain>`、`SameSite=None`、`Secure`；`false`：`domain=localhost`、`SameSite=Lax` |
| `domain` | `string` | 否 | — | `isProd` 為 `true` 時的 cookie 網域；未設定時 cookie 僅限當前主機 |
| `redis.host` | `string` | 是 | `localhost` | Redis 主機 |
| `redis.port` | `number` | 是 | `6379` | Redis 連接埠 |
| `redis.password` | `string` | 否 | — | Redis 密碼 |
| `redis.db` | `number` | 否 | `0` | Redis 資料庫編號 |
| `checkUserExists` | `(userId: string) => Promise<boolean>` | 是 | — | 續期時確認使用者仍存在；回傳 `false` 即視為訪客 |
| `AccessTokenCookieKey` | `string` | 否 | `access_token` | Access Token cookie 名稱 |
| `RefreshTokenCookieKey` | `string` | 否 | `refresh_id` | Refresh ID cookie 名稱 |

> `AccessTokenCookieKey`／`RefreshTokenCookieKey` 在型別上為必填，執行期會補上預設值；TypeScript 專案需明確傳入。

## 使用方式

### 基礎：初始化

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
        // 查詢資料庫確認使用者仍存在
        return true;
      },
    });
  } catch (err) {
    // 金鑰缺失或 Redis 連線失敗
    console.error(err);
    process.exit(1);
  }

  app.listen(3000);
}

bootstrap();
```

> 匯入套件時即註冊 `SIGINT`／`SIGTERM` 處理器，收到訊號會呼叫 `JWTAuth.close()` 後結束程序。

### 登入：簽發 Token

```typescript
import { Request, Response } from "express";
import { JWTAuth, AuthData } from "@pardnchiu/jwt-auth";

app.post("/login", async (req: Request, res: Response) => {
  // 完成帳密驗證後
  const user: AuthData = {
    id: "user123",
    name: "John",
    email: "john@example.com",
    role: "user",
    level: 1,
    scope: ["read", "write"],
  };

  try {
    // 自動寫入 access_token 與 refresh_id cookie
    const { token, refresh_id } = await JWTAuth.CreateJWT(req, res, user);
    res.json({ token, refresh_id });
  } catch (err) {
    res.status(500).json({ error: (err as Error).message });
  }
});
```

### 驗證：保護路由的中介軟體

```typescript
import { NextFunction, Request, Response } from "express";
import { JWTAuth } from "@pardnchiu/jwt-auth";

async function requireAuth(req: Request, res: Response, next: NextFunction) {
  try {
    const result = await JWTAuth.VerifyJWT(req, res);

    if (!result.isAuth) {
      // isError：指紋不符、Token 無效等可疑請求；否則為一般訪客
      return res.status(result.isError ? 400 : 401).json({
        error: result.isError ? "Bad Request" : "Unauthorized",
      });
    }

    res.locals.user = result.data;
    next();
  } catch (err) {
    // 未呼叫 JWTAuth.init()
    res.status(500).json({ error: (err as Error).message });
  }
}

app.get("/me", requireAuth, (req, res) => {
  res.json({ user: res.locals.user });
});
```

### 登出：撤銷 Token

```typescript
app.post("/logout", async (req: Request, res: Response) => {
  try {
    // 清除 cookie、Refresh ID 縮短為 5 秒、Access Token 寫入黑名單
    await JWTAuth.RevokeJWT(req, res);
    res.json({ message: "Successfully logged out" });
  } catch (err) {
    res.status(500).json({ error: (err as Error).message });
  }
});
```

### 進階：非瀏覽器客戶端

行動 App 或不使用 cookie 的客戶端以 header 傳遞 Token，並從回應 header 取得續期後的新值。

```typescript
async function callApi(state: { accessToken: string; refreshId: string; deviceId: string }) {
  const res = await fetch("https://api.example.com/me", {
    headers: {
      Authorization: `Bearer ${state.accessToken}`,
      "X-Refresh-ID": state.refreshId,
      // 納入指紋計算，需與登入時相同
      "X-Device-ID": state.deviceId,
    },
  });

  // 續期發生時伺服器回傳新 Token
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

### 進階：沿用 session 中的指紋

若 `req.session.fp` 存在（例如搭配 `express-session` 自行計算並保存），所有 API 會優先使用該值，不再從請求 header 重新計算。

## API 參考

### JWTAuth

全部為 static 方法；建構子為 private，不可實例化。

| 方法 | 簽章 | 說明 |
|---|---|---|
| `init` | `init(config: Config): Promise<void>` | 載入金鑰、套用 cookie 名稱預設值並連線 Redis；缺少金鑰或連線失敗時拋出錯誤 |
| `close` | `close(): Promise<void>` | 中斷 Redis 連線 |
| `CreateJWT` | `CreateJWT(req: Request, res: Response, user: AuthData): Promise<TokenResult>` | 簽發 Access Token、建立 Refresh 資料並寫入兩個 cookie |
| `VerifyJWT` | `VerifyJWT(req: Request, res: Response): Promise<VerifyResult>` | 驗證 Token；過期時自動續期並回寫 cookie 與 `X-New-*` header；未初始化或 Redis 黑名單查詢失敗時拋出錯誤 |
| `RevokeJWT` | `RevokeJWT(req: Request, res: Response, refresh_id?: string): Promise<void>` | 清除 cookie、將 Refresh 資料 TTL 縮為 5 秒、Access Token 寫入黑名單；沒有 Refresh ID 時直接返回、不做任何處理；Redis 錯誤僅記錄不拋出 |
| `GetAuth` | `GetAuth(auth: AuthData \| number)` | 將舊版回傳值（`AuthData` 或 `400`／`401`）轉成 `{ ...data, isAuth, isError, isGuest }` |

### VerifyResult 判讀

| 情境 | `isAuth` | `isError` | `isGuest` | `data` |
|---|---|---|---|---|
| Access Token 有效 | `true` | `false` | `false` | 使用者資料 |
| 過期但成功續期 | `true` | `false` | `false` | 使用者資料 |
| 無 Token、已撤銷、使用者不存在、Refresh 資料指紋不符 | `false` | `false` | `true` | — |
| Access Token 指紋不符、Token 簽章無效、Refresh 資料不存在 | `false` | `true` | `true` | — |

### 型別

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

`Config` 欄位見[設定](#設定)；`JWTPayload` 為 `AuthData` 加上 `fp` 與 `refresh_id`。

### Token 來源與回傳

| 方向 | 位置 | 說明 |
|---|---|---|
| 讀取 | `Authorization: Bearer <token>` | Access Token，優先於 cookie |
| 讀取 | cookie `AccessTokenCookieKey` | Access Token |
| 讀取 | `X-Refresh-ID` header | Refresh ID，優先於 cookie |
| 讀取 | cookie `RefreshTokenCookieKey` | Refresh ID |
| 讀取 | `X-Device-ID` header 或 `body.deviceId` | 納入指紋計算的裝置 ID |
| 回寫 | `X-New-Access-Token` header | 續期後的 Access Token |
| 回寫 | `X-New-Refresh-ID` header | 續期後的 Refresh ID |
| 回寫 | `Set-Cookie` | 兩個 cookie 皆為 `httpOnly`、`path=/` |

### Redis 鍵

| 鍵 | TTL | 內容 |
|---|---|---|
| `refresh:<refresh_id>` | `refreshTokenExpires`（輪替或撤銷後舊鍵為 5 秒） | `RefreshData` JSON |
| `revoke:<access_token>` | `accessTokenExpires` | `"1"` |

### 續期規則

| 條件 | 行為 |
|---|---|
| 每次續期 | `version + 1`、`expires_at` 延長 |
| `version > 5` 或剩餘 TTL < `refreshTokenExpires / 2` | 產生新 Refresh ID，`version` 歸零；舊 ID 保留 5 秒 |

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
