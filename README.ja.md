# React × Redux User Management System

[English](README.md) | **日本語**

React + Redux Toolkit(TypeScript)のフロントエンドと、Express + PostgreSQL の REST API で作ったユーザー管理アプリです。
ユーザー登録、JWT でのログイン、ユーザー一覧の表示、プロフィールの編集・削除ができます。

| | 技術 |
|---|---|
| frontend(`user-management-system/`) | React 18 / Redux Toolkit / React Router 6 / TypeScript / MUI / Swiper / react-select / axios |
| backend(`ums-backend/`) | Node.js / Express 4 / TypeScript / PostgreSQL(pg)/ bcrypt / jsonwebtoken |

## API(backend)

| メソッド | パス | 内容 |
|---|---|---|
| POST | `/api/users/register` | 登録(パスワードは bcrypt でハッシュ化) |
| POST | `/api/users/login` | ログインして JWT を受け取る(有効期限1時間) |
| GET | `/api/users` | ユーザーの一覧 |
| GET | `/api/users/:id` | ユーザーを1件取得 |
| PUT | `/api/users/:id` | プロフィールを更新 |
| DELETE | `/api/users/:id` | プロフィールを削除 |

## ページ(frontend)

| パス | 内容 |
|---|---|
| `/` | ユーザーの一覧 |
| `/register` / `/login` | 登録・ログイン |
| `/dashboard` | ダッシュボード |
| `/profile/:userId` | プロフィール |
| `/settings` | 設定(文字の大きさ) |

## 起動方法

### データベース

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  username VARCHAR(100) NOT NULL,
  email VARCHAR(100) NOT NULL,
  password VARCHAR(100) NOT NULL
);
```

### backend

`ums-backend/.env.example` を `ums-backend/.env` にコピーし、データベースの接続情報と `JWT_SECRET` を書きます。

```bash
cd ums-backend
npm install
PORT=5000 npm start   # http://localhost:5000
```

### frontend

```bash
cd user-management-system
npm install
REACT_APP_API_BASE_URL=http://localhost:5000/api npm start   # http://localhost:3000
```
