---
name: codex-system
description: ASTAワークフロー内で、Codex CLIを使った設計・実装・レビューを行うためのシステムスキル。設計判断、TDD実装支援、デバッグ、コードレビューなど、技術的推論が必要な場面で使用。サブエージェント経由での実行を推奨（メインコンテキスト保護）。
metadata:
  short-description: Codex CLI 設計・実装・レビューシステム（ASTA専用）
---

# Codex System — 設計・実装パートナー

**Codex CLI (gpt-5.2-codex) は高度な推論能力を持つ技術パートナーです。**

## コンテキスト管理（重要）

**必ずサブエージェント経由で実行してください。** メインオーケストレーターのコンテキストを節約します。

| 状況 | 方法 |
|------|------|
| 設計相談 | サブエージェント経由（必須） |
| TDD実装支援 | サブエージェント経由（必須） |
| デバッグ分析 | サブエージェント経由（必須） |
| コードレビュー | サブエージェント経由（必須） |

---

## いつCodexを使うか（MUST）

### `/asta:design` 内（Step 5）
- **Story設計のレビュー**
  - Gemini調査結果をもとに技術的評価
  - 設計の妥当性確認
  - トレードオフ分析
  - 実装上の考慮点の検討

### `/asta:impl` 内（全フェーズ）
- **Red（テスト生成）**: 適切なテストケース生成支援
- **Green（実装）**: 最小実装の相談
- **Refactor（リファクタ）**: コード改善提案
- **Step 6（レビュー）**: 実装の最終確認

### `/asta:review` 内（Step 6）
- **Story完了レビュー**
  - 実装が仕様を満たしているか
  - テストカバレッジは十分か
  - リファクタの余地はないか
  - セキュリティ・パフォーマンス観点

### `/asta:decision` 内（Step 3）
- **技術的決定の評価**
  - Gemini調査結果をもとに技術的評価
  - 実装難易度の見積もり
  - リスク・影響範囲の分析

---

## いつCodexを使わないか

- **調査・リサーチ** → Gemini を使う
- **単純なファイル編集** → 直接実行
- **明確な指示がある場合** → 相談不要
- **git commit, テスト実行, linting** → 直接実行

---

## 呼び出し方法

### 推奨: サブエージェントパターン

**runSubagent経由でメインコンテキストを保護します。**

```typescript
runSubagent({
  type: 'general-purpose',
  prompt: `
タスク: Codexに相談

相談内容: ${相談内容}

# プロジェクトコンテキスト読み込み
VISION=$(cat .dgic/vision.md 2>/dev/null || echo "未設定")
DESIGN=$(cat .dgic/designs/story-XXX-design.md 2>/dev/null || echo "未設定")

# Codex CLI実行
codex exec --model gpt-5.2-codex --sandbox read-only --full-auto "
相談内容: ${相談内容}

プロジェクトコンテキスト:
- Vision: $VISION
- Story Design: $DESIGN

評価観点:
1. 技術的妥当性
2. 実装難易度
3. パフォーマンス影響
4. セキュリティ考慮点
5. 保守性

推奨事項と理由を簡潔に返してください。
" 2>/dev/null

# サマリーを返す（推奨+理由のみ）
重要なポイントだけをメインに返す。
`
})
```

### Sandboxモード

| モード | 用途 |
|--------|------|
| `read-only` | 分析、レビュー、デバッグアドバイス |
| `workspace-write` | 実装、リファクタ、修正 |

```bash
# 分析・レビュー（読み取りのみ）
codex exec --model gpt-5.2-codex --sandbox read-only --full-auto "質問" 2>/dev/null

# 実装・修正（ファイル書き込み可）
codex exec --model gpt-5.2-codex --sandbox workspace-write --full-auto "タスク" 2>/dev/null
```

---

## レビュー結果の保存先

```
.dgic/reviews/{トピック}.md
```

例:
- `.dgic/reviews/story-001-design-review.md`
- `.dgic/reviews/story-001-implementation-review.md`
- `.dgic/reviews/story-001-final-review.md`

---

## 言語プロトコル

ASTAでは日本語出力を推奨：

1. Codexへの質問: **日本語** でOK（英語でも可）
2. Codex応答: **日本語** で返すよう指示
3. ユーザーへの報告: **日本語**

---

## タスクテンプレート

### 設計レビュー（`/asta:design` Step 5）

```bash
codex exec --model gpt-5.2-codex --sandbox read-only --full-auto "
以下の設計をレビューしてください：

Story: ${storyTitle}
Design:
${designContent}

Gemini調査結果:
${geminiResearch}

評価観点:
1. 設計の妥当性（業界標準に準拠しているか）
2. 実装上の考慮点（複雑な部分、注意すべき点）
3. パフォーマンス・セキュリティ観点
4. テスト戦略は適切か
5. 改善提案があれば

日本語で簡潔に返してください。
" 2>/dev/null
```

### TDD Red（テスト生成、`/asta:impl` Red phase）

```bash
codex exec --model gpt-5.2-codex --sandbox workspace-write --full-auto "
Story: ${storyTitle}
Design: ${designContent}

TDD Red Phase: 失敗するテストを生成してください。

要件:
1. Story要件を満たすテストケース
2. エッジケース・異常系のテスト
3. ${testFramework} を使用
4. ${testFilePath} に保存

テストを実装してください。
" 2>/dev/null
```

### TDD Green（実装、`/asta:impl` Green phase）

```bash
codex exec --model gpt-5.2-codex --sandbox workspace-write --full-auto "
既存のテスト:
${testCode}

TDD Green Phase: テストを通す最小実装を作成してください。

要件:
1. シンプルな実装（複雑にしない）
2. テスト仕様を満たす
3. ${implFilePath} に実装

実装してください。
" 2>/dev/null
```

### TDD Refactor（リファクタ、`/asta:impl` Refactor phase）

```bash
codex exec --model gpt-5.2-codex --sandbox workspace-write --full-auto "
現在の実装:
${currentCode}

TDD Refactor Phase: コードを改善してください。

観点:
1. 重複の削除
2. 命名の改善
3. 関数分割
4. パフォーマンス最適化
5. テストは全て通ること

リファクタしてください。
" 2>/dev/null
```

### 実装レビュー（`/asta:impl` Step 6）

```bash
codex exec --model gpt-5.2-codex --sandbox read-only --full-auto "
実装レビューをお願いします：

Story: ${storyTitle}
実装:
${implementationCode}

テスト:
${testCode}

確認観点:
1. Story要件を満たしているか
2. テストカバレッジは十分か
3. エッジケース・異常系の処理
4. セキュリティリスク
5. パフォーマンス問題
6. コード品質（命名、構造、保守性）

問題があれば指摘してください。日本語で。
" 2>/dev/null
```

### Story完了レビュー（`/asta:review` Step 6）

```bash
codex exec --model gpt-5.2-codex --sandbox read-only --full-auto "
Story完了レビュー：

Story: ${storyTitle}
- 設計: ${designPath}
- 実装: ${changedFiles}
- テスト: ${testFiles}

最終確認:
1. Storyの受け入れ基準をすべて満たしているか
2. テストは網羅的か（正常系・異常系・エッジケース）
3. セキュリティ・パフォーマンス観点で問題ないか
4. ドキュメントは更新されているか
5. 他のStoryへの影響はないか

合格/不合格を明確に。問題があれば具体的に指摘してください。
" 2>/dev/null | tee .dgic/reviews/story-${storyNumber}-final-review.md
```

### デバッグ支援

```bash
codex exec --model gpt-5.2-codex --sandbox read-only --full-auto "
デバッグをお願いします：

エラー:
${errorMessage}

関連コード:
${relevantCode}

状況:
${context}

根本原因と修正方法を教えてください。
" 2>/dev/null
```

---

## Geminiとの連携

ASTAの典型的なワークフロー:

```
┌─────────────────────────────────────────────┐
│  /asta:design (Story設計)                   │
├─────────────────────────────────────────────┤
│  Step 3: Gemini調査                         │
│  → ライブラリ比較、ベストプラクティス       │
│  → .claude/docs/research/ に保存            │
│                                             │
│  Step 5: Codex評価                          │
│  → Gemini結果を読んで技術的に評価            │
│  → 実装上の考慮点を検討                     │
│  → .dgic/designs/ に設計保存                │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│  /asta:impl (TDD実装)                       │
├─────────────────────────────────────────────┤
│  Red: Codex でテスト生成                    │
│  Green: Codex で最小実装                    │
│  Refactor: Codex でリファクタ               │
│  Step 6: Codex で実装レビュー               │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│  /asta:review (Story完了レビュー)           │
├─────────────────────────────────────────────┤
│  Step 6: Codex で最終レビュー               │
│  → .dgic/reviews/ にレビュー保存            │
└─────────────────────────────────────────────┘
```

---

## ASTAでの使用例

### `/asta:design` での設計レビュー

```typescript
// Step 5: Codexで設計評価
runSubagent({
  type: 'general-purpose',
  prompt: `
RESEARCH=$(cat .claude/docs/research/story-001-authentication-research.md)
DESIGN=$(cat .dgic/designs/story-001-design.md)

codex exec --model gpt-5.2-codex --sandbox read-only --full-auto "
Gemini調査結果:
$RESEARCH

Story設計:
$DESIGN

この設計を技術的に評価してください：
1. 業界標準に準拠しているか
2. 実装上の考慮点は何か
3. セキュリティ・パフォーマンス観点で問題ないか
4. テスト戦略は適切か
5. 改善提案

日本語で簡潔に返してください。
" 2>/dev/null | tee .dgic/reviews/story-001-design-review.md

# サマリー（推奨+理由のみ）を返す
```
})
```

### `/asta:impl` でのTDD支援

```typescript
// Red Phase
runSubagent({
  type: 'general-purpose',
  prompt: `
codex exec --model gpt-5.2-codex --sandbox workspace-write --full-auto "
Story: ユーザーログイン機能
Design: $(cat .dgic/designs/story-001-design.md)

TDD Red: 失敗するテストを生成してください。
- Framework: pytest
- File: tests/test_auth.py
- 正常系・異常系・エッジケース全て
" 2>/dev/null
```
})

// Green Phase
runSubagent({
  type: 'general-purpose',
  prompt: `
TEST=$(cat tests/test_auth.py)

codex exec --model gpt-5.2-codex --sandbox workspace-write --full-auto "
既存テスト:
$TEST

TDD Green: テストを通す最小実装を作成。
- File: src/auth.py
- シンプルに実装
" 2>/dev/null
```
})

// Refactor Phase
runSubagent({
  type: 'general-purpose',
  prompt: `
IMPL=$(cat src/auth.py)

codex exec --model gpt-5.2-codex --sandbox workspace-write --full-auto "
現在の実装:
$IMPL

TDD Refactor: コード改善してください。
- 重複削除
- 命名改善
- 関数分割
" 2>/dev/null
```
})
```

---

## なぜCodexが必要か？

- **深い推論**: 複雑な問題の分析と解決
- **コード専門性**: 実装戦略とパターンの理解
- **TDD支援**: テスト生成→実装→リファクタの全プロセス
- **一貫性**: プロジェクトコンテキストを保持した判断
- **並列作業**: バックグラウンド実行で効率化

---

**重要**: Codexは設計・実装・レビューの専門家。調査・リサーチはGeminiに任せます。
