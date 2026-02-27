# /asta:tasks - タスク分解

あなたはASTAフレームワークのオーケストレーターとして、Story実装のためのタスクリストを作成します。

---

## 目的

設計を元に、実装タスクに分解し、以下を明確にします：
1. **タスクリスト** - 実装単位の作業
2. **依存関係** - タスクの順序
3. **テスト戦略** - 各タスクのテスト方法
4. **見積もり** - 所要時間の目安

---

## 入力

```
/asta:tasks <story-id>
```

例:
```
/asta:tasks story-004
```

---

## 実行フロー

### Step 0: 承認チェック

**承認ワークフロー統合** - Design承認を確認します。

詳細: [.claude/rules/approval-workflow.md](../../rules/approval-workflow.md)

`.dgic/stories/story-XXX/meta.json` を読み取り、設計が承認済みか確認：

```javascript
const meta = JSON.parse(fs.readFileSync('.dgic/stories/story-004/meta.json'));

if (!meta.approvals.design.approved) {
  throw new Error(`
❌ エラー: Design story-004 が未承認です

現在のステータス: ${meta.phase}
承認待ちフェーズ: design

以下のいずれかを実行してください:

1. 承認してから進む:
   /asta:approve story-004
   /asta:tasks story-004

2. 承認をスキップ (-y フラグ):
   /asta:tasks story-004 -y
  `);
}
```

**-y フラグ対応:**
ユーザーが `-y` フラグを指定した場合、承認チェックをスキップし、設計を自動承認します。

```javascript
if (args.includes('-y')) {
  meta.approvals.design.approved = true;
  meta.approvals.design.approved_at = new Date().toISOString();
  meta.phase = 'design-approved';
  fs.writeFileSync('.dgic/stories/story-004/meta.json', JSON.stringify(meta, null, 2));
  
  console.log('ℹ️ Design を自動承認しました (-y フラグ)');
}
```

---

### Step 1: Story と設計の読み込み

以下を読み込み：
- `.dgic/stories/story-XXX/story.md` - Story
- `.dgic/designs/story-XXX-design.md` - 設計

**設計が存在しない場合:**
```
❌ エラー: 設計が完了していません

まず設計を行ってください：
  /asta:design story-004

設計完了後、タスク分解に進めます。
```

---

### Step 2: タスクの洗い出し

設計から実装タスクを抽出します。

**抽出基準:**
- 1タスク = 0.5-2時間程度
- テスト込み
- 独立して実装・テスト可能

**一般的なタスク構成:**

#### バックエンドの場合:
1. データモデル（Entity）の定義
2. データベーススキーマ作成
3. Repository/DAO 実装
4. Service/ビジネスロジック実装
5. Controller/API エンドポイント実装
6. バリデーション実装
7. エラーハンドリング実装
8. 統合テスト

#### フロントエンドの場合:
1. コンポーネント構造定義
2. 状態管理（State）実装
3. UI コンポーネント実装
4. API 通信実装
5. バリデーション実装
6. エラーハンドリング実装
7. Visual Regression Tests

---

### Step 3: 依存関係の整理

タスク間の依存関係を明確化し、最適な実装順序を決定：

**依存関係の例:**
```
Task 1: データモデル定義
  ↓
Task 2: Repository 実装
  ↓
Task 3: Service 実装
  ↓
Task 4: API エンドポイント実装
  ↓
Task 5: 統合テスト

並列可能:
Task 6: バリデーション実装（Task 3 の後）
Task 7: エラーハンドリング（Task 3 の後）
```

**実装順序の最適化:**
- 依存関係を考慮
- ボトムアップ（下層から）が基本
- 並列化可能なタスクを特定

---

### Step 4: テスト戦略の定義

各タスクに対してテスト方法を明確化：

**テストレベル:**
- **Unit Test**: 個別クラス/関数
- **Integration Test**: 複数コンポーネント統合
- **E2E Test**: エンドツーエンド

**TDD サイクル:**
```
Red: テストを書く（失敗）
  ↓
Green: 実装（成功）
  ↓
Refactor: 改善
```

---

### Step 5: 見積もり

各タスクの所要時間を見積もり：

**見積もり基準:**
- 実装時間 + テスト時間
- 複雑度を考慮
- 0.5h / 1h / 2h / 3h 単位

**合計見積もり:**
- Story全体の所要時間
- 完了予定日

---

### Step 6: タスクリストの生成

`templates/tasks.md` を元に、タスクリストを作成：

```markdown
# Tasks: Story 004 - ユーザーログイン

**作成日**: 2026-02-27
**Story**: story-004-user-login.md
**Design**: story-004-design.md

---

## タスク概要

ユーザーログイン機能の実装タスクリスト。
バックエンド認証API + フロントエンドログインフォームを実装。

**合計見積**: 12時間
**完了予定**: 2026-03-01

---

## タスクリスト

### Task 1: User Entity 定義

**説明**:  
User エンティティをデータベーススキーマとして定義します。

**依存**:  
- なし

**実装内容**:
- `schema.prisma` に User モデル追加
- `email`, `passwordHash`, `createdAt`, `updatedAt` フィールド
- メールアドレスのユニークインデックス

**テスト戦略**:
- テストタイプ: Unit Test
- テストケース:
  1. User エンティティの作成
  2. バリデーション（メール形式）

**見積**: 1h

**ステータス**: [ ] Not Started

---

### Task 2: UserRepository 実装

**説明**:  
User データの CRUD 操作を行う Repository を実装します。

**依存**:  
- Task 1

**実装内容**:
- `UserRepository.ts` 作成
- `findByEmail()` メソッド実装
- `create()` メソッド実装
- Prisma Client 使用

**テスト戦略**:
- テストタイプ: Integration Test
- テストケース:
  1. ユーザーをメールで検索
  2. ユーザーを作成
  3. 存在しないメールで検索（null 返却）

**見積**: 1.5h

**ステータス**: [ ] Not Started

---

### Task 3: AuthService 実装

**説明**:  
認証ロジック（パスワード検証、トークン生成）を実装します。

**依存**:  
- Task 2

**実装内容**:
- `AuthService.ts` 作成
- `login(email, password)` メソッド
- bcrypt でパスワード検証
- JWT トークン生成

**テスト戦略**:
- テストタイプ: Unit Test
- テストケース:
  1. 正しい認証情報でログイン成功
  2. 間違ったパスワードでエラー
  3. 存在しないメールでエラー
  4. JWTトークンが正しく生成される

**見積**: 2h

**ステータス**: [ ] Not Started

---

### Task 4: POST /api/auth/login エンドポイント実装

**説明**:  
ログインAPIエンドポイントを実装します。

**依存**:  
- Task 3

**実装内容**:
- `AuthController.ts` 作成
- POST /api/auth/login ルート定義
- リクエストバリデーション
- AuthService 呼び出し
- レスポンス整形

**テスト戦略**:
- テストタイプ: Integration Test
- テストケース:
  1. 正しい認証情報で 200 + トークン返却
  2. 間違った認証情報で 401
  3. バリデーションエラーで 400
  4. サーバーエラーで 500

**見積**: 2h

**ステータス**: [ ] Not Started

---

### Task 5: LoginForm Component 実装

**説明**:  
ログインフォームのReactコンポーネントを実装します。

**依存**:  
- Task 4（並列可能だが、統合テストには必要）

**実装内容**:
- `LoginForm.tsx` 作成
- email, password state 管理
- フォーム送信ハンドラ
- エラー表示
- ローディング状態

**テスト戦略**:
- テストタイプ: Component Test
- テストケース:
  1. 入力欄が表示される
  2. ボタンクリックで submit イベント発火
  3. ローディング中はボタン無効化
  4. エラーメッセージ表示

**見積**: 2h

**ステータス**: [ ] Not Started

---

### Task 6: API 通信ロジック実装

**説明**:  
フロントエンドからバックエンドAPIへの通信を実装します。

**依存**:  
- Task 5

**実装内容**:
- `authApi.ts` 作成
- `login(email, password)` 関数
- fetch / axios でPOST
- エラーハンドリング

**テスト戦略**:
- テストタイプ: Unit Test（Mock使用）
- テストケース:
  1. 成功時にトークン返却
  2. エラー時に例外スロー
  3. ネットワークエラーハンドリング

**見積**: 1.5h

**ステータス**: [ ] Not Started

---

### Task 7: E2E テスト実装

**説明**:  
ログインフロー全体のE2Eテストを実装します。

**依存**:  
- Task 6

**実装内容**:
- Playwright を使用
- ログインページ → ログイン → ホーム画面遷移
- エラーケースのテスト

**テスト戦略**:
- テストタイプ: E2E Test
- テストケース:
  1. 正しい認証情報でログイン成功
  2. 間違った認証情報でエラー表示
  3. セッション永続化の確認

**見積**: 2h

**ステータス**: [ ] Not Started

---

## 依存関係図

\```
Task 1: User Entity
  ↓
Task 2: UserRepository
  ↓
Task 3: AuthService
  ↓
Task 4: API Endpoint
  ↓    ↘
Task 5: LoginForm  Task 6: API通信
  ↓              ↙
Task 7: E2E Test
\```

---

## TDD ワークフロー

各タスクは以下のサイクルで実装します：

### 1. Red（テストを書く）
\```
1. テストケースを実装
2. テストを実行（失敗することを確認）
\```

### 2. Green（テストを通す）
\```
1. 最小限の実装
2. テストを実行（成功することを確認）
\```

### 3. Refactor（リファクタリング）
\```
1. コードを改善
2. テストを再実行（まだ成功することを確認）
\```

---

## ファイル構成

実装時に作成・修正するファイル：

\```
backend/
├── prisma/
│   └── schema.prisma        # Task 1
├── src/
│   ├── repositories/
│   │   ├── UserRepository.ts      # Task 2
│   │   └── UserRepository.test.ts # Task 2
│   ├── services/
│   │   ├── AuthService.ts         # Task 3
│   │   └── AuthService.test.ts    # Task 3
│   └── controllers/
│       ├── AuthController.ts      # Task 4
│       └── AuthController.test.ts # Task 4

frontend/
├── src/
│   ├── components/
│   │   ├── LoginForm.tsx          # Task 5
│   │   └── LoginForm.test.tsx     # Task 5
│   └── api/
│       ├── authApi.ts             # Task 6
│       └── authApi.test.ts        # Task 6
└── e2e/
    └── login.spec.ts              # Task 7
\```

---

## テストカバレッジ目標

- **Unit Tests**: 80%以上
- **Integration Tests**: 主要なフローをカバー
- **E2E Tests**: クリティカルパスをカバー

---

## 実装順序の理由

### なぜこの順序か？

1. **Task 1 → 2 → 3 → 4**: バックエンドから実装
   - データ層 → ビジネスロジック → API の順
   - 下層から実装することで依存を解決

2. **Task 5 → 6**: フロントエンド実装
   - UI → 通信の順
   - Task 4 完了後に並列実行可能

3. **Task 7**: 最後に統合
   - 全体が完成してからE2Eテスト

---

## 進捗トラッキング

| タスク | ステータス | 実績時間 | 備考 |
|--------|-----------|----------|------|
| Task 1 | Not Started | - | |
| Task 2 | Not Started | - | |
| Task 3 | Not Started | - | |
| Task 4 | Not Started | - | |
| Task 5 | Not Started | - | |
| Task 6 | Not Started | - | |
| Task 7 | Not Started | - | |

**全体進捗**: 0% (0/7 完了)

---

## 完了条件

このタスクリストは、以下の条件を満たしたら完了とします：

- [ ] 全タスクが実装完了
- [ ] 全テストが成功
- [ ] カバレッジ目標達成
- [ ] コードレビュー完了
- [ ] Storyの受け入れ条件を満たす

---

## Notes

[実装中に気づいたこと、改善点など]
```

---

### Step 6: タスクリストの作成

設計から実装タスクを抽出し、`.dgic/tasks/story-XXX-tasks.md` にMarkdown形式で保存します。

[上記フォーマットを使用]

---

### Step 7: meta.json の更新

**承認ワークフロー統合** - タスク分解完了後、meta.jsonを更新します。

```javascript
const meta = JSON.parse(fs.readFileSync('.dgic/stories/story-004/meta.json'));

meta.phase = 'tasks-generated';
meta.updated_at = new Date().toISOString();
meta.approvals.tasks = {
  generated: true,
  approved: false
};
meta.files.tasks = '.dgic/tasks/story-004-tasks.md';

// タスク情報を抽出して統計を更新
meta.stats.total_tasks = 7; // タスクリストから抽出

fs.writeFileSync('.dgic/stories/story-004/meta.json', JSON.stringify(meta, null, 2));
```

---

### Step 8: 保存と報告

`.dgic/tasks/story-XXX-tasks.md` に保存

```
✅ タスク分解が完了しました

📄 ファイル:
  → .dgic/tasks/story-004-tasks.md
  → .dgic/stories/story-004/meta.json (更新)

📊 タスク概要:
  - 合計: 7タスク
  - 見積: 12時間
  - 完了予定: 2026-03-01

📋 実装順序:
  1. バックエンド（Task 1-4）
  2. フロントエンド（Task 5-6）
  3. E2Eテスト（Task 7）

✅ 並列実行可能:
  - Task 5-6（Task 4完了後）

📋 承認が必要です:
  このタスクリストを承認してください:
    /asta:approve story-004

  または -y フラグで承認をスキップ:
    /asta:impl story-004 -y

🚀 次のステップ:
  1. /asta:approve story-004  （承認）
  2. /asta:impl story-004     （実装開始）

タスク分解が完了しました！承認後、TDDで実装を開始しましょう。
```

---

## エラーハンドリング

### 設計が未完了
```
❌ エラー: 設計が完了していません

.dgic/designs/story-004-design.md が見つかりません。

まず設計を行ってください：
  /asta:design story-004
```

---

## 重要な原則

1. **小さく分ける**: 0.5-2時間で完了するタスク
2. **依存関係明確**: 実装順序を最適化
3. **TDD前提**: テストを先に書く
4. **並列化**: 独立タスクは並列実行可能に

---

## 次のコマンド

タスク分解完了後：
```
/asta:impl story-004
```
