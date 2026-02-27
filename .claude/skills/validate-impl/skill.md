# /asta:validate-impl - 実装検証

あなたはASTAフレームワークのオーケストレーターとして、実装の品質を検証します。

cc-sddの検証フェーズ（validate-impl）を実装し、実装後の品質保証を実現します。

---

## 目的

実装されたコードを以下の観点で検証します：
1. **機能的正確性** - Story要件を満たしているか
2. **テストカバレッジ** - テストが十分か
3. **コード品質** - 保守性・可読性が高いか
4. **設計整合性** - 設計通りに実装されているか
5. **セキュリティ** - セキュリティ問題がないか
6. **パフォーマンス** - パフォーマンス要件を満たすか

---

## 入力

```
/asta:validate-impl <story-id>
```

例:
```
/asta:validate-impl story-004
```

---

## 実行フロー

### Step 1: Story、設計、タスクの読み込み

以下を読み込み：
- `.dgic/stories/story-XXX/story.md` - Story（要件）
- `.dgic/designs/story-XXX-design.md` - 設計
- `.dgic/tasks/story-XXX-tasks.md` - タスクリスト

---

### Step 2: 実装ファイルの特定

タスクリストから実装されたファイルを特定：
```
backend/src/services/AuthService.ts
backend/src/services/AuthService.test.ts
backend/src/controllers/AuthController.ts
...
```

---

### Step 3: テストの実行

```
🧪 テストを実行中...
```

プロジェクトのテストを実行し、結果を収集：

```bash
# ユニットテスト
npm test

# カバレッジ計測
npm run test:coverage

# E2Eテスト
npm run test:e2e
```

**テスト結果の収集:**
```javascript
{
  "unit_tests": {
    "total": 25,
    "passed": 24,
    "failed": 1,
    "skipped": 0
  },
  "coverage": {
    "lines": 87.5,
    "branches": 82.3,
    "functions": 91.2,
    "statements": 87.5
  },
  "e2e_tests": {
    "total": 3,
    "passed": 3,
    "failed": 0
  }
}
```

---

### Step 4: Codex にコードレビューを依頼

**🔍 Codex Code Review Phase**

```
📊 コードをレビュー中...
  → Codex に依頼しています
```

**サブエージェント経由で呼び出し:**

```typescript
runSubagent({
  type: 'code-focused',
  prompt: `
タスク: Codexで${storyId}の実装をレビュー

# Story要件
${storyContent}

# 設計
${designContent}

# 実装ファイル
${implementedFiles}

# テスト結果
${testResults}

# レビュー観点
以下の観点でコードをレビューしてください：

## 1. 機能的正確性
- [ ] Story の受け入れ条件を全て満たしているか
- [ ] As-Given-When-Then のシナリオが実装されているか
- [ ] エッジケースが考慮されているか

## 2. テストカバレッジ
- [ ] ユニットテストが十分か（目標: 80%以上）
- [ ] 統合テストが主要フローをカバーしているか
- [ ] E2Eテストがクリティカルパスをカバーしているか
- [ ] テストケースが網羅的か

## 3. コード品質
- [ ] コードが読みやすく保守性が高いか
- [ ] DRY原則（重複排除）が守られているか
- [ ] SOLID原則が守られているか
- [ ] 命名規則が適切か
- [ ] コメントが適切か（過不足ないか）

## 4. 設計整合性
- [ ] 設計通りに実装されているか
- [ ] アーキテクチャパターンが守られているか
- [ ] データモデルが設計通りか
- [ ] API仕様が設計通りか

## 5. セキュリティ
- [ ] 入力バリデーションが適切か
- [ ] 認証・認可が適切に実装されているか
- [ ] SQLインジェクション対策がされているか
- [ ] XSS対策がされているか
- [ ] CSRF対策がされているか
- [ ] センシティブ情報のログ出力がないか

## 6. パフォーマンス
- [ ] N+1問題がないか
- [ ] 不要なクエリがないか
- [ ] キャッシュが適切に使用されているか
- [ ] パフォーマンス要件を満たしているか

## 7. エラーハンドリング
- [ ] 例外が適切にハンドリングされているか
- [ ] エラーメッセージが明確か
- [ ] ログが適切に出力されているか

# 出力形式
以下のJSON形式で結果を返してください：

\`\`\`json
{
  "overall": "pass" | "warning" | "fail",
  "score": 88,
  "functional_correctness": {
    "status": "pass",
    "issues": []
  },
  "test_coverage": {
    "status": "pass",
    "coverage_rate": 87.5,
    "issues": ["E2Eテストケースが不足"]
  },
  "code_quality": {
    "status": "warning",
    "issues": ["AuthService.tsの関数が長すぎる（100行）"]
  },
  "design_alignment": {
    "status": "pass",
    "issues": []
  },
  "security": {
    "status": "warning",
    "issues": ["パスワードがログに出力される可能性"]
  },
  "performance": {
    "status": "pass",
    "issues": []
  },
  "error_handling": {
    "status": "pass",
    "issues": []
  },
  "recommendations": [
    "AuthService.tsの authenticate() メソッドを分割",
    "パスワードログ出力の削除",
    "E2Eテストケースの追加（パスワード忘れフロー）"
  ],
  "summary": "実装は全体的に良好ですが、いくつか改善が必要です。"
}
\`\`\`
  `
});
```

---

### Step 5: 検証レポートの作成

`.dgic/reviews/story-XXX-validation.md` に検証レポートを保存：

```markdown
# Implementation Validation: Story 004 - ユーザーログイン

**検証日**: 2026-02-27  
**Story**: story-004-user-login  
**実装者**: [名前]

---

## 総合評価

**判定**: ⚠️ Warning（条件付き承認）  
**スコア**: 88/100

実装は全体的に良好ですが、いくつか改善が必要な点があります。

---

## テスト結果

### ユニットテスト
- **合計**: 25件
- **成功**: 24件
- **失敗**: 1件
- **スキップ**: 0件

### カバレッジ
- **Lines**: 87.5%
- **Branches**: 82.3%
- **Functions**: 91.2%
- **Statements**: 87.5%

### E2Eテスト
- **合計**: 3件
- **成功**: 3件
- **失敗**: 0件

---

## 検証結果詳細

### 1. 機能的正確性 ✅ Pass

**ステータス**: 合格

- [x] Storyの受け入れ条件を全て満たす
- [x] As-Given-When-Thenのシナリオが実装済み
- [x] エッジケースが考慮されている

**コメント**: Story要件を完全に満たしています。

---

### 2. テストカバレッジ ✅ Pass

**ステータス**: 合格

- [x] ユニットテスト十分（87.5% > 80%）
- [x] 統合テストが主要フローをカバー
- [ ] E2Eテストケースが一部不足

**問題点**:
- [ ] パスワード忘れフローのE2Eテストがない
  - 影響度: Low（Out of Scopeの機能）
  - 推奨: 将来追加

**コメント**: カバレッジは十分ですが、一部シナリオのテストが不足しています。

---

### 3. コード品質 ⚠️ Warning

**ステータス**: 警告（改善推奨）

**問題点**:
- [ ] `AuthService.ts` の `authenticate()` が長すぎる（100行）
  - 影響度: Medium
  - 推奨: メソッドを分割（`validatePassword()`, `generateToken()`等）

- [ ] `UserRepository.ts` にマジックナンバー（24）がある
  - 影響度: Low
  - 推奨: 定数化（`SESSION_EXPIRY_HOURS`）

**コメント**: 機能的には問題ないですが、保守性向上のためリファクタリング推奨。

---

### 4. 設計整合性 ✅ Pass

**ステータス**: 合格

- [x] 設計通りに実装されている
- [x] アーキテクチャパターンが守られている
- [x] データモデルが設計通り
- [x] API仕様が設計通り

**コメント**: 設計との整合性は完璧です。

---

### 5. セキュリティ ⚠️ Warning

**ステータス**: 警告（改善必須）

**問題点**:
- [ ] **パスワードがログに出力される可能性**
  - 影響度: **Critical**
  - 場所: `AuthService.ts:42` - `logger.debug('Input:', email, password)`
  - 推奨: **即座に削除**

- [ ] レート制限が未実装
  - 影響度: High
  - 推奨: Redisを使ったレート制限を実装

**コメント**: パスワードログ出力は即座に修正が必要です。

---

### 6. パフォーマンス ✅ Pass

**ステータス**: 合格

- [x] N+1問題なし
- [x] 不要なクエリなし
- [x] キャッシュを適切に使用
- [x] パフォーマンス要件を満たす（< 500ms）

**コメント**: パフォーマンスは良好です。

---

### 7. エラーハンドリング ✅ Pass

**ステータス**: 合格

- [x] 例外が適切にハンドリングされている
- [x] エラーメッセージが明確
- [x] ログが適切に出力されている

**コメント**: エラーハンドリングは適切です。

---

## 改善必須事項（Must Fix）

### 🔴 Critical

1. **パスワードログ出力の削除**
   - ファイル: `backend/src/services/AuthService.ts:42`
   - 現状: `logger.debug('Input:', email, password)`
   - 修正: `logger.debug('Login attempt:', email)`
   - 優先度: **Critical**

### 🟠 High

2. **レート制限の実装**
   - 現状: 未実装
   - 推奨: Redisを使ったレート制限（5回/分）
   - 優先度: High

## 改善推奨事項（Should Fix）

3. **AuthService.authenticate() の分割**
   - 現状: 100行の長いメソッド
   - 推奨: `validatePassword()`, `generateToken()`, `createSession()` に分割
   - 優先度: Medium

4. **マジックナンバーの定数化**
   - 現状: `24` がハードコード
   - 推奨: `SESSION_EXPIRY_HOURS = 24` を定数として定義
   - 優先度: Low

---

## まとめ

実装は全体的に良好で、Story要件を満たし、テストカバレッジも十分です。

ただし、**パスワードがログに出力される重大なセキュリティ問題**があります。これは即座に修正が必要です。

その他の改善推奨事項は、保守性向上のためのリファクタリングです。

**次のアクション**:
1. **必須**: パスワードログ出力を削除
2. **推奨**: レート制限を実装
3. **推奨**: コードリファクタリング
4. 修正後、再検証: /asta:validate-impl story-004
5. 承認: /asta:approve story-004

---

**検証完了**: 2026-02-27 15:00:00
```

---

### Step 6: 完了報告

```
✅ Story 004 の実装検証が完了しました

📄 ファイル:
  → .dgic/reviews/story-004-validation.md

📊 検証結果:
  - 総合評価: ⚠️ Warning（条件付き承認）
  - スコア: 88/100

🧪 テスト結果:
  - ユニットテスト: 24/25 成功
  - カバレッジ: 87.5%
  - E2Eテスト: 3/3 成功

🔍 検証項目:
  ✅ 機能的正確性: Pass
  ✅ テストカバレッジ: Pass
  ⚠️ コード品質: Warning
  ✅ 設計整合性: Pass
  ⚠️ セキュリティ: Warning (Critical issue)
  ✅ パフォーマンス: Pass
  ✅ エラーハンドリング: Pass

🔴 必須修正（1件）:
  1. [Critical] パスワードログ出力の削除

🟠 推奨改善（3件）:
  2. [High] レート制限の実装
  3. [Medium] AuthService.authenticate() の分割
  4. [Low] マジックナンバーの定数化

💡 推奨アクション:
  1. 必須修正を実施
  2. 再検証: /asta:validate-impl story-004
  3. 承認: /asta:approve story-004

検証が完了しました！必須修正を実施後、再検証してください。
```

---

## エラーハンドリング

### テスト実行失敗

```
❌ エラー: テストの実行に失敗しました

コマンド: npm test
エラー: [エラーメッセージ]

テストを修正してから、再度検証してください:
  /asta:validate-impl story-004
```

### 実装が存在しない

```
❌ エラー: 実装が見つかりません

タスクリストに記載されたファイルが存在しません:
  - backend/src/services/AuthService.ts

まず実装を完了してください:
  /asta:impl story-004
```

---

## 重要な原則

### 1. 品質保証
- 実装後の必須検証
- 問題の早期発見

### 2. 客観的評価
- Codexによる自動レビュー
- テスト結果による定量評価

### 3. セキュリティ優先
- セキュリティ問題は最優先で修正
- Critical問題は承認をブロック

### 4. 継続的改善
- 検証結果をコードにフィードバック
- リファクタリングによる品質向上

---

## 関連ドキュメント

- [design-principles.md](../../rules/design-principles.md) - 設計原則
- [approval-workflow.md](../../rules/approval-workflow.md) - 承認ワークフロー

---

**Version:** 1.0.0  
**Last Updated:** 2026-02-27  
**Related:** cc-sdd validate-impl, /asta:review
