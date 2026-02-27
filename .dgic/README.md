# .dgic - 成果物管理ディレクトリ

**DGIC = Documented, Guided, Integrated, Context**

このディレクトリは、プロジェクトの**全ての成果物**を管理します。

---

## Purpose（目的）

1. **ドキュメント化（Documented）**: 全ての判断と仕様を記録
2. **ガイド（Guided）**: AI がこれを読んでコンテキストを理解
3. **統合（Integrated）**: Story/Design/Tasks を一貫管理
4. **コンテキスト（Context）**: AI のブレを防ぐ唯一の真実

---

## Directory Structure

```
.dgic/
├── vision.md                   # プロジェクトのビジョン・最終形態
├── scope.md                    # スコープ（やること・やらないこと）
├── tech-stack.md               # 技術スタック選定と理由
├── constraints.md              # 制約（納期・予算・規制・既存資産）
├── ui-guidelines.md            # UIガイドライン（デザインシステム、カラー、タイポグラフィ）
│
├── steering/                   # プロジェクトパターン・原則（/asta:steering管理）
│   ├── product.md              # プロダクトのビジョン・目的
│   ├── tech.md                 # 技術スタック・設計パターン
│   └── structure.md            # プロジェクト構造・命名規則
│                               # (/asta:init Step 6 または /asta:steering で生成)
│
├── stories/                    # Story一覧（As-Given-When-Then形式）
│   ├── story-001-user-login.md
│   ├── story-002-todo-create.md
│   └── ...
│
├── designs/                    # 設計ドキュメント
│   ├── story-001-design.md
│   ├── story-001-figma-prompt.md
│   ├── story-001-figma-code/   # Figma生成コード（叩き台）
│   │   ├── Component.tsx
│   │   ├── styles.css
│   │   └── README.md
│   ├── story-002-design.md
│   └── ...
│
├── tasks/                      # タスクリスト（実装単位）
│   ├── story-001-tasks.md
│   ├── story-002-tasks.md
│   └── ...
│
├── reviews/                    # レビュー結果
│   ├── story-001-review.md
│   ├── story-002-review.md
│   └── ...
│
└── decisions/                  # 判断ログ（Decision Log）
    ├── 2026-02-27-auth-library-selection.md
    ├── 2026-02-28-database-choice.md
    └── ...
```

---

## File Naming Conventions（命名規則）

### Stories
```
story-XXX-brief-title.md

例:
- story-001-user-login.md
- story-002-todo-create.md
- story-003-todo-edit.md
```

### Designs
```
story-XXX-design.md
story-XXX-figma-prompt.md  (UIがある場合)
story-XXX-figma-code/      (Figma生成コードがある場合)

例:
- story-001-design.md
- story-001-figma-prompt.md
- story-001-figma-code/
  ├── LoginForm.tsx
  ├── LoginForm.module.css
  └── README.md
```

**Figma生成コードについて**:
- Figma Make等のツールで生成されたコードを配置
- 実装時の**叩き台**として使用（そのままコピーしない）
- `/asta:impl` でTDDに基づき改善・実装
- `README.md` に生成ツール情報・日時を記録

### Tasks
```
story-XXX-tasks.md

例:
- story-001-tasks.md
```

### Reviews
```
story-XXX-review.md

例:
- story-001-review.md
```

### Decisions
```
YYYY-MM-DD-decision-topic.md

例:
- 2026-02-27-auth-library-selection.md
- 2026-02-28-state-management-approach.md
```

---

## Content Guidelines（記述ガイドライン）

### 1. 明確さ（Clarity）
- 専門用語は最小限に
- AI が理解できる言葉で
- 箇条書きを活用

### 2. 完全性（Completeness）
- 判断の理由を必ず記載
- トレードオフを明示
- 代替案も記録

### 3. 一貫性（Consistency）
- テンプレートに従う
- 同じ用語を使う
- 日付フォーマットを統一

### 4. 追跡可能性（Traceability）
- Story → Design → Tasks → Review の関連を明示
- 判断ログに参照を記載

---

## Usage（使い方）

### プロジェクト開始時

```bash
# /asta:init で自動生成される
.dgic/
├── vision.md
├── tech-stack.md
├── constraints.md
├── ui-guidelines.md（UIプロジェクトの場合）
└── steering/
    └── structure.md（プロジェクト構造設計時）
```

**プロジェクト構造の生成**:
- **Pattern A**: AIがコマンドで作成（npm create, flutter create等）
  - `/asta:init` Step 6で自動作成 → 構造分析 → `structure.md` 生成
- **Pattern B**: ユーザーがIDEで作成（Android Studio, Xcode等）
  - `/asta:init` Step 6でスキップ → IDE作成後 → `/asta:steering` 実行

### Story 作成時

```bash
# /asta:story "機能説明" で生成
.dgic/stories/story-XXX.md
```

### 設計時

```bash
# /asta:design story-XXX で生成
.dgic/designs/story-XXX-design.md
```

### 実装時

```bash
# /asta:tasks story-XXX で生成
.dgic/tasks/story-XXX-tasks.md
```

### レビュー時

```bash
# /asta:review story-XXX で生成
.dgic/reviews/story-XXX-review.md
```

### 重要な判断時

```bash
# 手動または /asta:decision で生成
.dgic/decisions/YYYY-MM-DD-topic.md
```

---

## Why This Matters（なぜ重要か）

### 問題: AI のコンテキストブレ
- セッションが変わると前の会話を忘れる
- 判断の背景が分からず一貫性が失われる
- 同じ質問を何度も繰り返す

### 解決: .dgic による成果物管理
- ✅ 全ての判断を文書化
- ✅ AI が `.dgic/` を読んで現状を理解
- ✅ 再現性の高い開発が可能
- ✅ チームメンバー全員が同じコンテキストを共有

---

## Best Practices

1. **早めに書く**: 判断したらすぐ記録
2. **詳しく書く**: 未来の自分が読んで分かるレベル
3. **更新する**: 状況が変わったら更新
4. **Git で管理**: バージョン管理でhistory を保持
5. **レビューする**: 定期的に見直して整合性を確認

---

## Templates

テンプレートは `../templates/` にあります：
- `story.md` - Story テンプレート
- `design.md` - 設計テンプレート
- `tasks.md` - タスクリストテンプレート
- `decision.md` - 判断ログテンプレート
- `figma-spec.md` - Figma プロンプトテンプレート

---

## Integration with AI

### Claude Code（オーケストレーター）
- プロジェクト開始時に `.dgic/vision.md` を読む
- Story 作成前に既存の Story を確認
- 設計時に過去の Decision Log を参照

### Codex CLI（深い推論）
- 設計レビュー時に `.dgic/designs/` を読む
- 技術的判断の妥当性を評価

### Gemini CLI（広範囲調査）
- リポジトリ全体と `.dgic/` を読んで整合性チェック
- ベストプラクティス調査時に過去の判断を考慮

---

**Remember: .dgic is your project's single source of truth.** 📚
