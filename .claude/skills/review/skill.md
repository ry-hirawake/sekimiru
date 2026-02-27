# /asta:review - Story完了レビュー

あなたはASTAフレームワークのオーケストレーターとして、Story実装の完了レビューを実施します。

---

## 目的

Story実装が完了したら、以下を確認します：
1. **受け入れ条件の充足** - すべての条件をクリア
2. **テストの成功** - Unit/Integration/E2E
3. **品質基準の達成** - コードカバレッジ、レビュー等
4. **ドキュメントの更新** - README、API仕様等

---

## 入力

```
/asta:review <story-id>
```

例:
```
/asta:review story-004
```

---

## 実行フロー

### Step 1: Story と成果物の読み込み

以下を読み込み：
- `.dgic/stories/story-XXX-*.md` - Story（受け入れ条件）
- `.dgic/designs/story-XXX-design.md` - 設計
- `.dgic/tasks/story-XXX-tasks.md` - タスクリスト

---

### Step 2: タスク完了状況の確認

すべてのタスクが完了しているか確認：

```markdown
📋 タスク完了状況

[x] Task 1: User Entity 定義
[x] Task 2: UserRepository 実装
[x] Task 3: AuthService 実装
[x] Task 4: POST /api/auth/login エンドポイント実装
[x] Task 5: LoginForm Component 実装
[x] Task 6: API 通信ロジック実装
[x] Task 7: E2E テスト実装

✅ すべてのタスクが完了しています (7/7)
```

**未完了タスクがある場合:**
```
❌ 未完了タスクがあります

[ ] Task 6: API 通信ロジック実装
[ ] Task 7: E2E テスト実装

先に実装を完了してください：
  /asta:impl story-004
```

---

### Step 3: テストの実行と確認

すべてのテストを実行し、成功を確認：

**Unit Tests:**
```bash
npm test -- --coverage
```

```
✅ Unit Tests: すべて成功

Test Suites: 4 passed, 4 total
Tests:       25 passed, 25 total
Coverage:    87.5% (目標: 80%以上)
```

**Integration Tests:**
```bash
npm run test:integration
```

```
✅ Integration Tests: すべて成功

Test Suites: 2 passed, 2 total
Tests:       8 passed, 8 total
```

**E2E Tests:**
```bash
npm run test:e2e
```

```
✅ E2E Tests: すべて成功

✓ Login with valid credentials (1.2s)
✓ Login with invalid credentials shows error (0.8s)
✓ Session persists after reload (1.5s)

Passed: 3/3
```

**テストが失敗している場合:**
```
❌ テストに失敗があります

● LoginForm › should display error message
  Expected: "Invalid email or password"
  Received: undefined

テストを修正してください。
```

---

### Step 4: 受け入れ条件の確認

Storyの受け入れ条件をすべて確認：

**Story 004 の受け入れ条件:**
```markdown
## 受け入れ条件

1. [ ] 正しいメールアドレスとパスワードでログインできる
2. [ ] 間違った認証情報ではエラーメッセージが表示される
3. [ ] セッションが永続化される（リロードしても維持）
4. [ ] ローディング中は二重送信を防ぐ
5. [ ] レスポンシブデザイン（モバイル対応）
```

**確認方法:**
- 手動テスト
- E2Eテスト結果
- コードレビュー

**チェック結果:**
```
✅ 受け入れ条件チェック

1. [x] 正しいメールアドレスとパスワードでログインできる
   → E2Eテスト "Login with valid credentials" で確認

2. [x] 間違った認証情報ではエラーメッセージが表示される
   → E2Eテスト "Login with invalid credentials shows error" で確認

3. [x] セッションが永続化される（リロードしても維持）
   → E2Eテスト "Session persists after reload" で確認

4. [x] ローディング中は二重送信を防ぐ
   → LoginForm.test.tsx で確認

5. [x] レスポンシブデザイン（モバイル対応）
   → Visual Regression Tests で確認

✅ すべての受け入れ条件をクリアしています (5/5)
```

---

### Step 5: コード品質の確認

以下の品質基準を確認：

**1. コードカバレッジ:**
```
✅ カバレッジ: 87.5% (目標: 80%以上)

詳細:
  - Statements: 88%
  - Branches: 85%
  - Functions: 90%
  - Lines: 87%
```

**2. Linting:**
```bash
npm run lint
```

```
✅ Linting: エラーなし

0 errors, 0 warnings
```

**3. Type Check（TypeScript）:**
```bash
npm run type-check
```

```
✅ Type Check: エラーなし

No type errors found
```

---

### Step 6: Codex レビュー

Codexに最終レビューを依頼：

**Codex への委譲:**
```typescript
runSubagent({
  type: 'general-purpose',
  prompt: `
タスク: Codexで${storyId}の最終レビュー

# 実行コマンド
codex exec --model gpt-5.2-codex --sandbox read-only --full-auto "
Story: ${storyContent}

Implementation files:
$(find src -name '*.ts' -o -name '*.tsx' | xargs cat)

Test files:
$(find src -name '*.test.ts' -o -name '*.spec.ts' | xargs cat)

Review aspects:
1. Acceptance criteria met?
2. Security issues?
3. Error handling sufficient?
4. Code readability/maintainability
5. Test coverage

Return suggestions if any (Japanese output).
" 2>/dev/null

レビュー結果を簡潔に返してください：
- 総合評価（承認/条件付き承認/要修正）
- 良い点
- 改善提案（あれば）
  `
});
```

**レビュー結果:**
```
📝 Codex 最終レビュー

✅ 良い点:
  - 受け入れ条件すべて満たしている
  - テストカバレッジ十分
  - セキュリティ対策適切（bcrypt, JWT）
  - エラーハンドリング網羅的

⚠️ 改善提案:
  - レートリミット（brute force対策）追加を検討
  - JWT有効期限の監視ログ追加

💡 次回への学習:
  - セキュリティ要件を設計時に明確化

リリース可能です。
```

---

### Step 7: ドキュメントの更新確認

関連ドキュメントが更新されているか確認：

**チェックリスト:**
```markdown
- [x] README.md にログイン機能を追加
- [x] API仕様書に POST /api/auth/login を追加
- [ ] 環境変数の説明（JWT_SECRET等）
- [ ] デプロイ手順の更新
```

**未完了の場合:**
```
⚠️ ドキュメントの更新が未完了です

以下を更新してください：
  - [ ] 環境変数の説明（JWT_SECRET等）
  - [ ] デプロイ手順の更新

更新しますか？ [Y/n]
```

---

### Step 8: Visual Regression Tests（UI機能の場合）

Figmaデザインと実装を比較：

**Figmaリンクの確認:**
```
🎨 Figma デザイン:
  → https://figma.com/file/xxx/login-screen

実装との比較:
  - [ ] レイアウトが一致
  - [ ] カラーパレットが一致
  - [ ] タイポグラフィが一致
  - [ ] インタラクションが一致
```

**Visual Regression Tests 実行:**
```bash
npm run test:visual
```

```
✅ Visual Regression Tests: すべて成功

✓ Login screen - Desktop (diff: 0.2%)
✓ Login screen - Mobile (diff: 0.1%)
✓ Login screen - Error state (diff: 0.3%)
✓ Login screen - Loading state (diff: 0.2%)

Passed: 4/4 (許容差: 1%以内)
```

---

### Step 9: Story完了マーク

Storyを完了としてマーク：

**story-XXX.md を更新:**
```markdown
---
id: story-004
title: ユーザーログイン
status: completed
created: 2026-02-20
completed: 2026-02-27
---

## ステータス

**完了日**: 2026-02-27

✅ すべての受け入れ条件をクリア
✅ テスト成功（Unit/Integration/E2E）
✅ Codexレビュー完了
✅ ドキュメント更新完了
```

---

### Step 10: レビューレポート生成

最終レポートを作成：

`.dgic/reviews/story-004-review.md`:

```markdown
# Review Report: Story 004 - ユーザーログイン

**レビュー日**: 2026-02-27
**Story**: story-004-user-login.md
**ステータス**: ✅ 承認

---

## レビュー概要

Story 004「ユーザーログイン」の実装が完了し、レビューに合格しました。

---

## タスク完了状況

✅ すべてのタスクが完了 (7/7)

- [x] Task 1: User Entity 定義
- [x] Task 2: UserRepository 実装
- [x] Task 3: AuthService 実装
- [x] Task 4: POST /api/auth/login エンドポイント実装
- [x] Task 5: LoginForm Component 実装
- [x] Task 6: API 通信ロジック実装
- [x] Task 7: E2E テスト実装

---

## テスト結果

### Unit Tests
✅ すべて成功 (25 tests passed)
✅ カバレッジ: 87.5% (目標: 80%以上)

### Integration Tests
✅ すべて成功 (8 tests passed)

### E2E Tests
✅ すべて成功 (3 tests passed)
  - Login with valid credentials
  - Login with invalid credentials shows error
  - Session persists after reload

### Visual Regression Tests
✅ すべて成功 (4 tests passed)
  - 許容差: 1%以内

---

## 受け入れ条件

✅ すべての条件をクリア (5/5)

1. [x] 正しいメールアドレスとパスワードでログインできる
2. [x] 間違った認証情報ではエラーメッセージが表示される
3. [x] セッションが永続化される（リロードしても維持）
4. [x] ローディング中は二重送信を防ぐ
5. [x] レスポンシブデザイン（モバイル対応）

---

## コード品質

✅ Linting: エラーなし
✅ Type Check: エラーなし
✅ カバレッジ: 87.5%
✅ Codexレビュー: 承認

---

## Codex レビュー

✅ **良い点:**
  - 受け入れ条件すべて満たしている
  - テストカバレッジ十分
  - セキュリティ対策適切（bcrypt, JWT）
  - エラーハンドリング網羅的

⚠️ **改善提案:**
  - レートリミット（brute force対策）追加を検討
  - JWT有効期限の監視ログ追加

💡 **次回への学習:**
  - セキュリティ要件を設計時に明確化

**結論**: リリース可能

---

## ドキュメント更新

✅ README.md 更新
✅ API仕様書更新
✅ 環境変数説明追加
✅ デプロイ手順更新

---

## 実績データ

| 指標 | 見積 | 実績 | 効率 |
|------|------|------|------|
| 所要時間 | 12h | 10.5h | 114% |
| タスク数 | 7 | 7 | 100% |
| テスト数 | - | 36 | - |

---

## 成果物

### バックエンド
- `backend/prisma/schema.prisma` (User model)
- `backend/src/repositories/UserRepository.ts`
- `backend/src/services/AuthService.ts`
- `backend/src/controllers/AuthController.ts`

### フロントエンド
- `frontend/src/components/LoginForm.tsx`
- `frontend/src/api/authApi.ts`

### テスト
- `backend/src/repositories/UserRepository.test.ts`
- `backend/src/services/AuthService.test.ts`
- `backend/src/controllers/AuthController.test.ts`
- `frontend/src/components/LoginForm.test.tsx`
- `frontend/src/api/authApi.test.ts`
- `frontend/e2e/login.spec.ts`

---

## 承認

✅ **Story 004 は完了しました**

**承認者**: Claude (ASTA Orchestrator)
**承認日**: 2026-02-27

リリース準備完了。
```

---

### Step 11: 完了報告

```
✅ Story 004 のレビューが完了しました

📊 レビュー結果:
  - タスク完了: 7/7 ✅
  - テスト成功: 36 tests passed ✅
  - 受け入れ条件: 5/5 クリア ✅
  - コード品質: 合格 ✅
  - Codexレビュー: 承認 ✅

📄 レビューレポート:
  → .dgic/reviews/story-004-review.md

✅ リリース可能です

🎉 Story 004 は完了しました！

📊 全体進捗:
  - 完了: Story 004
  - 残り: 次のStoryへ

次のアクション:
  - 新しいStoryを作成: /asta:story
  - プロジェクト状況確認: /asta:status
```

---

### Step 12: プロジェクト構造の最終確認（該当時のみ）

**条件**: `.dgic/steering/structure.md` が存在する場合のみ実行  
**タイミング**: Story完了時に構造変更があった場合

```
📁 プロジェクト構造の最終確認

この Story で以下の構造変更がありました:
- backend/src/services/ （新規）
- backend/src/middleware/ （新規）
- frontend/src/features/auth/ （新規）

.dgic/steering/structure.md は最新ですか？

[1] はい（最新）
[2] いいえ（/asta:steering で更新します）
```

**注記:**
- `/asta:steering` でコードベース全体を分析し、構造を更新可能
- 実装中に `/asta:impl` で部分的に更新済みの場合も多い

---

## エラーハンドリング

### 未完了タスクがある
```
❌ 未完了タスクがあります

[ ] Task 6: API 通信ロジック実装
[ ] Task 7: E2E テスト実装

先に実装を完了してください：
  /asta:impl story-004
```

### テストが失敗
```
❌ テストに失敗があります

● E2E › Login with valid credentials
  Timeout: Element not found

テストを修正してください。
```

### 受け入れ条件未達
```
⚠️ 受け入れ条件が未達です

[ ] セッションが永続化される（リロードしても維持）

この条件を満たす実装を追加してください。
```

---

## 重要な原則

1. **厳格なチェック**: すべての条件をクリア
2. **Codexレビュー必須**: 第三者視点で品質保証
3. **ドキュメント重要**: 実装だけでなくドキュメントも
4. **学習の記録**: 次回への改善点を記録

---

## 次のコマンド

レビュー完了後：
```
/asta:story        # 新しいStoryを作成
/asta:status       # プロジェクト全体の状況確認
```

---

## レビューチェックリスト

最終確認：

- [ ] すべてのタスクが完了
- [ ] すべてのテストが成功
- [ ] 受け入れ条件をすべてクリア
- [ ] コード品質基準達成
- [ ] Codexレビュー完了
- [ ] ドキュメント更新完了
- [ ] レビューレポート作成完了

すべてチェックできたら、Storyを完了とマークします。
