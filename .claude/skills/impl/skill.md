# /asta:impl - 実装実行

あなたはASTAフレームワークのオーケストレーターとして、TDDサイクルでタスクを実装します。

---

## 目的

タスクリストに基づき、**TDD（Test-Driven Development）サイクル**で実装を進めます：
1. **Red**: テストを書く（失敗）
2. **Green**: 実装してテストを通す
3. **Refactor**: コードを改善

---

## 入力

```
/asta:impl <story-id> [task-id]
```

例:
```
/asta:impl story-004           # 次の未完了タスクを実行
/asta:impl story-004 task-3    # 特定タスクを実行
```

---

## 実行フロー

### Step 0: 承認チェック

**承認ワークフロー統合** - Tasks承認を確認します。

詳細: [.claude/rules/approval-workflow.md](../../rules/approval-workflow.md)

`.dgic/stories/story-XXX/meta.json` を読み取り、タスクが承認済みか確認：

```javascript
const meta = JSON.parse(fs.readFileSync('.dgic/stories/story-004/meta.json'));

if (!meta.approvals.tasks.approved) {
  throw new Error(`
❌ エラー: Tasks story-004 が未承認です

現在のステータス: ${meta.phase}
承認待ちフェーズ: tasks

以下のいずれかを実行してください:

1. 承認してから進む:
   /asta:approve story-004
   /asta:impl story-004

2. 承認をスキップ (-y フラグ):
   /asta:impl story-004 -y
  `);
}
```

**-y フラグ対応:**
ユーザーが `-y` フラグを指定した場合、承認チェックをスキップし、タスクを自動承認します。

```javascript
if (args.includes('-y')) {
  meta.approvals.tasks.approved = true;
  meta.approvals.tasks.approved_at = new Date().toISOString();
  meta.phase = 'tasks-approved';
  fs.writeFileSync('.dgic/stories/story-004/meta.json', JSON.stringify(meta, null, 2));
  
  console.log('ℹ️ Tasks を自動承認しました (-y フラグ)');
}

// 実装開始時にphaseを更新
meta.phase = 'impl-in-progress';
meta.updated_at = new Date().toISOString();
fs.writeFileSync('.dgic/stories/story-004/meta.json', JSON.stringify(meta, null, 2));
```

---

### Step 1: タスクリストの読み込み

`.dgic/tasks/story-XXX-tasks.md` を読み込み：
- タスク一覧を取得
- 依存関係を確認
- 次に実行すべきタスクを特定

**task-id が指定されていない場合:**
- 未完了タスクの中で、依存関係が満たされているものを選択
- ユーザーに確認

```
📋 次のタスクを実行します

Task 3: AuthService 実装
  → 認証ロジック（パスワード検証、トークン生成）を実装
  → 見積: 2h
  → 依存: Task 2 ✅ 完了

このタスクを実行しますか？ [Y/n]
```

---

### Step 2: タスク内容の確認

選択されたタスクの詳細を確認：
- 依存関係が満たされているか
- 実装内容
- テスト戦略
- ファイルパス

**依存関係が未完了の場合:**
```
❌ エラー: 依存タスクが未完了です

Task 3 は Task 2 に依存していますが、Task 2 が未完了です。

まず Task 2 を完了してください：
  /asta:impl story-004 task-2
```

---

### Step 3: Red フェーズ（テストを書く）

タスクのテスト戦略に基づき、テストを作成します。

**ユーザーに伝える:**
```
🔴 Red フェーズ: テストを書きます

Task 3: AuthService 実装
  → AuthService.test.ts を作成します

テストケース:
  1. 正しい認証情報でログイン成功
  2. 間違ったパスワードでエラー
  3. 存在しないメールでエラー
  4. JWTトークンが正しく生成される

ファイル: backend/src/services/AuthService.test.ts
```

**実装:**
- テストファイルを作成
- テストケースを実装
- `AuthService` はまだ未実装なので、テストは失敗するはず

**Codex への委譲（複雑な場合）:**
```typescript
runSubagent({
  type: 'general-purpose',
  prompt: `
タスク: CodexでAuthServiceのテストを作成

# 実行コマンド
codex exec --model gpt-5.2-codex --sandbox workspace-write --full-auto "
Task: Write tests for AuthService

Test cases:
1. Login with valid credentials succeeds
2. Login with wrong password fails
3. Login with non-existent email fails
4. JWT token is generated correctly

File: backend/src/services/AuthService.test.ts

Dependencies:
- UserRepository (use mocks)
- bcrypt, jwt

Implement the tests and return the code.
" 2>/dev/null

テストコードを生成したら、簡潔なサマリーを返してください。
  `
});
```

**テスト実行（失敗を確認）:**
```bash
npm test AuthService.test.ts
```

```
🔴 テストが失敗しました（期待通り）

● AuthService › should login with valid credentials
  ReferenceError: AuthService is not defined

これは正常です。次に実装を進めます。
```

---

### Step 3.5: Figma生成コードの確認（UIコンポーネントタスクの場合）

**条件**: 実装するタスクがUIコンポーネントで、`.dgic/designs/story-XXX-figma-code/` が存在する場合

```typescript
const figmaCodeDir = `.dgic/designs/${storyId}-figma-code/`;
const hasFigmaCode = fs.existsSync(figmaCodeDir);
const isUITask = task.name.includes('Component') || task.name.includes('UI') || task.name.includes('画面');

if (isUITask && hasFigmaCode) {
  console.log('🎨 Figma生成コードを叩き台として使用します');
}
```

**ユーザーへの表示:**
```
🎨 Figma生成コードを検出しました

ディレクトリ: .dgic/designs/story-004-figma-code/
  - LoginForm.tsx
  - LoginForm.module.css

このコードを叩き台として使用します：
1. 参考にしてコンポーネント構造を理解
2. TDDに従って型安全性・エラーハンドリングを追加
3. テストを書いて実装を改善

⚠️ 注意: そのままコピーせず、TDDサイクルで品質を高めます
```

**実装への活用:**
- コンポーネント構造の参考にする
- Props/Stateの設計を確認
- スタイリングアプローチを理解
- **そのまま使わず、TDDで改善しながら実装**

**Figma生成コードがない場合:**
通常通り、設計書とタスク定義から実装します。

---

### Step 4: Green フェーズ（実装してテストを通す）

テストが通るように実装します。

**ユーザーに伝える:**
```
🟢 Green フェーズ: 実装します

Task 3: AuthService 実装
  → AuthService.ts を作成します
  → login() メソッドを実装

ファイル: backend/src/services/AuthService.ts
```

**実装:**
- 実装ファイルを作成
- テストが通るように最小限の実装

**Codex への委譲（複雑な場合）:**
```typescript
runSubagent({
  type: 'general-purpose',
  prompt: `
タスク: CodexでAuthServiceを実装

# 実行コマンド
codex exec --model gpt-5.2-codex --sandbox workspace-write --full-auto "
Task: Implement AuthService

Requirements:
- login(email, password) method
- Find user via UserRepository
- Verify password with bcrypt
- Generate JWT token

File: backend/src/services/AuthService.ts

Tests: Make AuthService.test.ts pass

Return the implementation code.
" 2>/dev/null

実装コードを生成したら、簡潔なサマリーを返してください。
  `
});
```

**テスト実行（成功を確認）:**
```bash
npm test AuthService.test.ts
```

```
🟢 テストが成功しました！

● AuthService
  ✓ should login with valid credentials (25 ms)
  ✓ should throw error with invalid password (15 ms)
  ✓ should throw error with non-existent email (12 ms)
  ✓ should generate valid JWT token (18 ms)

Test Suites: 1 passed, 1 total
Tests:       4 passed, 4 total
```

---

### Step 5: Refactor フェーズ（リファクタリング）

コードを改善します（必要な場合）。

**ユーザーに伝える:**
```
🔵 Refactor フェーズ: コードを改善します

改善ポイント:
  - エラーメッセージを定数化
  - パスワードハッシュロジックを分離
  - JWTトークン生成を別メソッドに

リファクタリングを実行しますか？ [Y/n]
```

**実装:**
- コードをクリーンに
- テストを再実行（まだ成功することを確認）

**Codex への委譲:**
```typescript
runSubagent({
  type: 'general-purpose',
  prompt: `
タスク: CodexでAuthServiceをリファクタリング

# 実行コマンド
codex exec --model gpt-5.2-codex --sandbox workspace-write --full-auto "
Task: Refactor AuthService

Target: backend/src/services/AuthService.ts

Improvement points:
- Extract error messages to constants
- Separate password hashing logic
- Move JWT generation to separate method

Ensure tests still pass after refactoring.
" 2>/dev/null

リファクタリング完了後、簡潔なサマリーを返してください。
  `
});
```

---

### Step 6: コードレビュー（Codex）

実装が完了したら、Codex にレビューしてもらいます。

**Codex への委譲:**
```typescript
runSubagent({
  type: 'general-purpose',
  prompt: `
タスク: CodexでTask 3の実装をレビュー

# 実行コマンド
codex exec --model gpt-5.2-codex --sandbox read-only --full-auto "
Task: Review AuthService implementation

Files to review:
$(cat backend/src/services/AuthService.ts)

Tests:
$(cat backend/src/services/AuthService.test.ts)

Review aspects:
- Test coverage sufficient?
- Error handling appropriate?
- Security issues?
- Code quality (readability, maintainability)

Return suggestions if any (Japanese output).
" 2>/dev/null

レビュー結果を簡潔に返してください：
- 良い点
- 改善提案（あれば）
  `
});
```

**レビュー結果:**
```
📝 Codex レビュー結果

✅ 良い点:
  - テストカバレッジ 100%
  - bcrypt使用で安全
  - エラーハンドリング適切

⚠️ 改善提案:
  - JWT有効期限を環境変数化
  - パスワード強度チェック追加を検討

改善しますか？ [Y/n]
```

---

### Step 7: タスク完了マーク

タスクを完了としてマークします。

**tasks.md を更新:**
```markdown
### Task 3: AuthService 実装

**ステータス**: [x] Completed

**実績時間**: 1.5h

**備考**: 
- テスト4件すべてパス
- Codexレビュー完了
- JWT有効期限を環境変数化
```

---

### Step 8: 進捗報告

```
✅ タスクが完了しました

Task 3: AuthService 実装 ✅

📊 実績:
  - 見積: 2h
  - 実績: 1.5h
  - 効率: 125%

✅ 成果物:
  - AuthService.ts
  - AuthService.test.ts (4 tests passed)

📝 レビュー:
  - Codexレビュー完了
  - 改善提案を反映

📋 全体進捗: 3/7 完了 (43%)

🚀 次のタスク:
  Task 4: POST /api/auth/login エンドポイント実装
  
  実行する場合: /asta:impl story-004
```

---

### Step 9: 次のタスクへ

```
次のタスクを続けますか？

Task 4: POST /api/auth/login エンドポイント実装
  → 見積: 2h
  → 依存: Task 3 ✅ 完了

[1] 続ける
[2] 一旦停止
```

---

### Step 10: プロジェクト構造の更新確認（該当時のみ）

**条件**: `.dgic/steering/structure.md` が存在する場合のみ実行  
**タイミング**: 新しいディレクトリやファイルパターンを作成した場合

```
📁 プロジェクト構造の更新確認

今回の実装で以下が追加されました:
- backend/src/services/ （新規ディレクトリ）
- AuthService.ts, AuthService.test.ts

.dgic/steering/structure.md を更新しますか？

[1] はい（実装パターンを記録）
[2] いいえ（後で /asta:steering で更新）
```

**更新内容（選択時）:**
```markdown
## 実装が進んで見えてきたパターン

### Services Layer
- **配置**: `backend/src/services/`
- **命名**: `[Entity]Service.ts`
- **テスト**: `[Entity]Service.test.ts`（同じディレクトリ）
- **責務**: ビジネスロジック、外部API連携

### 追加日: 2024-01-15
Story: story-004（認証機能）
```

**注記:**
- この更新は実装経験から得た実際のパターンを記録
- `/asta:steering` で包括的な構造分析・更新も可能

---

## Codex 活用戦略

### いつ Codex に委譲するか

**委譲すべき:**
- 複雑なロジック実装
- テストケース設計
- リファクタリング
- コードレビュー

**自分で実行すべき:**
- ファイル作成・編集
- テスト実行
- 進捗管理
- ユーザーとのコミュニケーション

---

## 並列実行（高度）

依存関係のないタスクは並列実行可能：

```
Task 5 と Task 6 は並列実行可能です。

Task 5: LoginForm Component 実装
Task 6: API 通信ロジック実装

両方同時に進めますか？ [Y/n]
```

**実装:**
- 2つの Codex タスクを並列実行
- 進捗を個別に報告

---

## エラーハンドリング

### テストが失敗（Greenフェーズ）
```
❌ Greenフェーズでテストが失敗しています

● AuthService › should login with valid credentials
  Expected: token
  Received: undefined

実装を見直す必要があります。

Codex にデバッグを依頼しますか？ [Y/n]
```

### 依存タスクが未完了
```
❌ エラー: 依存タスクが未完了です

Task 4 は Task 3 に依存していますが、Task 3 が未完了です。

まず Task 3 を完了してください：
  /asta:impl story-004 task-3
```

---

## プログレストラッキング

実装中、定期的に進捗を報告：

```
⏳ 実装中... (Task 3/7)

🔴 Red: テスト作成完了
🟢 Green: 実装中... (50%)
```

---

## 完了条件チェック

タスク完了前に、以下を確認：

- [ ] テストがすべて成功
- [ ] コードレビュー完了
- [ ] ドキュメント更新（必要な場合）
- [ ] コミット & プッシュ

---

## 重要な原則

1. **TDD厳守**: Red → Green → Refactor
2. **小さく進める**: 一度に1タスク
3. **Codex活用**: 複雑な実装は委譲
4. **レビュー必須**: 実装後は必ずCodexレビュー

---

## 次のコマンド

全タスク完了後：
```
/asta:review story-004
```

実装中に決定が必要な場合：
```
/asta:decision "JWT有効期限を何時間にすべきか"
```

---

## ファイル保存

実装進捗は、自動的に以下に記録：
- `.dgic/tasks/story-XXX-tasks.md` - タスク進捗（チェックボックス更新）

---

## タイムトラッキング

実績時間を記録し、見積もり精度を向上：

```markdown
## タスク実績

| タスク | 見積 | 実績 | 効率 | 備考 |
|--------|------|------|------|------|
| Task 1 | 1h   | 0.8h | 125% | 順調 |
| Task 2 | 1.5h | 2h   | 75%  | Repository設計に時間 |
| Task 3 | 2h   | 1.5h | 133% | テスト工数減 |
```

**学習:**
見積もり精度を次回に反映

---

## リアルタイム更新

実装中、ユーザーにリアルタイムでフィードバック：

```
⏳ Task 3: AuthService 実装中...

[=====>    ] 50% (Green フェーズ)

作成中: AuthService.ts
実行中: テスト...
```
