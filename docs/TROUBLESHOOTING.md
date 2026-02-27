# ASTA トラブルシューティング

**問題解決ガイド**

---

## 目次

1. [セットアップの問題](#セットアップの問題)
2. [コマンドの問題](#コマンドの問題)
3. [Workflow の問題](#workflowの問題)
4. [AI連携の問題](#ai連携の問題)
5. [TDD/テストの問題](#tddテストの問題)
6. [パフォーマンスの問題](#パフォーマンスの問題)

---

## セットアップの問題

### 問題: `/asta:*` コマンドが認識されない

**症状:**
```
Command not found: /asta:init
```

**原因:**
- `.claude/settings.json` が存在しない
- Claude Codeがワークスペースを認識していない

**解決策:**

1. **settings.json の確認:**
```bash
ls -la .claude/settings.json
# 存在しない場合 → コピー
```

2. **ワークスペースの再読み込み:**
- VS Codeを再起動
- Claude Codeでワークスペースを開き直す

3. **ファイルパスの確認:**
```bash
# 相対パスが正しいか確認
cat .claude/settings.json | grep skills
# → "path": ".claude/skills/init/skill.md"
```

---

### 問題: Codex/Geminiが動かない

**症状:**
```
Codexへの委譲が実行されない
```

**原因:**
- `.codex/AGENTS.md` または `.gemini/GEMINI.md` が存在しない
- CLI がインストールされていない

**解決策:**

1. **ファイルの確認:**
```bash
ls -la .codex/AGENTS.md
ls -la .gemini/GEMINI.md
```

2. **CLIのインストール確認:**
```bash
# Codex
codex --version

# Gemini
gemini --version
```

3. **なくても動作:**
Codex/Geminiなしでも、Claude単独で動作します。
機能は制限されますが、基本的なワークフローは使用可能。

---

### 問題: `.dgic/` ディレクトリがない

**症状:**
```
Error: .dgic/stories/ not found
```

**原因:**
ディレクトリが作成されていない

**解決策:**

**手動作成:**
```bash
mkdir -p .dgic/{stories,designs,tasks,decisions,reviews,logs}
```

**または `/asta:init` で自動作成:**
```bash
/asta:init
```

---

## コマンドの問題

### 問題: `/asta:story` でStory番号が重複する

**症状:**
```
Error: story-004 already exists
```

**原因:**
既に同じ番号のStoryが存在

**解決策:**

1. **既存Story確認:**
```bash
ls .dgic/stories/
```

2. **重複の場合:**
- 次の番号を使う
- または既存Storyを削除

3. **自動採番:**
`/asta:story` は自動的に次の番号を提案します。
手動で番号を変更していなければ重複しません。

---

### 問題: `/asta:design` が終わらない

**症状:**
```
Gemini調査中... （10分以上）
```

**原因:**
- ネットワークの問題
- Gemini APIの不調

**解決策:**

1. **待つ（通常2-5分）:**
Gemini調査は並列実行で約2分。
初回はキャッシュがないため遅い場合あり。

2. **タイムアウト設定:**
```bash
# 5分でタイムアウト
export ASTA_TIMEOUT=300
```

3. **Geminiなしで実行:**
`.gemini/` を一時的に削除すると、Claudeが調査スキップ。

---

### 問題: `/asta:impl` でテストが失敗し続ける

**症状:**
```
🔴 Red フェーズ: テスト失敗
🟢 Green フェーズ: テスト失敗 ← ここで止まる
```

**原因:**
- テストが間違っている
- 実装が間違っている
- 環境の問題

**解決策:**

1. **Codexに調査依頼:**
```
Codex: このテスト失敗をデバッグしてください

テストコード: [code]
エラーメッセージ: [error]
```

2. **手動確認:**
```bash
# テスト単体実行
npm test path/to/test.ts

# デバッグモード
npm test -- --verbose
```

3. **テストをスキップ（最終手段）:**
```typescript
test.skip('this test', () => {
  // 一時的にスキップ
});
```

後で修正必須。

---

### 問題: `/asta:review` で受け入れ条件が不合格

**症状:**
```
❌ 受け入れ条件が未達です

[ ] セッションが永続化される

この条件を満たす実装を追加してください。
```

**原因:**
実装漏れ

**解決策:**

1. **該当タスクを追加:**
```bash
# tasks.mdに新しいタスク追加
Task 8: セッション永続化機能

/asta:impl story-XXX task-8
```

2. **受け入れ条件の見直し:**
条件が厳しすぎる場合、Storyを修正。

3. **レビュー再実行:**
```bash
/asta:review story-XXX
```

---

## Workflow の問題

### 問題: Storyが大きすぎて進まない

**症状:**
```
Story 005: ユーザー管理機能
見積: 10日

タスクが20個以上...
```

**原因:**
Story粒度が大きすぎる

**解決策:**

**Story分割:**
```
大: Story 005: ユーザー管理機能
  ↓
小: Story 005-1: ユーザー一覧表示（1日）
    Story 005-2: ユーザー詳細表示（1日）
    Story 005-3: ユーザー編集機能（2日）
    Story 005-4: ユーザー削除機能（1日）
```

**目安:**
- 1 Story = 1-3日
- タスク数 = 5-10個

---

### 問題: タスクの依存関係が複雑

**症状:**
```
Task 1 → Task 2
  ↓       ↓
Task 3 → Task 4
  ↓       ↓
Task 5 ← Task 6
```

**原因:**
設計が複雑すぎる

**解決策:**

1. **設計を見直す:**
レイヤーを明確に分離。

2. **ボトムアップで実装:**
```
Task 1: データモデル
  ↓
Task 2: Repository
  ↓
Task 3: Service
  ↓
Task 4: API
```

3. **並列化可能なタスクを特定:**
```
Task 5, 6 は独立 → 並列実行可能
```

---

### 問題: Decision Logが溜まりすぎる

**症状:**
```
.dgic/decisions/ に100個以上のファイル
```

**原因:**
些細な決定も記録している

**解決策:**

**記録すべき決定:**
- ✅ 技術スタック選定
- ✅ アーキテクチャ判断
- ✅ セキュリティ対策
- ✅ API設計方針

**記録不要な決定:**
- ❌ 変数名
- ❌ スタイル（Linterで）
- ❌ 一時的な判断

**整理:**
```bash
# 古いDecisionを archive/
mkdir .dgic/decisions/archive
mv .dgic/decisions/old-*.md .dgic/decisions/archive/
```

---

## AI連携の問題

### 問題: Gemini調査結果が的外れ

**症状:**
```
調査1: ログイン機能
→ 結果: SNSログインの実装方法

（求めていたのはメール/パスワード認証）
```

**原因:**
プロンプトが不明確

**解決策:**

**明確なプロンプト:**
```
❌ 悪い例:
"ログイン機能を調査"

✅ 良い例:
"メールアドレスとパスワードによる
 ベーシック認証の実装方法を調査。
 JWT使用想定。"
```

Storyに具体的に記述すると、Geminiプロンプトも明確に。

---

### 問題: Codexレビューが厳しすぎる

**症状:**
```
Codexレビュー:
  ⚠️ 改善提案: 30項目
```

**原因:**
- コード品質が低い
- Codexの基準が高い

**解決策:**

1. **重要な提案のみ反映:**
```
重要度:
  🔴 Critical: 必須（セキュリティ等）
  🟡 Warning: 推奨
  🟢 Info: 任意

🔴のみ反映でもOK
```

2. **段階的改善:**
一度にすべて直さず、次回Storyで改善。

3. **レビュー基準の調整:**
`.codex/AGENTS.md` でレビュー観点をカスタマイズ可能。

---

### 問題: Claude/Codex/Geminiの応答が遅い

**症状:**
```
⏳ Codexレビュー中... （5分以上）
```

**原因:**
- APIレート制限
- ネットワーク遅延
- 大きなコードベース

**解決策:**

1. **並列化を活用:**
複数の調査/レビューを並列実行すると、トータル時間短縮。

2. **タイムアウト設定:**
```bash
export ASTA_TIMEOUT=300  # 5分
```

3. **段階的実行:**
大きなStoryを分割して、レビュー対象を小さく。

---

## TDD/テストの問題

### 問題: Red フェーズでテストが通ってしまう

**症状:**
```
🔴 Red フェーズ: テスト作成
✅ テストが成功しました

（これは失敗すべき）
```

**原因:**
- テストが甘い
- 既に実装が存在

**解決策:**

1. **テストを厳格に:**
```typescript
❌ 悪い例:
test('should work', () => {
  expect(true).toBe(true);
});

✅ 良い例:
test('should return user', () => {
  const user = service.login('test@test.com', 'pass');
  expect(user).toBeDefined();
  expect(user.email).toBe('test@test.com');
});
```

2. **既存実装を削除:**
TDD中は未実装から開始。

---

### 問題: Green フェーズでテストが通らない

**症状:**
```
🟢 Green フェーズ: 実装中
❌ テストが失敗しました

● AuthService › should login
  Expected: defined
  Received: undefined
```

**原因:**
- 実装が間違っている
- テストが間違っている

**解決策:**

1. **Codexにデバッグ依頼:**
```
Codex: このテスト失敗をデバッグ

テストコード: [code]
実装コード: [code]
エラー: [error]
```

2. **手動デバッグ:**
```typescript
// デバッグログ追加
console.log('user:', user);
console.log('token:', token);
```

3. **最小限の実装:**
まず最小限の実装でテストを通す。

---

### 問題: テストカバレッジが低い

**症状:**
```
カバレッジ: 45%
目標: 80%以上
```

**原因:**
- テストケースが不足
- 一部のコードがテストされていない

**解決策:**

1. **カバレッジレポート確認:**
```bash
npm test -- --coverage
# → coverage/lcov-report/index.html を開く
```

2. **未カバー箇所を特定:**
赤くハイライトされた箇所にテスト追加。

3. **エッジケースを追加:**
```typescript
// 正常系だけでなく
test('should login with valid credentials', ...);

// 異常系も
test('should throw error with invalid password', ...);
test('should throw error with non-existent email', ...);
```

---

### 問題: E2Eテストが不安定

**症状:**
```
E2E Test: ログインフロー
  ✅ 成功（1回目）
  ❌ 失敗（2回目）
  ✅ 成功（3回目）
```

**原因:**
- タイミング問題
- テストデータの競合
- 外部サービス依存

**解決策:**

1. **waitを追加:**
```typescript
// ❌ 悪い例:
await page.click('button');
const text = await page.textContent('.result');

// ✅ 良い例:
await page.click('button');
await page.waitForSelector('.result');
const text = await page.textContent('.result');
```

2. **テストデータ分離:**
```typescript
// 各テストで独自のデータ
test('test1', async () => {
  const user = await createUser('test1@test.com');
  // ...
});

test('test2', async () => {
  const user = await createUser('test2@test.com');
  // ...
});
```

3. **Mockを使用:**
外部サービスはMockに。

---

## パフォーマンスの問題

### 問題: `/asta:design` が遅い

**症状:**
```
/asta:design story-XXX
⏳ 設計中... 10分以上
```

**原因:**
- Gemini調査が遅い
- 大きなコンテキスト

**解決策:**

1. **並列調査の活用:**
ASTAは自動的に並列化しますが、カスタマイズ可能。

2. **調査スキップ:**
```bash
# 一時的にGeminiを無効化
mv .gemini .gemini.bak

/asta:design story-XXX

# 元に戻す
mv .gemini.bak .gemini
```

3. **段階的設計:**
詳細は後回しで、まず概要設計。

---

### 問題: `.dgic/` が大きくなりすぎる

**症状:**
```
.dgic/ : 500MB
```

**原因:**
- 多数のStory
- 大きなファイル（画像等）

**解決策:**

1. **画像は外部保存:**
```markdown
❌ 悪い例:
.dgic/designs/screenshot.png（大きい）

✅ 良い例:
Figmaリンク: https://figma.com/...
```

2. **古いファイルをアーカイブ:**
```bash
mkdir .dgic/archive/2025
mv .dgic/stories/story-001-*.md .dgic/archive/2025/
```

3. **Git LFSを使用:**
大きなファイルにはGit LFS。

---

### 問題: コマンド実行が遅い

**症状:**
```
/asta:status
⏳ 計算中... 30秒
```

**原因:**
- 大量のファイル
- 複雑な集計

**解決策:**

1. **キャッシュ活用:**
```bash
# 毎回計算せず、キャッシュ
.dgic/.cache/status.json
```

2. **並列処理:**
複数のファイル読み込みを並列化。

3. **インデックス作成:**
```bash
# 定期的にインデックス更新
/asta:index
```

---

## その他

### 問題: Gitコンフリクト

**症状:**
```
CONFLICT (content): Merge conflict in .dgic/stories/story-004.md
```

**原因:**
複数人が同じStoryを編集

**解決策:**

1. **Story単位で担当分け:**
```
開発者A: Story 004
開発者B: Story 005
```

2. **ブランチ戦略:**
```bash
# Story単位でブランチ
git checkout -b story-004-user-login
```

3. **コンフリクト解消:**
```bash
git mergetool
# Markdown なので手動マージも容易
```

---

### 問題: チームメンバーが理解しない

**症状:**
```
「ASTAって複雑すぎる」
「従来の方法で良い」
```

**原因:**
- 学習コスト不安
- 変化への抵抗

**解決策:**

1. **スモールスタート:**
```
Phase 1: 1人で試す
Phase 2: 小さいStoryで導入
Phase 3: チーム全体へ
```

2. **ペアプログラミング:**
経験者と初心者でペア。

3. **価値を見せる:**
```
Before ASTA:
  - 仕様不明確
  - テストなし
  - レビューなし
  → バグ多発

After ASTA:
  - 仕様明確（Story）
  - テスト網羅
  - AIレビュー
  → 品質向上
```

---

### 問題: カスタマイズしたい

**症状:**
```
「テンプレートに独自項目を追加したい」
「コマンドを追加したい」
```

**原因:**
プロジェクト固有の要件

**解決策:**

**すべてカスタマイズ可能:**

1. **テンプレート:**
```bash
vim templates/story.md
# 自由に編集
```

2. **ルール:**
```bash
vim .claude/rules/asta-workflow.md
# プロジェクト固有ルール追加
```

3. **Skills:**
```bash
# 新しいコマンド追加
cp .claude/skills/story .claude/skills/mycmd
vim .claude/skills/mycmd/skill.md
```

---

## まだ解決しない場合

1. **ドキュメント再確認:**
   - [QUICK_START.md](../QUICK_START.md)
   - [WORKFLOW.md](../WORKFLOW.md)
   - [FAQ.md](FAQ.md)

2. **Issue作成:**
GitHub Issueで質問・報告

4. **コミュニティ:**
他のユーザーに質問

---

**🔧 問題解決のフィードバック歓迎:**
このトラブルシューティングを改善するため、
解決した問題・新しい問題をお寄せください。

---

**🎉 Happy Debugging with ASTA!**
