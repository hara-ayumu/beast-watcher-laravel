# Beast Watcher（Laravel版）

野生動物の目撃情報を住民が投稿し、管理者がレビュー・公開する地図ベースの情報共有システム。  
小規模自治体での運用を想定し、長野県下伊那郡喬木村をモデルケースとして実装。

> ⚠️ 本アプリはポートフォリオ用のMVPです。喬木村の公式サービスではありません。

## デモ

**URL**: https://xxxxxxxx.vercel.app

管理者画面を体験する場合は、ログイン画面の「デモアカウントでログイン」ボタンをご利用ください。

## 主な機能

### 利用者画面

- 地図上で地点をタップして目撃情報を投稿（要ログイン）
- 承認済みの目撃情報をマーカーで表示
- LINEログイン / email+passwordでの登録・ログイン
- 利用規約（初回アクセス時に同意必須）・投稿方法の案内モーダル

### 管理者画面

- 投稿一覧のステータス別表示（未承認 / 承認済み / 却下済み）
- 投稿の承認・却下（レビューコメント付き）
- 投稿の編集（種類・日時・詳細の修正）
- GeoJSON による投稿地点のエリア内外判定
- DataGrid の行クリックで地図のマーカーと連動（横スクロール・長文省略・投稿者/日時表示・空状態表示対応）
- ユーザー管理（一覧確認・権限変更・管理者アカウントの新規作成）
- 投稿管理 / ユーザー管理のセクション切り替え

## 技術スタック

| カテゴリ | 技術 |
|---------|------|
| バックエンド | PHP 8.2 / Laravel 12 |
| API認証 | Laravel Sanctum |
| ソーシャルログイン | Laravel Socialite（LINE プロバイダー） |
| データベース | PostgreSQL（Supabase） |
| フロントエンド | React 18（Vite） |
| スタイリング | Tailwind CSS v4 |
| テーブル | TanStack Table v8 |
| 地図 | Google Maps JavaScript API（@react-google-maps/api） |
| 地理判定 | turf.js（Point-in-Polygon）+ 国土数値情報 GeoJSON |

## Firebase版との比較

| 項目 | Firebase版 | Laravel版 |
|------|-----------|----------|
| バックエンド | Firestore / Firebase Auth | Laravel 12 / PostgreSQL |
| 認証 | Firebase Authentication | Sanctum + Socialite（LINE） |
| ユーザー登録 | なし（匿名投稿） | email+password / LINEログイン |
| データ管理 | Firestore（NoSQL） | PostgreSQL（RDB） |
| 管理者認可 | Firestoreルール | ミドルウェア + FormRequest |
| テーブルUI | 自作DataGrid | TanStack Table |
| 投稿編集 | なし | 管理者による編集モーダル |
| ユーザー管理 | なし | 管理画面で一覧確認・権限変更・管理者追加 |
| ホスティング | Vercel | 未定 |

## 設計

### ディレクトリ構成

```
beast_watcher-laravel/
├── backend/                          # Laravel
│   ├── app/
│   │   ├── Http/
│   │   │   ├── Controllers/Api/      # APIコントローラー
│   │   │   ├── Middleware/           # 管理者チェック
│   │   │   └── Requests/            # バリデーション
│   │   ├── Models/                   # Eloquentモデル
│   │   └── Providers/               # サービスプロバイダー
│   ├── database/
│   │   ├── migrations/              # テーブル定義
│   │   └── seeders/                 # 初期データ
│   └── routes/
│       └── api.php                  # APIルート定義
│
└── frontend/                         # React (Vite)
    └── src/
        ├── components/               # 汎用UIコンポーネント（DataGrid, Tabs, LoadingBase）
        ├── errors/                   # カスタムエラークラス（ServiceError, ValidationError）
        ├── features/
        │   ├── auth/                 # 認証（Sanctum, LINE, ProtectedRoute）
        │   ├── common/              # 共通ローディングコンポーネント
        │   ├── sightings/           # 目撃情報機能
        │   │   ├── admin/           #   管理者側（AdminMap, EditSightingModal 等）
        │   │   ├── public/          #   利用者側（Map, AddSightingForm 等）
        │   │   ├── constants/       #   定数・GeoJSON
        │   │   ├── services/        #   API通信
        │   │   └── validation/      #   バリデーション・エリア判定
        │   ├── users/               # ユーザー管理機能
        │   │   ├── admin/           #   管理者側（AdminUserPanel, AddAdminUserModal）
        │   │   └── services/        #   API通信
        │   └── utils/               # 共通ユーティリティ（api, errorMapper, constants）
        ├── layouts/                  # ヘッダー等レイアウトコンポーネント
        └── pages/                    # ページコンポーネント（Home, Admin）
```

### データ設計

```mermaid
erDiagram
    users ||--o{ sightings : "created_by"
    users ||--o{ sightings : "reviewed_by"
    animal_types ||--o{ sightings : "animal_type_id"

    users {
        bigint id PK
        string name
        string email UK
        string password
        string line_id UK
        string line_name
        string role
        bigint created_by FK
        bigint updated_by FK
        timestamp created_at
        timestamp updated_at
    }

    animal_types {
        bigint id PK
        string name
        string icon_path
        timestamp created_at
        timestamp updated_at
    }

    sightings {
        bigint id PK
        bigint animal_type_id FK
        timestamp sighted_at
        decimal lat
        decimal lng
        string note
        string status
        string review_comment
        bigint reviewed_by FK
        timestamp reviewed_at
        bigint created_by FK
        bigint updated_by FK
        timestamp created_at
        timestamp updated_at
    }
```

- **users**: 一般ユーザーと管理者を `role` カラム（`user` / `admin`）で区別。LINEログインユーザーは `line_id` で識別
- **animal_types**: 動物種マスタ。Seederで初期データを投入
- **sightings**: 目撃情報。`status`（`pending` / `approved` / `rejected`）で承認状態を管理。1テーブルで管理し、公開APIでは `approved` のみ返す

### APIエンドポイント

| メソッド | パス | 認証 | 管理者 | 説明 |
|---------|------|:----:|:------:|------|
| GET | `/api/sightings` | - | - | 承認済み目撃情報一覧 |
| POST | `/api/register` | - | - | ユーザー登録 |
| POST | `/api/login` | - | - | ログイン |
| GET | `/api/auth/line/redirect` | - | - | LINE認証リダイレクト |
| GET | `/api/auth/line/callback` | - | - | LINEコールバック |
| POST | `/api/logout` | ✓ | - | ログアウト |
| GET | `/api/me` | ✓ | - | ログインユーザー情報 |
| POST | `/api/sightings` | ✓ | - | 目撃情報の投稿 |
| GET | `/api/admin/sightings` | ✓ | ✓ | 全目撃情報一覧（管理用） |
| PATCH | `/api/admin/sightings/{sighting}` | ✓ | ✓ | 目撃情報の編集 |
| PATCH | `/api/admin/sightings/{sighting}/review` | ✓ | ✓ | 承認・却下 |
| GET | `/api/admin/users` | ✓ | ✓ | ユーザー一覧 |
| POST | `/api/admin/users` | ✓ | ✓ | 管理者アカウント作成 |
| PATCH | `/api/admin/users/{user}/role` | ✓ | ✓ | ユーザー権限変更 |

### 認証・認可

- **認証**: Laravel Sanctum（トークンベース）。フロントはAxiosインターセプターで `Authorization: Bearer {token}` を自動付与
- **ソーシャルログイン**: Socialite + LINE プロバイダー。コールバック後にSanctumトークンを発行しフロントにリダイレクト
- **認可（管理者）**: `EnsureUserIsAdmin` ミドルウェアで `role === 'admin'` をチェック。フロント側は `ProtectedRoute` で `/admin` へのアクセスを制限

### エラーハンドリング

- カスタムエラークラス（`ServiceError` / `ValidationError`）でエラーの種別を分類
- `features/utils/constants/` にエラーコード・エラーメッセージを集約し、`errorMapper` でAPIレスポンスやエラーコードをユーザー向けの日本語メッセージに変換
- サービス層でエラーを捕捉し、UI層にはユーザー向けメッセージのみを伝達
- バックエンドは `FormRequest` でバリデーションを行い、422レスポンスでフィールドごとのエラーを返却

## セットアップ

### 前提条件

- PHP 8.2+
- Composer
- Node.js 18+
- PostgreSQL（またはSupabase等のホスティングサービス）
- Google Maps Platform APIキー
- LINE Developersアカウント（LINEログインチャネル作成済み）

### バックエンド

```bash
cd backend

# 依存パッケージのインストール
composer install

# 環境設定
cp .env.example .env
php artisan key:generate
```

`.env` に以下を設定：

```
DB_CONNECTION=pgsql
DB_HOST=（ホスト名）
DB_PORT=5432
DB_DATABASE=postgres
DB_USERNAME=postgres
DB_PASSWORD=（パスワード）
DB_SSLMODE=require

LINE_CLIENT_ID=（LINE Channel ID）
LINE_CLIENT_SECRET=（LINE Channel Secret）
LINE_REDIRECT_URI=http://localhost:8000/api/auth/line/callback
FRONTEND_URL=http://localhost:5173
```

```bash
# マイグレーション＋シーダー実行
php artisan migrate
php artisan db:seed

# 開発サーバー起動
php artisan serve
```

### フロントエンド

```bash
cd frontend

# 依存パッケージのインストール
npm install
```

`.env` を作成：

```
VITE_APP_ENV=development
VITE_API_URL=http://localhost:8000/api
VITE_GOOGLE_MAPS_API_KEY=（Google Maps APIキー）
```

```bash
# 開発サーバー起動
npm run dev
```
