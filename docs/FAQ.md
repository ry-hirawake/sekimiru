# ASTA FAQ（よくある質問）

---

## 目次

1. [基本](#基本)
2. [セットアップ](#セットアップ)
3. [Workflow](#workflow)
4. [Multi-AI](#multi-ai)
5. [TDD](#tdd)
6. [トラブルシューティング](#トラブルシューティング)

---

## 基本

### Q: ASTAとは？

**A:** AIDD × SDD × TDD × Agileを統合した、AI活用型の開発フレームワークです。

**特徴:**
- 3つのAI（Claude, Codex, Gemini）の自動連携
- Spec → Test → Code の順で開発
- すべてを `.dgic/` で追跡可能

---

### Q: 既存プロジェクトに導入できる？

**A:** はい、可能です。

**導入手順:**
1. `.claude/`, `.codex/`, `.gemini/` をコピー
2. `templates/` をコピー
3. `.dgic/` ディレクトリ作成
4. `/asta:init` で初期化

既存コードはそのまま。徐々にASTAワークフローに移行できます。

---

### Q: 1人でも使える？

**A:** はい、1人でも使えます。

むしろ1人開発で威力を発揮：
- AIが調査・レビューを担当
- Decision Logで意思決定を記録
- `.dgic/` で全履歴を追跡

---

### Q: チーム開発にも使える？

**A:** はい、チーム開発にも最適です。

**メリット:**
- `.dgic/` で全員が同じコンテキストを共有
- Decision Logで合意形成
- Story、Taskで並行作業可能

---

### Q: 学習コストは？

**A:** 低いです。

**理由:**
- コマンドは9つだけ
- 対話的にガイド
- テンプレートで迷わない

**学習時間:**
- QUICK_START: 15分
- 最初のStory完成: 1時間
- 習熟: 3-5 Stories

---

## セットアップ

### Q: 必要な環境は？

**A:** 以下が必要です：

**必須:**
- Claude Code（orchestrator）
- Codex CLI（reasoning）
- Gemini CLI（research）

**推奨:**
- Git
- Node.js/Python等（プロジェクトによる）
- Figma（UI機能がある場合）

---

### Q: Codex/Geminiは必須？

**A:** 推奨ですが、なくても動作します。

**Codex/Geminiなしの場合:**
- Claude単独で動作
- 調査・レビュー機能は制限
- 品質は若干低下

**推奨理由:**
- 各AIの専門性を活用
- レビューで品質向上
- 効率化（並列調査）

---

### Q: 初期設定は複雑？

**A:** いいえ、シンプルです。

**手順:**
```bash
# 1. ファイルをコピー（1分）
cp -r asta/.claude .
cp -r asta/.codex .
cp -r asta/.gemini .
cp -r asta/templates .

# 2. 初期化（5分）
/asta:init
```

これだけで開始できます。

---

## Workflow

### Q: Storyは必ず必要？

**A:** はい、必要です。

**理由:**
- 何を作るかが明確になる
- 受け入れ条件でゴールを定義
- テストレベルが決まる

**例外:**
- スパイク（調査のみ）
- リファクタリングのみ

この場合も軽量な記録推奨。

---

### Q: Storyが大きすぎる場合は？

**A:** 複数のStoryに分割してください。

**目安:**
- 1 Story = 1-3日
- タスク = 0.5-2時間

**分割例:**
```
大: ユーザー管理機能（5日）
  ↓
小: Story 1: ユーザー登録（1日）
    Story 2: ユーザーログイン（1日）
    Story 3: ユーザープロフィール（1日）
    Story 4: パスワードリセット（2日）
```

---

### Q: UI機能の場合、Figmaは必須？

**A:** 推奨ですが、必須ではありません。

**Figma使用の場合:**
```bash
/asta:story
/asta:figma story-X    # Figmaプロンプト生成
# → Figmaでデザイン
/asta:design story-X
```

**Figma不要の場合:**
```bash
/asta:story
/asta:design story-X   # 設計にUI仕様を含める
```

いずれも `design.md` にUI仕様を記載。

---

### Q: `/asta:impl` でどこまで自動化される？

**A:** 以下が自動化されます：

**自動化される:**
- Red-Green-Refactorガイド
- Codex実装支援（複雑な場合）
- テスト実行
- Codexレビュー
- タスク進捗管理

**手動必要:**
- 最終判断（改善提案の採用等）
- ファイル保存の確認
- git commit/push

---

### Q: テストは自動生成される？

**A:** Redフェーズで生成されます。

**フロー:**
```
1. Red: テストを書く
   → Claudeが作成（複雑な場合はCodex）
   
2. テスト実行（失敗確認）

3. Green: 実装
   → テストが通るように実装
```

手動でテストを書くことも可能。

---

## Multi-AI

### Q: なぜ3つのAI？

**A:** 各AIの得意分野が異なるからです。

**役割分担:**
- **Claude**: 統合判断、ワークフロー制御
- **Codex**: 深い推論、レビュー
- **Gemini**: 調査、比較分析

**単一AIの問題:**
- 調査が苦手
- 推論が浅い
- レビュー精度低い

**Multi-AIの利点:**
- 専門性活用
- 品質向上
- 効率化

---

### Q: AIへの委譲は自動？

**A:** はい、自動です。

**例: `/asta:design`**
```
1. Claude: 設計開始
   ↓
2. Gemini: 自動的に調査開始
   ↓
3. Claude: 設計作成
   ↓
4. Codex: 自動的にレビュー
   ↓
5. Claude: 統合・報告
```

ユーザーは何もしなくてOK。

---

### Q: Codex/Geminiを使いたくない場合は？

**A:** `.codex/`, `.gemini/` を削除すればClaude単独で動作します。

**制約:**
- 調査機能なし → 自分で調査
- レビュー機能なし → 自分でレビュー
- 実装支援なし → 自分で実装

基本的なワークフローは動作します。

---

## TDD

### Q: TDDは必須？

**A:** はい、ASTAの核心です。

**理由:**
- 仕様の明確化
- 品質の確保
- リファクタリング容易
- ドキュメント代わり

**TDDなしの場合:**
ASTAの利点が半減します。

---

### Q: テストを書く時間がない場合は？

**A:** TDDは実は時間を節約します。

**一般的な誤解:**
```
実装 → デバッグ → 修正 → テスト
（トータル: 10時間）
```

**TDDの場合:**
```
テスト → 実装 → リファクタ
（トータル: 8時間）
```

デバッグ時間が激減。

---

### Q: E2Eテストはどこで書く？

**A:** タスクの最後に書きます。

**タスク構成例:**
```
Task 1-6: Unit/Integration Tests
Task 7: E2E Tests ← ここ
```

E2Eテストで全体を確認。

---

## トラブルシューティング

### Q: コマンドが動かない

**A:** 以下を確認：

1. `.claude/settings.json` が存在するか
2. `.claude/skills/` にskill.mdがあるか
3. Claude Codeが最新版か

**確認コマンド:**
```bash
find .claude -name "*.md" | wc -l
# → 12以上ならOK
```

---

### Q: Storyが見つからない

**A:** ファイル名を確認：

**正しい形式:**
```
.dgic/stories/story-001-project-setup.md
.dgic/stories/story-004-user-login.md
```

**間違い:**
```
.dgic/stories/story-1.md      # 0埋めなし
.dgic/stories/story001.md     # ハイフンなし
.dgic/story/story-001.md      # ディレクトリミス
```

---

### Q: テストが失敗し続ける

**A:** Codexに調査依頼：

```bash
# Red フェーズ中の場合
"テストが正しく書けていない可能性"

# Green フェーズ中の場合
"実装に問題がある可能性"
```

Codexがデバッグを支援。

---

### Q: Gemini調査が遅い

**A:** 並列調査を使用してください。

**遅い例（逐次）:**
```
調査1 → 待つ → 調査2 → 待つ → 調査3
（約8分）
```

**速い例（並列）:**
```
調査1 ┐
調査2 ┼ 同時実行
調査3 ┘
（約2分）
```

ASTAは自動的に並列化します。

---

### Q: Decision Logが増えすぎる

**A:** 重要な決定のみ記録してください。

**記録すべき:**
- 技術スタック選定
- アーキテクチャ判断
- セキュリティ対策

**記録不要:**
- 変数名の選択
- スタイルの微調整
- 一時的な判断

---

### Q: `.dgic/` が肥大化する

**A:** 問題ありません。それが「真実の記録」です。

**理由:**
- すべてMarkdown（軽量）
- Gitで管理（差分のみ）
- 検索可能（grep, ripgrep）

**目安:**
- 100 Stories: 約50MB
- 検索は瞬時

---

### Q: チームメンバーがASTAを理解しない

**A:** QUICK_STARTから始めてください。

**段階的導入:**
1. **Week 1**: QUICK_START（15分）
2. **Week 2**: 最初のStory完成（1時間）
3. **Week 3**: 5 Stories完成
4. **Week 4**: 習熟

**サポート:**
- ペアプログラミング
- レビュー会
- 疑問点をFAQに追加

---

### Q: 既存コードとの統合は？

**A:** 段階的に移行してください。

**移行戦略:**
```
Phase 1: 新機能のみASTAで開発
  → ASTA習熟

Phase 2: 修正時にASTAに移行
  → 既存コードを徐々に移行

Phase 3: 全体をASTAで管理
  → 完全移行
```

無理に一度に移行する必要なし。

---

## その他

### Q: ASTAのライセンスは？

**A:** MIT Licenseです。自由に使用・改変できます。

---

### Q: 商用プロジェクトに使える？

**A:** はい、自由に使えます。

---

### Q: サポートは？

**A:** 以下を参照：
1. [QUICK_START.md](../QUICK_START.md)
2. [WORKFLOW.md](../WORKFLOW.md)
3. [TEMPLATES.md](TEMPLATES.md)
4. [ORCHESTRATION.md](ORCHESTRATION.md)
5. [TROUBLESHOOTING.md](TROUBLESHOOTING.md)

Issue作成も歓迎。

---

### Q: コントリビュートしたい

**A:** 大歓迎です！

**方法:**
1. フォーク
2. ブランチ作成
3. 変更
4. プルリクエスト

**コントリビュートエリア:**
- ドキュメント改善
- テンプレート追加
- Skills改善
- バグ修正

---

### Q: カスタマイズしたい

**A:** 自由にカスタマイズできます。

**カスタマイズポイント:**
- テンプレート（`templates/`）
- ルール（`.claude/rules/`）
- Skills（`.claude/skills/`）
- AIプロンプト

すべてMarkdown/JSONで読みやすい。

---

### Q: 他の言語でも使える？

**A:** はい、言語非依存です。

**対応言語:**
- JavaScript/TypeScript
- Python
- Go
- Ruby
- Java
- その他すべて

ASTAはワークフローフレームワーク。言語は自由。

---

### Q: インフラ（AWS, GCP等）にも使える？

**A:** はい、使えます。

**例:**
```
Story: S3バケット作成
Design: Terraform設計
Tasks: リソース定義、変数設定、state管理
Impl: TDDでTerraformコード作成
```

IaCにも最適。

---

## まだ質問がある場合

1. [TROUBLESHOOTING.md](TROUBLESHOOTING.md) を確認
2. GitHub Issueを作成
3. ドキュメントを検索

**フィードバック歓迎:**
このFAQを改善するため、質問・提案をお寄せください。

---

**🎉 Happy Coding with ASTA!**
