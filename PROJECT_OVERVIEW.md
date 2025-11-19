# 🚀 TypeScript + React タスク管理アプリ 全体像

## 📁 プロジェクト構造

```
APP-UDEMY/
├── 📁 my-app/                    # Next.jsアプリケーション
│   ├── 📁 src/
│   │   └── 📁 app/
│   │       ├── 📄 page.tsx       # メインページ（タスク管理）
│   │       ├── 📁 components/    # Reactコンポーネント
│   │       │   ├── 📄 AddTask.tsx
│   │       │   └── 📄 TaskList.tsx
│   │       └── 📄 layout.tsx     # レイアウト
│   ├── 📄 package.json           # 依存関係
│   └── 📄 next.config.ts         # Next.js設定
├── 📁 prisma/                    # データベース設定
│   ├── 📄 schema.prisma          # データベース構造
│   └── 📄 seed.ts                # 初期データ
├── 📁 generated/                 # 自動生成ファイル
│   └── 📁 prisma/                # Prismaクライアント
└── 📄 dev.db                     # SQLiteデータベース
```

## 📖 ファイル別学習ポイント

### `page.tsx` - メインページ
- **'use client'ディレクティブ** - クライアントコンポーネント
- **useState Hook** - 状態管理
- **TypeScriptインターフェース** - 型定義
- **Props受け渡し** - 子コンポーネントへの関数渡し

#### 主要関数
- `addTask(text: string)` - 新しいタスクを配列に追加
- `toggleTask(id: number)` - タスクの完了状態を切り替え
- `deleteTask(id: number)` - 指定IDのタスクを削除

### `AddTask.tsx` - タスク追加コンポーネント
- **制御されたコンポーネント** - フォーム入力管理
- **イベントハンドラー** - フォーム送信処理
- **条件分岐** - 入力値検証

#### 主要関数
- `handleSubmit(e: React.FormEvent)` - フォーム送信時の処理
  - 入力値の検証とトリム処理
  - 親コンポーネントの`onAddTask`を呼び出し
  - 入力フィールドのクリア

### `TaskList.tsx` - タスク一覧コンポーネント
- **リストレンダリング** - map関数での動的表示
- **条件付きスタイリング** - 状態による見た目変更
- **key属性** - Reactの必須属性

#### 主要機能
- **条件分岐レンダリング** - タスクが空の場合の表示切り替え
- **動的スタイリング** - 完了状態による見た目の変更
- **イベントハンドリング** - チェックボックスと削除ボタンの処理

### `schema.prisma` - データベーススキーマ
- **モデル定義** - テーブル構造
- **リレーション** - テーブル間関係
- **制約** - 主キー、一意制約、デフォルト値

#### 主要設定
- **generator client** - Prismaクライアントの生成設定
- **datasource db** - SQLiteデータベース接続設定
- **User/Postモデル** - 1対多のリレーション定義

### `seed.ts` - 初期データ投入
- **データベース初期化** - サンプルデータの作成
- **パスワード暗号化** - bcryptjsによるセキュリティ
- **リレーション作成** - ユーザーと投稿の関連付け

#### 主要関数
- `main()` - シード処理のメイン関数
  - 既存データのクリーンアップ
  - ユーザーと投稿の作成
  - エラーハンドリング

### `next.config.ts` - Next.js設定
- **画像最適化** - 外部画像の読み込み許可
- **TypeScript設定** - 型安全性の確保

#### 主要設定
- **remotePatterns** - picsum.photosからの画像読み込み許可