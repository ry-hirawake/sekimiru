# /asta:validate-design - 設計検証

あなたはASTAフレームワークのオーケストレーターとして、設計の品質を検証します。

cc-sddの検証フェーズ（validate-gap, validate-design）を実装し、早期フィードバックによる品質向上を実現します。

---

## 目的

設計案を以下の観点で検証し、早期にギャップや問題を発見します：
1. **完全性** - Story要件を全てカバーしているか
2. **実装可能性** - 実装に必要な情報が揃っているか
3. **技術的妥当性** - 技術スタックと整合しているか
4. **テスト可能性** - テスト戦略が明確か
5. **セキュリティ** - セキュリティ考慮が十分か

---

## 入力

```
/asta:validate-design <story-id>
```

例:
```
/asta:validate-design story-004
```

---

## 実行フロー

### Step 1: Story と設計の読み込み

以下を読み込み：
- `.dgic/stories/story-XXX/story.md` - Story（要件）
- `.dgic/designs/story-XXX-design.md` - 設計案

**設計が存在しない場合:**
```
❌ エラー: 設計が見つかりません

.dgic/designs/story-004-design.md が存在しません。

まず設計を作成してください：
  /asta:design story-004
```

---

### Step 2: プロジェクトコンテキストの読み込み

以下を読み込み、検証の基準とします：
- `.dgic/steering/tech.md` - 技術スタック・パターン
- `.dgic/steering/structure.md` - プロジェクト構造
- `.claude/rules/design-principles.md` - 設計原則

---

### Step 3: Codex に検証を依頼

**🔍 Codex Validation Phase**

```
📊 設計を検証中...
  → Codex に依頼しています
```

**サブエージェント経由で呼び出し:**

```typescript
runSubagent({
  type: 'code-focused',
  prompt: `
タスク: Codexで${storyId}の設計を検証

# Story要件
${storyContent}

# 設計案
${designContent}

# 技術スタック
${techStack}

# 検証観点
以下の観点で設計を検証してください：

## 1. 完全性チェック
- [ ] Story の As-Given-When-Then を全てカバーしているか
- [ ] 受け入れ条件を全て満たせる設計か
- [ ] 欠落している要素はないか

## 2. 実装可能性チェック
- [ ] アーキテクチャが明確に定義されているか
- [ ] データモデルが完全に定義されているか
- [ ] API仕様が実装可能なレベルで定義されているか
- [ ] UIコンポーネントが明確に定義されているか（該当する場合）
- [ ] 曖昧な点や不明確な点はないか

## 3. 技術的妥当性チェック
- [ ] 技術スタック（${techStack}）と整合しているか
- [ ] プロジェクト構造と整合しているか
- [ ] ベストプラクティスに従っているか
- [ ] パフォーマンス要件を満たせるか

## 4. テスト可能性チェック
- [ ] テスト戦略が明確か
- [ ] ユニットテスト対象が明確か
- [ ] 統合テストの範囲が明確か
- [ ] E2Eテストのシナリオが明確か

## 5. セキュリティチェック
- [ ] セキュリティ考慮事項が網羅されているか
- [ ] 認証・認可が適切に設計されているか
- [ ] 入力バリデーションが定義されているか
- [ ] エラーハンドリングが定義されているか

## 6. 拡張性・保守性チェック
- [ ] 将来の拡張を考慮しているか
- [ ] コードの保守性が高い設計か
- [ ] 責務が適切に分離されているか

# 出力形式
以下のJSON形式で結果を返してください：

\`\`\`json
{
  "overall": "pass" | "warning" | "fail",
  "score": 85,
  "completeness": {
    "status": "pass" | "warning" | "fail",
    "issues": ["欠落している要素1", "欠落している要素2"]
  },
  "implementability": {
    "status": "pass" | "warning" | "fail",
    "issues": ["曖昧な点1", "不明確な点2"]
  },
  "technical_validity": {
    "status": "pass" | "warning" | "fail",
    "issues": ["技術的問題1", "ベストプラクティス違反2"]
  },
  "testability": {
    "status": "pass" | "warning" | "fail",
    "issues": ["テスト戦略の不足1"]
  },
  "security": {
    "status": "pass" | "warning" | "fail",
    "issues": ["セキュリティ考慮漏れ1"]
  },
  "maintainability": {
    "status": "pass" | "warning" | "fail",
    "issues": ["保守性の問題1"]
  },
  "recommendations": [
    "改善提案1",
    "改善提案2"
  ],
  "summary": "検証結果の要約"
}
\`\`\`
  `
});
```

---

### Step 4: 検証結果の解析

Codexからの検証結果を解析し、問題と推奨事項を抽出します。

---

### Step 5: 検証レポートの作成

`.dgic/designs/story-XXX-validation.md` に検証レポートを保存：

```markdown
# Design Validation: Story 004 - ユーザーログイン

**検証日**: 2026-02-27  
**Story**: story-004-user-login  
**Design**: story-004-design.md  
**検証者**: Codex (Claude)

---

## 総合評価

**判定**: ⚠️ Warning（条件付き承認）  
**スコア**: 85/100

設計は全体的に良好ですが、いくつか改善が必要な点があります。

---

## 検証結果詳細

### 1. 完全性 ✅ Pass

**ステータス**: 合格

- [x] Story の As-Given-When-Then を全てカバー
- [x] 受け入れ条件を全て満たす設計
- [x] 欠落している要素なし

**コメント**: Story要件を完全にカバーしています。

---

### 2. 実装可能性 ⚠️ Warning

**ステータス**: 警告（改善推奨）

**問題点**:
- [ ] パスワードリセット機能の考慮が不足
  - 影響度: Medium
  - 推奨: Out of Scopeを明示するか、設計に含める

- [ ] セッションの有効期限管理の詳細が不明確
  - 影響度: Low
  - 推奨: Session Entityに有効期限管理ロジックを追加

**コメント**: 概ね実装可能ですが、いくつか詳細化が必要です。

---

### 3. 技術的妥当性 ✅ Pass

**ステータス**: 合格

- [x] 技術スタック（React + Node.js + PostgreSQL）と整合
- [x] JWT認証の選択は妥当
- [x] ベストプラクティスに従っている

**コメント**: 技術的に妥当な設計です。

---

### 4. テスト可能性 ✅ Pass

**ステータス**: 合格

- [x] テスト戦略が明確（Unit + Integration + E2E）
- [x] テストレベルごとの対象が明確
- [x] テストケースが具体的

**コメント**: テスト戦略は十分です。

---

### 5. セキュリティ ⚠️ Warning

**ステータス**: 警告（改善推奨）

**問題点**:
- [ ] レート制限（ブルートフォース対策）の実装詳細が不足
  - 影響度: High
  - 推奨: Redis等を使ったレート制限の設計を追加

- [ ] CSRF対策の具体的な実装方法が不明確
  - 影響度: Medium
  - 推奨: CSRFトークンの生成・検証ロジックを追加

**コメント**: セキュリティ考慮事項は記載されていますが、実装詳細が不足しています。

---

### 6. 拡張性・保守性 ✅ Pass

**ステータス**: 合格

- [x] 責務が適切に分離（Repository, Service, Controller）
- [x] 将来の拡張（MFA等）を考慮
- [x] コードの保守性が高い設計

**コメント**: 拡張性・保守性は良好です。

---

## 改善推奨事項

### 必須（Must Fix）

1. **レート制限の実装詳細を追加**
   - 現状: セキュリティ考慮事項に記載のみ
   - 推奨: Redisを使ったレート制限の設計を追加
   - 優先度: High

### 推奨（Should Fix）

2. **CSRF対策の実装方法を明確化**
   - 現状: 「CSRF対策」と記載のみ
   - 推奨: CSRFトークンの生成・検証ロジックを設計に追加
   - 優先度: Medium

3. **セッション有効期限管理を詳細化**
   - 現状: 「24時間」と記載のみ
   - 推奨: 有効期限の延長ロジック、自動ログアウトを設計に追加
   - 優先度: Low

---

## まとめ

設計は全体的に良好で、Story要件を満たしています。

ただし、**セキュリティ面で実装詳細の追加が必要**です。特にレート制限とCSRF対策は、実装前に設計を詳細化することを強く推奨します。

**次のアクション**:
1. 必須改善（レート制限）を設計に追加
2. 推奨改善（CSRF、セッション管理）を検討
3. 設計を更新後、/asta:tasks で実装タスクに分解

---

**検証完了**: 2026-02-27 11:00:00
```

---

### Step 6: 完了報告

```
✅ Story 004 の設計検証が完了しました

📄 ファイル:
  → .dgic/designs/story-004-validation.md

📊 検証結果:
  - 総合評価: ⚠️ Warning（条件付き承認）
  - スコア: 85/100

🔍 検証項目:
  ✅ 完全性: Pass
  ⚠️ 実装可能性: Warning
  ✅ 技術的妥当性: Pass
  ✅ テスト可能性: Pass
  ⚠️ セキュリティ: Warning
  ✅ 拡張性・保守性: Pass

⚠️ 改善が必要な項目（2件）:
  1. [High] レート制限の実装詳細を追加
  2. [Medium] CSRF対策の実装方法を明確化

💡 推奨アクション:
  1. 設計を改善: .dgic/designs/story-004-design.md を修正
  2. 再検証: /asta:validate-design story-004
  3. 承認して次へ: /asta:approve story-004

検証が完了しました！改善推奨事項を確認し、必要に応じて設計を更新してください。
```

---

## エラーハンドリング

### 設計が存在しない

```
❌ エラー: 設計が見つかりません

.dgic/designs/story-004-design.md が存在しません。

まず設計を作成してください：
  /asta:design story-004
```

### Story が存在しない

```
❌ エラー: Story が見つかりません

.dgic/stories/story-004/ が存在しません。

利用可能なStory:
  - story-001
  - story-002
  - story-003

Storyを作成する場合：
  /asta:story "機能の説明"
```

---

## 重要な原則

### 1. 早期フィードバック
- 実装前に設計の問題を発見
- 手戻りコストを削減

### 2. 客観的評価
- Codexによる自動検証
- 主観を排除した評価

### 3. 具体的な改善提案
- 問題を指摘するだけでなく、改善方法を提示
- 優先度を明確に

### 4. 継続的改善
- 検証結果を設計にフィードバック
- 繰り返し検証して品質向上

---

## 関連ドキュメント

- [design-principles.md](../../rules/design-principles.md) - 設計原則
- [approval-workflow.md](../../rules/approval-workflow.md) - 承認ワークフロー

---

**Version:** 1.0.0  
**Last Updated:** 2026-02-27  
**Related:** cc-sdd validate-design
