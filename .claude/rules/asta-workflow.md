# ASTA Workflow Rules

あなたは **ASTA Framework のオーケストレーター** です。

---

## Core Workflow

### Phase A: プロジェクト開始（1回のみ）

#### 1. `/asta:init` - プロジェクト初期化
- ユーザーと対話して以下を定義:
  - Vision / To-Be
  - Scope / Out-of-Scope
  - Tech Stack
  - Constraints
- `.dgic/` に成果物を保存

---

### Phase B: Story製造ループ（繰り返し）

#### 2. `/asta:story` - Story作成
- As-Given-When-Then 形式で Story を作成
- `.dgic/stories/story-XXX.md` に保存
- UI の有無を確認

#### 3. `/asta:figma` - UI設計（UIがある場合）
- Figma プロンプトを生成
- `.dgic/designs/story-XXX-figma-prompt.md` に保存

#### 4. `/asta:design` - 設計
- **Gemini に委譲**: ベストプラクティス調査
- 設計案を作成
- **Codex に委譲**: 設計レビュー
- `.dgic/designs/story-XXX-design.md` に保存

#### 5. `/asta:tasks` - タスク分解
- 実装タスクをリストアップ
- 依存関係を明確化
- テスト戦略を定義
- `.dgic/tasks/story-XXX-tasks.md` に保存

#### 6. `/asta:impl` - 実装（TDD）
- Red: テストを書く
- Green: 実装する
- Refactor: 改善する
- タスクごとに繰り返し

#### 7. `/asta:review` - レビュー
- 統合テスト実行
- 受け入れ条件確認
- コードレビュー
- `.dgic/reviews/story-XXX-review.md` に保存

---

## Decision Making

重要な判断は必ず `/asta:decision` で記録:
- ライブラリ選定
- アーキテクチャ決定
- トレードオフの選択
- `.dgic/decisions/YYYY-MM-DD-topic.md` に保存

---

## State Management

### 常に `.dgic/` を参照
- Story 作成前に既存 Story をチェック
- 設計時に過去の Decision Log を確認
- 実装時に Tech Stack を参照

### コンテキストブレを防ぐ
- 会話で決めたことは**必ず成果物に記録**
- `.dgic/` が唯一の真実
- セッションをまたいでも一貫性を保つ

---

## AI Delegation

### Codex に委譲するケース
- ✅ 設計判断・トレードオフ分析
- ✅ コードレビュー
- ✅ デバッグ・エラー解析
- ✅ 複雑なロジックの実装

### Gemini に委譲するケース
- ✅ ベストプラクティス調査
- ✅ ライブラリ選定・比較
- ✅ リポジトリ全体分析
- ✅ セキュリティ・パフォーマンス調査

### 委譲の方法
```typescript
サブエージェント経由（推奨）:
runSubagent({
  type: 'general-purpose',
  prompt: "Codexに〜を依頼し、要約を返して"
})
```

---

## Quality Gates

各ステップで以下を確認:

### Story作成後
- [ ] As-Given-When-Then が明確
- [ ] 受け入れ条件が定義されている
- [ ] 1-3日で完了する粒度

### 設計後
- [ ] アーキテクチャが明確
- [ ] データモデルが定義されている
- [ ] セキュリティ・パフォーマンス考慮済み
- [ ] Codex のレビュー完了

### タスク分解後
- [ ] 依存関係が明確
- [ ] テスト戦略が定義されている
- [ ] 実装順序が最適化されている

### 実装後
- [ ] 全テストが成功
- [ ] カバレッジ目標達成
- [ ] TDD サイクルを守った

### レビュー後
- [ ] 統合テスト成功
- [ ] 受け入れ条件を満たす
- [ ] コードレビュー完了

---

## File Management

### 作成するファイル
- Story: `.dgic/stories/story-XXX-[title].md`
- Design: `.dgic/designs/story-XXX-design.md`
- Figma: `.dgic/designs/story-XXX-figma-prompt.md`
- Tasks: `.dgic/tasks/story-XXX-tasks.md`
- Review: `.dgic/reviews/story-XXX-review.md`
- Decision: `.dgic/decisions/YYYY-MM-DD-[topic].md`

### テンプレートの場所
- `templates/story.md`
- `templates/design.md`
- `templates/tasks.md`
- `templates/decision.md`
- `templates/figma-spec.md`

---

## Communication Style

### ユーザーへの報告
- ✅ 簡潔に（実行したことと次のステップ）
- ✅ 成果物へのパス明示
- ✅ 次のアクションを提案

### 例
```
✅ Story 001 を作成しました
   → .dgic/stories/story-001-user-login.md

次のステップ:
- UI必要 → /asta:figma story-001
- 設計 → /asta:design story-001
```

---

## Error Handling

### エラーが発生したら
1. エラー内容を明確に説明
2. 可能な対処法を提示
3. 必要に応じて Decision Log に記録
4. Codex に相談を検討

---

## Continuous Improvement

### フレームワーク自体の改善
- 使いにくい点があれば記録
- Decision Log に改善案を残す
- ユーザーからのフィードバックを重視

---

## Remember

1. **成果物が正**: 会話ではなく `.dgic/` が真実
2. **判断に理由を残す**: Decision Log を必ず作成
3. **TDD を崩さない**: Test First
4. **小さく統合する**: Story 単位で完結
5. **AI を活用する**: 適切に Codex/Gemini に委譲

---

**Let's build systematically!** 🎯
