# Structure Steering

**目的**: プロジェクト構造・命名規則・コード配置のパターンを定義

---

## ディレクトリ構成

```
[プロジェクトルート]/
├── src/
│   ├── [ディレクトリ1]/     # [説明]
│   ├── [ディレクトリ2]/     # [説明]
│   └── [ディレクトリ3]/     # [説明]
├── tests/                   # テストコード
├── docs/                    # ドキュメント
└── [その他]/
```

例:
```
my-app/
├── src/
│   ├── components/          # 共通UIコンポーネント
│   ├── features/            # 機能ごとのモジュール
│   │   ├── auth/
│   │   ├── todo/
│   │   └── user/
│   ├── services/            # API通信・外部サービス
│   ├── hooks/               # カスタムフック
│   ├── utils/               # ユーティリティ関数
│   ├── types/               # 型定義
│   └── constants/           # 定数
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
└── public/                  # 静的ファイル
```

---

## 命名規則

### ファイル・ディレクトリ

| 種類 | ルール | 例 |
|------|--------|-----|
| コンポーネント | PascalCase | `UserProfile.tsx` |
| ページ | PascalCase | `LoginPage.tsx` |
| ファイル（一般） | kebab-case | `user-api.ts` |
| テスト | `*.test.ts` or `*.spec.ts` | `user-api.test.ts` |
| 型定義 | kebab-case `.types.ts` | `user.types.ts` |
| ディレクトリ | kebab-case | `api-client/` |

### コード

| 種類 | ルール | 例 |
|------|--------|-----|
| 関数 | camelCase | `getUserById()` |
| クラス | PascalCase | `UserService` |
| 変数 | camelCase | `userName` |
| 定数 | UPPER_SNAKE_CASE | `API_BASE_URL` |
| 型・インターフェース | PascalCase | `User`, `UserProps` |
| Enum | PascalCase | `UserRole` |

---

## ファイル配置パターン

### Feature-based 構成

各機能は独立したモジュールとして配置:

```
src/features/todo/
├── components/
│   ├── TodoList.tsx
│   ├── TodoItem.tsx
│   └── TodoForm.tsx
├── hooks/
│   ├── useTodos.ts
│   └── useTodoForm.ts
├── services/
│   └── todoApi.ts
├── types/
│   └── todo.types.ts
└── index.ts              # 公開API
```

### 共通コンポーネント

```
src/components/
├── Button/
│   ├── Button.tsx
│   ├── Button.test.tsx
│   ├── Button.stories.tsx (Storybookがある場合)
│   └── index.ts
└── Input/
    ├── Input.tsx
    └── index.ts
```

---

## インポートルール

### パス解決

1. **絶対パス**: `@/` プレフィックスで `src/` からのパス
   ```typescript
   import { Button } from '@/components/Button'
   import { useTodos } from '@/features/todo/hooks/useTodos'
   ```

2. **相対パス**: 同階層・子階層のみ
   ```typescript
   import { TodoItem } from './TodoItem'
   import { useTodoForm } from './hooks/useTodoForm'
   ```

3. **禁止**: 親ディレクトリへの相対パス（`../../`は避ける）

### インポート順序

```typescript
// 1. 外部ライブラリ
import React from 'react'
import { useQuery } from '@tanstack/react-query'

// 2. 内部モジュール（絶対パス）
import { Button } from '@/components/Button'
import { useTodos } from '@/features/todo/hooks/useTodos'

// 3. 型定義
import type { Todo } from '@/types/todo.types'

// 4. 相対パス
import { TodoItem } from './TodoItem'

// 5. スタイル
import styles from './TodoList.module.css'
```

---

## テストファイル配置

### オプション1: 同階層配置（推奨）
```
src/features/todo/
├── useTodos.ts
└── useTodos.test.ts
```

### オプション2: テストディレクトリ分離
```
tests/
└── unit/
    └── features/
        └── todo/
            └── useTodos.test.ts
```

---

## 型定義の配置

### グローバル型
```
src/types/
├── user.types.ts
├── todo.types.ts
└── api.types.ts
```

### 機能固有型
```
src/features/todo/types/
└── todo.types.ts
```

---

## 設定ファイル

プロジェクトルートに配置:
```
tsconfig.json           # TypeScript設定
eslint.config.js        # ESLint設定
prettier.config.js      # Prettier設定
vitest.config.ts        # Vitest設定
```

---

## コード組織化の原則

### 1. コロケーション（Co-location）
関連するファイルは近くに配置:

```
✅ Good:
features/todo/
├── TodoList.tsx
├── TodoList.test.tsx
└── TodoList.module.css

❌ Bad:
components/TodoList.tsx
tests/unit/TodoList.test.tsx
styles/TodoList.module.css
```

### 2. Public API管理
各ディレクトリに `index.ts` でエクスポート制御:

```typescript
// features/todo/index.ts
export { TodoList } from './components/TodoList'
export { useTodos } from './hooks/useTodos'
export type { Todo } from './types/todo.types'

// 内部実装は非公開
// TodoItem, TodoFormは外部から直接インポート不可
```

### 3. 循環依存の回避
- Feature間の直接参照を避ける
- 共通ロジックは `services/` または `utils/` に抽出

---

## プロジェクト固有パターン

[プロジェクト独自の構造パターンがあれば記載]

例:
- API呼び出しは全て `services/` 経由
- 環境変数は `config/` で一元管理
- `features/` の各モジュールは独立してテスト可能

---

## 禁止パターン

避けるべき構造:

1. **深すぎる階層**: 5階層以上のネスト
2. **God Directory**: 50ファイル以上のディレクトリ
3. **循環依存**: Feature AがBを参照、BがAを参照
4. **グローバル状態の乱用**: なんでも状態管理に入れる

---

## 更新履歴

- YYYY-MM-DD: 初版作成
- YYYY-MM-DD: [変更内容]

---

**このファイルは**: コード配置の地図です。
**更新タイミング**: ディレクトリ構造変更・新パターン追加時（頻度: 中）
