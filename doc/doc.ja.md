# node-jwt-auth - ドキュメント

最終更新：2026-12-26

> [README](./README.ja.md) に戻る

## 前提条件

- Node.js 20 以上（`package.json` の `engines`）
- Express 4.18 以上（peer dependency）
- Redis サーバー（リフレッシュデータと失効ブラックリストを保存）
- `cookie-parser` または同等のミドルウェア。パッケージは `req.cookies` からトークンを読み取りますが、Express は既定では解析しません
- EC P-256 の鍵ペア。署名アルゴリズムは ES256 に固定されています

## インストール

### npm を使う

```bash
npm install @pardnchiu/jwt-auth
```

### ソースからビルドする

```bash
git clone https://github.com/pardnio/node-jwt-auth.git
cd node-jwt-auth
npm install
npm run build
```

ビルド結果は `dist/` に出力されます。

### ES256 の鍵を生成する

```bash
mkdir -p keys
openssl ecparam -name prime256v1 -genkey -noout -out keys/private.pem
openssl ec -in keys/private.pem -pubout -out keys/public.pem
```

## 設定

`JWTAuth.init()` は `Config` オブジェクトを受け取ります。環境変数はありません。

| 項目 | 型 | 必須 | 既定値 | 説明 |
|---|---|---|---|---|
| `privateKeyPath` | `string` | どちらか一方 | — | 秘密鍵のファイルパス。`privateKey` より優先されます |
| `privateKey` | `string` | どちらか一方 | — | 秘密鍵の PEM の内容 |
| `publicKeyPath` | `string` | どちらか一方 | — | 公開鍵のファイルパス。`publicKey` より優先されます |
| `publicKey` | `string` | どちらか一方 | — | 公開鍵の PEM の内容 |
| `accessTokenExpires` | `number` | はい | — | アクセストークンの有効期間（秒）。失効ブラックリストの TTL も兼ねます |
| `refreshTokenExpires` | `number` | はい | — | リフレッシュ ID の有効期間（秒） |
| `isProd` | `boolean` | はい | — | `true`：cookie に `domain=<domain>`、`SameSite=None`、`Secure`。`false`：`domain=localhost`、`SameSite=Lax` |
| `domain` | `string` | いいえ | — | `isProd` が `true` のときの cookie のドメイン。省略するとホスト限定の cookie になります |
| `redis.host` | `string` | はい | `localhost` | Redis のホスト |
| `redis.port` | `number` | はい | `6379` | Redis のポート |
| `redis.password` | `string` | いいえ | — | Redis のパスワード |
| `redis.db` | `number` | いいえ | `0` | Redis のデータベース番号 |
| `checkUserExists` | `(userId: string) => Promise<boolean>` | はい | — | 更新時にユーザーがまだ存在するかを確認します。`false` を返すとゲストの結果になります |
| `AccessTokenCookieKey` | `string` | いいえ | `access_token` | アクセストークンの cookie 名 |
| `RefreshTokenCookieKey` | `string` | いいえ | `refresh_id` | リフレッシュ ID の cookie 名 |

> `AccessTokenCookieKey` と `RefreshTokenCookieKey` は型では必須ですが、実行時に既定値が入ります。TypeScript プロジェクトでは明示的に渡してください。

## 使い方

### 基本：初期化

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
        // データベースを照会してユーザーがまだ存在するか確認
        return true;
      },
    });
  } catch (err) {
    // 鍵がない、または Redis への接続に失敗
    console.error(err);
    process.exit(1);
  }

  app.listen(3000);
}

bootstrap();
```

> パッケージをインポートすると `SIGINT` と `SIGTERM` のハンドラーが登録され、`JWTAuth.close()` を呼び出してプロセスを終了します。

### ログイン：トークンの発行

```typescript
import { Request, Response } from "express";
import { JWTAuth, AuthData } from "@pardnchiu/jwt-auth";

app.post("/login", async (req: Request, res: Response) => {
  // 認証情報を確認した後
  const user: AuthData = {
    id: "user123",
    name: "John",
    email: "john@example.com",
    role: "user",
    level: 1,
    scope: ["read", "write"],
  };

  try {
    // access_token と refresh_id の cookie を自動で設定
    const { token, refresh_id } = await JWTAuth.CreateJWT(req, res, user);
    res.json({ token, refresh_id });
  } catch (err) {
    res.status(500).json({ error: (err as Error).message });
  }
});
```

### 検証：ルートを保護するミドルウェア

```typescript
import { NextFunction, Request, Response } from "express";
import { JWTAuth } from "@pardnchiu/jwt-auth";

async function requireAuth(req: Request, res: Response, next: NextFunction) {
  try {
    const result = await JWTAuth.VerifyJWT(req, res);

    if (!result.isAuth) {
      // isError：フィンガープリントの不一致や不正なトークンなど疑わしいリクエスト。それ以外は通常のゲスト
      return res.status(result.isError ? 400 : 401).json({
        error: result.isError ? "Bad Request" : "Unauthorized",
      });
    }

    res.locals.user = result.data;
    next();
  } catch (err) {
    // JWTAuth.init() が呼ばれていない
    res.status(500).json({ error: (err as Error).message });
  }
}

app.get("/me", requireAuth, (req, res) => {
  res.json({ user: res.locals.user });
});
```

### ログアウト：トークンの失効

```typescript
app.post("/logout", async (req: Request, res: Response) => {
  try {
    // cookie を消去し、リフレッシュ ID を 5 秒に短縮し、アクセストークンをブラックリストに登録
    await JWTAuth.RevokeJWT(req, res);
    res.json({ message: "Successfully logged out" });
  } catch (err) {
    res.status(500).json({ error: (err as Error).message });
  }
});
```

### 応用：ブラウザー以外のクライアント

モバイルアプリなど cookie を使わないクライアントは、トークンをヘッダーで送り、更新後の値をレスポンスヘッダーから受け取ります。

```typescript
async function callApi(state: { accessToken: string; refreshId: string; deviceId: string }) {
  const res = await fetch("https://api.example.com/me", {
    headers: {
      Authorization: `Bearer ${state.accessToken}`,
      "X-Refresh-ID": state.refreshId,
      // フィンガープリントの一部。ログイン時と同じ値にする
      "X-Device-ID": state.deviceId,
    },
  });

  // 更新が起きるとサーバーが新しいトークンを返す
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

### 応用：セッションのフィンガープリントを再利用する

`req.session.fp` がある場合（たとえば `express-session` で計算して保存した場合）、どの API もリクエストヘッダーから再計算せずにその値を使います。

## API リファレンス

### JWTAuth

すべて static メソッドです。コンストラクターは private で、クラスはインスタンス化できません。

| メソッド | シグネチャ | 説明 |
|---|---|---|
| `init` | `init(config: Config): Promise<void>` | 鍵を読み込み、cookie 名の既定値を適用して Redis に接続します。鍵がない場合や接続に失敗した場合は例外を投げます |
| `close` | `close(): Promise<void>` | Redis から切断します |
| `CreateJWT` | `CreateJWT(req: Request, res: Response, user: AuthData): Promise<TokenResult>` | アクセストークンに署名し、リフレッシュデータを保存して両方の cookie を設定します |
| `VerifyJWT` | `VerifyJWT(req: Request, res: Response): Promise<VerifyResult>` | トークンを検証します。期限切れなら更新し、cookie と `X-New-*` ヘッダーに書き戻します。未初期化の場合と Redis のブラックリスト照会に失敗した場合は例外を投げます |
| `RevokeJWT` | `RevokeJWT(req: Request, res: Response, refresh_id?: string): Promise<void>` | cookie を消去し、リフレッシュデータの TTL を 5 秒に短縮し、アクセストークンをブラックリストに登録します。リフレッシュ ID がない場合は何もせずに戻ります。Redis のエラーは記録だけで、例外は投げません |
| `GetAuth` | `GetAuth(auth: AuthData \| number)` | 旧形式の結果（`AuthData` または `400`/`401`）を `{ ...data, isAuth, isError, isGuest }` に変換します |

### VerifyResult の読み方

| 状況 | `isAuth` | `isError` | `isGuest` | `data` |
|---|---|---|---|---|
| 有効なアクセストークン | `true` | `false` | `false` | ユーザー情報 |
| 期限切れだが更新に成功 | `true` | `false` | `false` | ユーザー情報 |
| トークンなし、失効済み、ユーザーが存在しない、リフレッシュデータのフィンガープリントが不一致 | `false` | `false` | `true` | — |
| アクセストークンのフィンガープリントが不一致、署名が不正、リフレッシュデータがない | `false` | `true` | `true` | — |

### 型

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

`Config` の項目は[設定](#設定)を参照してください。`JWTPayload` は `AuthData` に `fp` と `refresh_id` を加えたものです。

### トークンの取得元と返却先

| 方向 | 場所 | 説明 |
|---|---|---|
| 読み取り | `Authorization: Bearer <token>` | アクセストークン。cookie より優先されます |
| 読み取り | cookie `AccessTokenCookieKey` | アクセストークン |
| 読み取り | `X-Refresh-ID` ヘッダー | リフレッシュ ID。cookie より優先されます |
| 読み取り | cookie `RefreshTokenCookieKey` | リフレッシュ ID |
| 読み取り | `X-Device-ID` ヘッダーまたは `body.deviceId` | フィンガープリントに含まれるデバイス ID |
| 書き込み | `X-New-Access-Token` ヘッダー | 更新後のアクセストークン |
| 書き込み | `X-New-Refresh-ID` ヘッダー | 更新後のリフレッシュ ID |
| 書き込み | `Set-Cookie` | どちらの cookie も `httpOnly`、`path=/` です |

### Redis キー

| キー | TTL | 値 |
|---|---|---|
| `refresh:<refresh_id>` | `refreshTokenExpires`（ローテーションまたは失効後の古いキーは 5 秒） | `RefreshData` JSON |
| `revoke:<access_token>` | `accessTokenExpires` | `"1"` |

### 更新の規則

| 条件 | 動作 |
|---|---|
| 更新のたび | `version + 1`、`expires_at` の延長 |
| `version > 5` または残りの TTL < `refreshTokenExpires / 2` | 新しいリフレッシュ ID を発行し、`version` を 0 に戻します。古い ID は 5 秒間残ります |

***

©️ 2025 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
