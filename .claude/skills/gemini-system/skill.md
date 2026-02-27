---
name: gemini-system
description: ASTAワークフロー内で、Gemini CLIを使った調査・分析を行うためのシステムスキル。Story設計前の調査、ライブラリ選定、ベストプラクティス確認などで使用。サブエージェント経由での実行を推奨（メインコンテキスト保護）。
metadata:
  short-description: Gemini CLI 調査・分析システム（ASTA専用）
---

# Gemini System — 調査・分析スペシャリスト

**Gemini CLI (gemini-3-pro-preview) は大規模コンテキスト（1M tokens）を持つ調査専門家です。**

## コンテキスト管理（重要）

**必ずサブエージェント経由で実行してください。** Gemini出力は大きくなりがちで、メインコンテキストを消費します。

| 状況 | 方法 |
|------|------|
| ライブラリ調査 | サブエージェント経由（必須） |
| ベストプラクティス調査 | サブエージェント経由（必須） |
| コードベース分析 | サブエージェント経由（必須） |
| 技術スタック選定 | サブエージェント経由（必須） |

---

## Gemini vs Codex （使い分け）

| タスク | Gemini | Codex |
|--------|--------|-------|
| **ライブラリ調査・比較** | ✓ | |
| **ベストプラクティス** | ✓ | |
| **業界標準の確認** | ✓ | |
| **類似サービス調査** | ✓ | |
| **設計判断** | | ✓ |
| **デバッグ** | | ✓ |
| **コードレビュー** | | ✓ |
| **実装** | | ✓ |

---

## いつGeminiを使うか（MUST）

### `/asta:design` 内（Step 3）
- **Story設計前の調査**
  - ライブラリ比較（「React vs Vue」「Zustand vs Redux」）
  - ベストプラクティス（「認証のベストプラクティス」）
  - 業界標準（「2026年のJWT設定」）
  - 類似サービス事例（「GitHub/Stripe/Google はどう実装？」）

### `/asta:decision` 内
- **技術的決定の調査フェーズ**
  - 選択肢の業界標準確認
  - メリット・デメリット調査
  - 類似プロジェクトの事例

### アドホック調査
- プロジェクト進行中に新しい技術調査が必要な場合

---

## いつGeminiを使わないか

- **設計判断** → Codex を使う
- **デバッグ** → Codex を使う
- **コードレビュー** → Codex を使う
- **実装** → Codex を使う
- **ファイル操作** → 直接実行

---

## 呼び出し方法

### 推奨: サブエージェントパターン

**runSubagent経由でメインコンテキストを保護します。**

```typescript
runSubagent({
  type: 'general-purpose',
  prompt: `
タスク: Geminiで調査

調査内容: ${調査内容}

# プロジェクトコンテキスト読み込み
VISION=$(cat .dgic/vision.md 2>/dev/null || echo "未設定")
TECHSTACK=$(cat .dgic/tech-stack.md 2>/dev/null || echo "未設定")
CONSTRAINTS=$(cat .dgic/constraints.md 2>/dev/null || echo "未設定")

# Gemini CLI実行
gemini -p "
調査依頼: ${調査内容}

プロジェクトコンテキスト:
- Vision: $VISION
- TechStack: $TECHSTACK
- Constraints: $CONSTRAINTS

以下の観点で調査してください：
1. 業界標準・ベストプラクティス
2. 類似サービスの事例（GitHub, Stripe, Google等）
3. メリット・デメリット
4. 推奨事項（理由付き）
5. 参考URL

回答は日本語で、構造化して返してください。
" 2>/dev/null | tee .claude/docs/research/${トピック}.md

# サマリーを返す（5-7箇条書き）
重要なポイントだけをメインに返す。
`
})
```

### CLI オプション

```bash
# 基本調査
gemini -p "調査内容" 2>/dev/null

# コードベース分析
gemini -p "質問" --include-directories . 2>/dev/null

# JSON出力
gemini -p "質問" --output-format json 2>/dev/null
```

---

## 調査結果の保存先

```
.claude/docs/research/{トピック}.md
```

例:
- `.claude/docs/research/story-001-authentication-research.md`
- `.claude/docs/research/library-comparison-state-management.md`
- `.claude/docs/research/best-practices-jwt-2026.md`

---

## 言語プロトコル

ASTAでは日本語出力を推奨：

1. Geminiへの質問: **日本語** でOK（日本語の記事も検索可能）
2. Gemini応答: **日本語** で返すよう指示
3. ユーザーへの報告: **日本語**

---

## 調査テンプレート

### ライブラリ比較

```bash
gemini -p "
2026年における ${ライブラリA} と ${ライブラリB} を比較してください。

評価観点:
- 採用実績（主要企業・OSS）
- パフォーマンス
- 学習コスト
- コミュニティ活発度
- 将来性
- ${プロジェクト特有の制約}

どちらを選ぶべきか、理由付きで推奨してください。
" 2>/dev/null
```

### ベストプラクティス調査

```bash
gemini -p "
${機能} の実装におけるベストプラクティスを調査してください（2026年版）。

観点:
- OWASP等のセキュリティ基準
- 業界標準パターン
- 主要サービスの実装例（GitHub, Stripe, Google等）
- アンチパターン（避けるべき実装）
- コード例

日本語で構造化して返してください。
" 2>/dev/null
```

### 技術選定調査

```bash
gemini -p "
${技術領域} における選択肢を調査してください。

プロジェクト情報:
- Vision: ${vision}
- TechStack: ${techStack}
- Constraints: ${constraints}

期待する出力:
1. 主要な選択肢（3-5個）
2. 各選択肢の特徴
3. メリット・デメリット
4. 推奨（理由付き）
5. 参考URL
" 2>/dev/null
```

---

## Codexとの連携

ASTA の典型的なワークフロー:

| フェーズ | 使用AI | 目的 |
|---------|--------|------|
| **Step 1: 調査** | Gemini | 業界標準、ライブラリ比較 |
| **Step 2: 設計判断** | Codex | 技術的評価、トレードオフ分析 |
| **Step 3: 実装** | Codex | TDD実装、リファクタ |
| **Step 4: レビュー** | Codex | コードレビュー |

**Gemini → Codex の流れ**:
1. Gemini で業界標準を調査
2. 調査結果を `.claude/docs/research/` に保存
3. Codex がそれを読んで技術的に評価
4. 最終判断してStory設計に反映

---

## ASTAでの使用例

### `/asta:design story-001` での使用

```typescript
// Step 3: Geminiで調査
runSubagent({
  type: 'general-purpose',
  prompt: `
gemini -p "
認証機能の実装について調査（2026年版）：

1. JWT vs Session の比較
2. 主要サービス（GitHub, Stripe, Google）の実装
3. OWASP推奨事項
4. トークン有効期限の業界標準
5. リフレッシュトークンのベストプラクティス

日本語で詳しく説明してください。
" 2>/dev/null | tee .claude/docs/research/story-001-authentication-research.md

# サマリーを返す
```
})

// Step 5: Codexで評価（Gemini結果を参照）
runSubagent({
  type: 'general-purpose',
  prompt: `
RESEARCH=$(cat .claude/docs/research/story-001-authentication-research.md)

codex exec --model gpt-5.2-codex --sandbox read-only --full-auto "
Gemini調査結果:
$RESEARCH

このプロジェクトに最適な実装を技術的に評価してください：
- Vision: ${vision}
- TechStack: ${techStack}
- Constraints: ${constraints}

推奨実装と理由を返してください。
" 2>/dev/null
```
})
```

---

## なぜGeminiが必要か？

- **1M トークンコンテキスト**: 大規模ドキュメント・コードベースを一度に処理
- **Google Search連携**: 最新情報、ドキュメント、記事へのアクセス
- **高速調査**: 深い実装前に全体像を把握
- **知識の共有**: 調査結果を保存し、Codex/Claude が参照可能

---

**重要**: Geminiはあくまで調査専門。設計判断・実装・レビューはCodexに任せます。
