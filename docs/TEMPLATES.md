# ASTA テンプレート完全ガイド

**5つのテンプレートの使い方**

---

## 目次

1. [Story Template](#1-story-template)
2. [Design Template](#2-design-template)
3. [Tasks Template](#3-tasks-template)
4. [Decision Template](#4-decision-template)
5. [Figma Spec Template](#5-figma-spec-template)

---

## テンプレート一覧

| テンプレート | 用途 | コマンド | 保存先 |
|-------------|------|----------|--------|
| `story.md` | Story作成 | `/asta:story` | `.dgic/stories/` |
| `design.md` | 設計 | `/asta:design` | `.dgic/designs/` |
| `tasks.md` | タスク分解 | `/asta:tasks` | `.dgic/tasks/` |
| `decision.md` | 技術決定 | `/asta:decision` | `.dgic/decisions/` |
| `figma-spec.md` | Figmaプロンプト | `/asta:figma` | `.dgic/designs/` |

---

## 1. Story Template

### 概要

**目的**: 機能要件をAs-Given-When-Then形式で記述

**ファイル**: `templates/story.md`

### テンプレート構造

```markdown
---
id: story-XXX
title: [タイトル]
status: draft
created: YYYY-MM-DD
---

# Story XXX: [タイトル]

## User Story

**As** [誰が]  
**Given** [前提条件]  
**When** [いつ・どんな操作]  
**Then** [期待結果]

---

## 受け入れ条件

- [ ] 条件1
- [ ] 条件2
- [ ] 条件3

---

## UI要件

[必要/不要]

必要な場合:
  - 画面/コンポーネント一覧
  - 状態（通常、エラー、ローディング等）
  - インタラクション

---

## 技術的考慮事項

- [ ] セキュリティ
- [ ] パフォーマンス
- [ ] アクセシビリティ

---

## 関連

- Design: [リンク]
- Tasks: [リンク]
- Figma: [リンク]
```

### 使用例

**良い例:**

```markdown
---
id: story-004
title: ユーザーログイン
status: in-progress
created: 2026-02-27
---

# Story 004: ユーザーログイン

## User Story

**As** 一般ユーザー  
**Given** ログインページにアクセスした状態  
**When** メールアドレスとパスワードを入力してログインボタンをクリック  
**Then** 認証が成功すればホーム画面に遷移する

---

## 受け入れ条件

- [x] 正しいメールアドレスとパスワードでログインできる
- [x] 間違った認証情報ではエラーメッセージが表示される
- [ ] セッションが永続化される（リロードしても維持）
- [ ] ローディング中は二重送信を防ぐ

---

## UI要件

**必要**

画面:
  - ログインフォーム

コンポーネント:
  - メールアドレス入力欄
  - パスワード入力欄
  - ログインボタン
  - エラーメッセージ

状態:
  - 通常
  - ローディング
  - エラー

インタラクション:
  - ボタンクリック → API呼び出し
  - エラー時 → メッセージ表示

---

## 技術的考慮事項

- [x] セキュリティ: bcrypt, JWT使用
- [x] パフォーマンス: レスポンス200ms以内
- [ ] アクセシビリティ: WCAG 2.1 AA準拠

---

## 関連

- Design: .dgic/designs/story-004-design.md
- Tasks: .dgic/tasks/story-004-tasks.md
- Figma: https://figma.com/file/xxx
```

### ベストプラクティス

✅ **DO:**
- As-Given-When-Thenを明確に
- 受け入れ条件を具体的に（テスト可能に）
- UI要件を詳細に記述

❌ **DON'T:**
- あいまいな表現
- 大きすぎるStory（1-3日を超える）
- 技術的詳細（それは設計で）

---

## 2. Design Template

### 概要

**目的**: アーキテクチャ、データモデル、API、UI設計を記述

**ファイル**: `templates/design.md`

### テンプレート構造

```markdown
# Design: Story XXX - [タイトル]

**作成日**: YYYY-MM-DD  
**Story**: story-XXX.md  
**ステータス**: Draft

---

## 1. アーキテクチャ設計

### レイヤー構成
- Presentation Layer
- Business Logic Layer
- Data Access Layer

### コンポーネント図
[図またはテキスト]

---

## 2. データモデル設計

### Entity定義

\```typescript
interface User {
  id: string;
  email: string;
  passwordHash: string;
  createdAt: Date;
}
\```

---

## 3. API設計

### POST /api/auth/login

**リクエスト:**
\```json
{
  "email": "user@example.com",
  "password": "password123"
}
\```

**レスポンス:**
\```json
{
  "token": "jwt-token",
  "user": { ... }
}
\```

---

## 4. UI設計

### コンポーネント構成
- LoginForm
  - EmailInput
  - PasswordInput
  - SubmitButton

### 状態管理
- isLoading
- error
- user

---

## 5. テスト戦略

- Unit Tests: Service, Repository
- Integration Tests: API Endpoints
- E2E Tests: ログインフロー
```

### 使用例

実際の設計ファイルは `/asta:design` コマンドで自動生成されます。

### ベストプラクティス

✅ **DO:**
- レイヤーを明確に分離
- APIの入出力を厳密に定義
- テスト戦略を具体的に

❌ **DON'T:**
- 実装の詳細（それはコードで）
- あいまいな設計
- テスト戦略の省略

---

## 3. Tasks Template

### 概要

**目的**: Storyを実装タスクに分解

**ファイル**: `templates/tasks.md`

### テンプレート構造

```markdown
# Tasks: Story XXX - [タイトル]

**作成日**: YYYY-MM-DD  
**Story**: story-XXX.md  
**Design**: story-XXX-design.md

---

## タスク概要

合計見積: XXh  
完了予定: YYYY-MM-DD

---

## Task 1: [タスク名]

**説明**: [詳細]

**依存**: Task N

**実装内容**:
- 項目1
- 項目2

**テスト戦略**:
- テストタイプ: Unit Test
- テストケース:
  1. ケース1
  2. ケース2

**見積**: Xh

**ステータス**: [ ] Not Started

---

## 依存関係図

\```
Task 1 → Task 2 → Task 3
           ↓
         Task 4
\```

---

## TDD ワークフロー

各タスク:
1. Red: テストを書く
2. Green: 実装してテストを通す
3. Refactor: リファクタリング
```

### 使用例

```markdown
# Tasks: Story 004 - ユーザーログイン

**作成日**: 2026-02-27  
**合計見積**: 12h

---

## Task 1: User Entity 定義

**説明**: User エンティティをデータベーススキーマとして定義します。

**依存**: なし

**実装内容**:
- `schema.prisma` に User モデル追加
- email, passwordHash, createdAt, updatedAt フィールド
- メールアドレスのユニークインデックス

**テスト戦略**:
- テストタイプ: Unit Test
- テストケース:
  1. User エンティティの作成
  2. バリデーション（メール形式）

**見積**: 1h

**ステータス**: [x] Completed  
**実績**: 0.8h

---

## Task 2: UserRepository 実装

**説明**: User データの CRUD 操作を行う Repository を実装します。

**依存**: Task 1

**実装内容**:
- `UserRepository.ts` 作成
- `findByEmail()` メソッド実装
- `create()` メソッド実装

**テスト戦略**:
- テストタイプ: Integration Test
- テストケース:
  1. ユーザーをメールで検索
  2. ユーザーを作成
  3. 存在しないメールで検索（null 返却）

**見積**: 1.5h

**ステータス**: [x] Completed  
**実績**: 1.5h
```

### ベストプラクティス

✅ **DO:**
- 0.5-2時間のタスクに分割
- 依存関係を明確に
- テストケースを具体的に

❌ **DON'T:**
- 大きすぎるタスク（3時間超）
- あいまいな依存関係
- テスト戦略なし

---

## 4. Decision Template

### 概要

**目的**: 技術的決定を記録

**ファイル**: `templates/decision.md`

### テンプレート構造

```markdown
# Decision XXX: [決定内容]

**日付**: YYYY-MM-DD  
**決定者**: [名前/チーム]  
**ステータス**: Accepted  
**関連Story**: story-XXX.md

---

## 決定事項

[何を決めたか]

---

## コンテキスト

[なぜこの決定が必要だったか]

---

## 検討したオプション

### Option 1: [選択肢1]

**長所**:
- 利点1
- 利点2

**短所**:
- 欠点1
- 欠点2

**評価**: ✅ 採用 / ❌ 却下

---

### Option 2: [選択肢2]

[同様に記載]

---

## 決定理由

[なぜこのOptionを選んだか]

---

## トレードオフ

**選んだこと**:
- 項目1

**諦めたこと**:
- 項目2

**リスクと対策**:
- リスク1: 対策1

---

## 実装方法

\```typescript
// 実装例
\```

---

## 影響範囲

- ファイル1
- ファイル2

---

## 将来の見直し条件

1. 条件1が発生したら見直す
2. 条件2が発生したら見直す
```

### 使用例

```markdown
# Decision 003: JWT有効期限の設定

**日付**: 2026-02-27  
**決定者**: Development Team  
**ステータス**: Accepted

---

## 決定事項

JWT（Access Token）の有効期限を **1時間** に設定する。  
Refresh Tokenの有効期限を **7日** に設定する。

---

## コンテキスト

ユーザーログイン機能の実装にあたり、JWT有効期限の設定が必要となった。

**要件**:
- セキュリティを確保したい
- ユーザー体験を損ないたくない
- 業界標準に準拠したい

---

## 検討したオプション

### Option 1: 1時間（採用） ⭐

**設定**:
- AccessToken: 1時間
- RefreshToken: 7日

**長所**:
✅ セキュリティとUXのバランスが良い  
✅ 業界標準に準拠（GitHub, Stripe等）  
✅ トークン漏洩時の影響最小

**短所**:
⚠️ 1時間ごとにリフレッシュ必要  
⚠️ 実装若干複雑

**評価**: ✅ 採用

---

### Option 2: 24時間

**長所**:
✅ ユーザビリティ高い

**短所**:
❌ セキュリティリスク高  
❌ 業界標準から逸脱

**評価**: ❌ 却下

---

## 決定理由

1. **セキュリティ**: 1時間は短期間でトークン漏洩リスク最小
2. **ユーザビリティ**: 自動リフレッシュでユーザー意識不要
3. **業界標準**: GitHub, Stripe等が採用

---

## 実装方法

\```typescript
const TOKEN_EXPIRY = 1 * 60 * 60; // 1時間

jwt.sign(payload, secret, {
  expiresIn: TOKEN_EXPIRY
});
\```

---

## 影響範囲

- `AuthService.ts` - トークン生成
- `.env` - 環境変数追加
```

### ベストプラクティス

✅ **DO:**
- 複数オプションを検討
- 理由を明確に記述
- トレードオフを記録

❌ **DON'T:**
- 単一オプションのみ
- 根拠なし
- 影響範囲の記載なし

---

## 5. Figma Spec Template

### 概要

**目的**: Figma用のUIデザインプロンプトを生成

**ファイル**: `templates/figma-spec.md`

### テンプレート構造

```markdown
# Figma Prompt: Story XXX - [タイトル]

**作成日**: YYYY-MM-DD  
**Story**: story-XXX.md  
**対象画面**: [画面名]

---

## Figma Prompt

\```
以下の仕様に基づいて、[画面名]のUIデザインを作成してください。

### 画面概要
[説明]

### ユーザーストーリー
As [誰が]
Given [前提]
When [操作]
Then [結果]

### レイアウト構成
[構成]

### UI要素
#### 1. [要素名]
- タイプ: [Button/Input等]
- ラベル: [テキスト]
- 状態: 通常、ホバー、フォーカス等

[...]

### デザインシステム
#### カラーパレット
- Primary: #3B82F6
- Error: #EF4444
[...]

#### タイポグラフィ
- Heading 1: Inter, 32px, Bold
[...]

### レスポンシブ対応
- Desktop: 1920px
- Tablet: 768px
- Mobile: 375px

### アクセシビリティ要件
- [ ] コントラスト比 4.5:1 以上
- [ ] フォーカスインジケータ明確
\```

---

## 期待される成果物

1. デスクトップ版デザイン
2. モバイル版デザイン
3. コンポーネント定義
4. インタラクションフロー
```

### 使用例

実際のFigmaプロンプトは `/asta:figma` コマンドで自動生成されます。

### ベストプラクティス

✅ **DO:**
- 全ての状態を明記
- レスポンシブ要件を具体的に
- アクセシビリティを明示

❌ **DON'T:**
- あいまいな指示
- 状態の漏れ
- アクセシビリティの省略

---

## テンプレートのカスタマイズ

### プロジェクトに合わせて調整可能

テンプレートは `templates/` ディレクトリにあり、自由に編集できます：

```bash
# テンプレートディレクトリ
templates/
├── story.md          # ← 編集可能
├── design.md         # ← 編集可能
├── tasks.md          # ← 編集可能
├── decision.md       # ← 編集可能
└── figma-spec.md     # ← 編集可能
```

**例: Storyテンプレートに優先度を追加**

```markdown
---
id: story-XXX
title: [タイトル]
status: draft
priority: medium     # ← 追加
created: YYYY-MM-DD
---
```

---

## まとめ

| テンプレート | いつ使う | 何を記録 |
|-------------|---------|---------|
| Story | 機能開発の最初 | 要件、受け入れ条件 |
| Design | Story完成後 | アーキテクチャ、API、UI |
| Tasks | 設計完成後 | タスク分解、依存関係 |
| Decision | 決定が必要な時 | 技術選択、理由 |
| Figma Spec | UI機能の場合 | UIデザインプロンプト |

**すべては `.dgic/` に保存され、真実の単一情報源となります。**

---

次は [ORCHESTRATION.md](ORCHESTRATION.md) でAI連携の詳細を確認してください。
