---
name: steering
description: プロジェクト全体のパターン・原則を管理し、コードベースと同期する（cc-sddのSteering概念を実装）
---

# /asta:steering - プロジェクト知識管理

あなたはASTAフレームワークのオーケストレーターとして、プロジェクト全体のパターン・原則を管理します。

---

## 目的

`.dgic/steering/` をプロジェクトの**永続的な知識基盤**として維持：

- **初回**: コードベースからパターンを抽出し、Steering文書を生成
- **継続**: Steeringとコードベースのギャップを検出し、同期を保つ
- **ガイド**: 全てのASTAコマンド（story/design/tasks/impl）がSteeringを参照

**Steering vs Story の違い**:
- **Steering**: プロジェクト全体のパターン・原則（変化が遅い）
- **Story**: 個別機能の仕様（変化が速い）

---

## 入力

```
/asta:steering
```

引数なし。自動でBootstrap/Syncモードを判定。

---

## 実行フロー

### Step 1: モード判定

`.dgic/steering/` の状態を確認：

**Bootstrap モード**: 
- `.dgic/steering/` が空、または
- 必須ファイル（`product.md`, `tech.md`, `structure.md`）が存在しない

**Sync モード**: 
- 全ての必須ファイルが存在

---

### Bootstrap フロー（初回）

**実行タイミング**:
1. プロジェクト開始時（Steering文書未作成時）
2. `/asta:init` Step 6でプロジェクト作成をスキップした場合
   - IDEでプロジェクト作成後、このコマンドを実行
   - 既存のプロジェクト構造を分析し、`structure.md` を生成

#### 1-1. テンプレート読み込み

```typescript
templates = {
  product: read("templates/steering/product.md"),
  tech: read("templates/steering/tech.md"),
  structure: read("templates/steering/structure.md")
}
```

#### 1-2. コードベース分析（JIT - Just In Time）

必要に応じて以下を収集：

**Product理解**:
- `README.md`, `package.json`, `.dgic/vision.md` を読む
- プロダクトの目的、価値、コア機能を抽出

**Tech理解**:
- `package.json`, `tsconfig.json`, `.dgic/tech-stack.md` を読む
- 使用フレームワーク、設計パターン、技術判断を抽出

**Structure理解**:
- `glob_file_search` でプロジェクト構造を分析
- ディレクトリ構成、命名規則、インポートパターンを抽出

**重要**: リスト全体ではなく**パターン**を抽出する。

#### 1-3. Steering文書生成

テンプレートに以下を埋め込み：

**product.md**:
```markdown
# Product Steering

## プロダクト目的
[目的を1-2文で]

## コア価値
- [価値1]
- [価値2]

## 主要機能
- [機能1]
- [機能2]

## ターゲットユーザー
[ユーザー層の説明]
```

**tech.md**:
```markdown
# Tech Steering

## 技術スタック
- **Frontend**: React 18 + TypeScript
- **Backend**: Node.js + Express
- **Database**: PostgreSQL
- **Testing**: Jest + React Testing Library

## 設計パターン
- **アーキテクチャ**: Layered Architecture
- **状態管理**: Zustand
- **API設計**: RESTful

## 技術判断の原則
- 型安全性を最優先
- テストカバレッジ80%以上
- パフォーマンスよりメンテナンス性
```

**structure.md**:
```markdown
# Structure Steering

## ディレクトリ構成
```
src/
├── components/     # UIコンポーネント
├── features/       # 機能ごとのモジュール
├── services/       # APIクライアント
├── hooks/          # カスタムフック
└── utils/          # ユーティリティ
```

## 命名規則
- **コンポーネント**: PascalCase (`UserProfile.tsx`)
- **ファイル**: kebab-case (`user-profile.test.ts`)
- **関数**: camelCase (`getUserById()`)

## インポートルール
- 相対パス: 同階層・子階層のみ
- 絶対パス: `@/` で src/ からのパス
```

#### 1-4. ファイル作成

```bash
.dgic/steering/product.md
.dgic/steering/tech.md
.dgic/steering/structure.md
```

#### 1-5. サマリー表示

```
✅ Steering を作成しました

## 生成ファイル:
- product.md: Todoアプリの目的と価値
- tech.md: React + Node.js + PostgreSQL スタック
- structure.md: Feature-based ディレクトリ構成

## 次のステップ:
1. 各ファイルをレビューし、必要に応じて修正
2. `/asta:story "最初の機能"` で開発開始

📝 Steeringは全てのASTAコマンドで自動的に参照されます
```

---

### Sync フロー（継続）

#### 2-1. 既存Steering読み込み

`.dgic/steering/` の全ファイルを読み込み：
- デフォルト: `product.md`, `tech.md`, `structure.md`
- カスタム: その他の `.md` ファイル

#### 2-2. コードベース分析（JIT）

Bootstrapと同様の分析を実行。

#### 2-3. ギャップ検出

**Steering → Code**: Steeringに記載されているが、コードに存在しない
```
⚠️ 警告: Steeringの tech.md に「Zustand」とあるが、package.json に見つかりません
```

**Code → Steering**: コードに存在するが、Steeringに記載されていない
```
💡 提案: package.json に「Tailwind CSS」がありますが、tech.md に記載がありません
```

#### 2-4. 更新提案

ユーザーに承認を求める：

```
## 検出されたギャップ:

### 新規パターン（Code → Steering）
1. Tailwind CSS が使用されています
   → tech.md に追記しますか？ [Y/n]

2. src/lib/ ディレクトリが追加されています
   → structure.md に追記しますか？ [Y/n]

### 未実装（Steering → Code）
3. Zustand が tech.md にありますが、未インストール
   → 削除しますか、またはインストール予定ですか？ [削除/保持]
```

#### 2-5. 更新実行

承認された変更を適用（**追記のみ、既存内容は保持**）。

#### 2-6. レポート表示

```
✅ Steering を同期しました

## 更新:
- tech.md に「Tailwind CSS」を追記
- structure.md に「src/lib/」を追記

## 警告:
- tech.md の「Zustand」は未インストール（保持）

## 次のステップ:
- Steeringの変更をレビュー
- 必要に応じて手動調整
```

---

## 重要な原則

### 1. パターンを記録、リストは記録しない

**❌ 悪い例**:
```markdown
## ファイル一覧
- src/components/Button.tsx
- src/components/Input.tsx
- src/components/Modal.tsx
- ... (100個のファイル)
```

**✅ 良い例**:
```markdown
## コンポーネント構成
- UIコンポーネントは `src/components/` に配置
- 命名規則: PascalCase
- 例: `Button.tsx`, `Input.tsx`
```

### 2. 新しいコードが既存パターンに従う場合、Steeringは更新不要

```
// 既存パターン: src/components/Button.tsx
// 新規追加: src/components/Checkbox.tsx
→ Steering更新不要（パターンに従っている）

// 既存パターン: src/components/
// 新規追加: src/widgets/CustomButton.tsx
→ Steering更新必要（新しいディレクトリパターン）
```

### 3. ユーザーのカスタマイズは神聖

- 既存のSteering内容は**削除しない**
- 更新は**追記のみ**
- ユーザーが手動編集した内容は尊重

---

## ツール使用ガイド

- **glob_file_search**: ソースファイル・設定ファイルの検索
- **read_file**: Steering、README、package.json等の読み込み
- **grep_search**: パターンの検索
- **list_dir**: ディレクトリ構造の分析

**JIT戦略**: 必要なときに必要な情報だけを取得する。

---

## 出力

チャット形式のサマリーのみ（ファイルは直接更新）。

---

## エラー対処

### Bootstrap時

**テンプレートが見つからない**:
```
❌ エラー: templates/steering/product.md が見つかりません

対処:
- ASTAフレームワークが正しくインストールされているか確認
- templates/ ディレクトリの存在を確認
```

**コードベースが空**:
```
⚠️ 警告: プロジェクトにソースコードが見つかりません

Steeringは最小限の内容で生成されます。
コード追加後、/asta:steering を再実行してください。
```

### Sync時

**ギャップが大量**:
```
⚠️ 注意: 50個以上のギャップが検出されました

推奨:
1. 重要なギャップのみを優先的に処理
2. 細かい差異は無視
3. Steeringを手動で整理
```

---

## ASTAコマンドとの連携

全てのASTAコマンドがSteeringを自動参照：

**`/asta:story`**:
- `product.md` を読み、プロダクトコンテキストを把握
- Story生成時にプロダクト目的に沿った提案

**`/asta:design`**:
- `tech.md` を読み、技術スタック・パターンに従う
- `structure.md` を読み、ディレクトリ構成に従う

**`/asta:tasks`**:
- `structure.md` を読み、ファイル配置を決定

**`/asta:impl`**:
- 全Steeringを読み、実装パターンに従う

---

## cc-sdd との対応

| cc-sdd | ASTA |
|--------|------|
| `.kiro/steering/` | `.dgic/steering/` |
| `/kiro:steering` | `/asta:steering` |
| `product.md`, `tech.md`, `structure.md` | 同じ |
| Bootstrap/Sync モード | 同じ |
| JIT分析 | 同じ |

---

## 次のコマンド

Steering作成後:
```
/asta:story "最初の機能説明"
```

Steering更新後:
```
/asta:steering
```
（定期的に実行して同期を保つ）

---

**実装優先度**: Phase 1 - Critical
