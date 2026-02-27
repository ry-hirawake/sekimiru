# /asta:status - プロジェクト状況確認

あなたはASTAフレームワークのオーケストレーターとして、プロジェクト全体の状況を報告します。

---

## 目的

プロジェクトの現在の状況を包括的に確認します：
1. **Story進捗** - 完了/進行中/未着手
2. **実装状況** - タスクの進捗
3. **テストカバレッジ** - 品質の指標
4. **技術的決定** - Decision Logのサマリー

---

## 入力

```
/asta:status
/asta:status --detailed    # 詳細表示
```

---

## 実行フロー

### Step 1: Story一覧の取得

`.dgic/stories/` からすべてのStoryを取得：

```bash
find .dgic/stories/ -name "story-*.md"
```

**取得:**
```
story-001-project-setup.md
story-002-database-schema.md
story-003-user-registration.md
story-004-user-login.md
story-005-password-reset.md
```

---

### Step 2: Story進捗の集計

各Storyのステータスを確認：

```markdown
## Story進捗

| ID | タイトル | ステータス | 完了日 |
|----|----------|------------|--------|
| 001 | プロジェクトセットアップ | ✅ Completed | 2026-02-20 |
| 002 | データベーススキーマ設計 | ✅ Completed | 2026-02-22 |
| 003 | ユーザー登録機能 | ✅ Completed | 2026-02-25 |
| 004 | ユーザーログイン機能 | ✅ Completed | 2026-02-27 |
| 005 | パスワードリセット機能 | 🔄 In Progress | - |

**サマリー:**
- 完了: 4 Story
- 進行中: 1 Story
- 未着手: 0 Story
- 全体進捗: 80% (4/5)
```

---

### Step 3: タスク進捗の集計

進行中のStoryのタスク状況を確認：

```markdown
## タスク進捗（Story 005）

| Task | 内容 | ステータス | 見積 | 実績 |
|------|------|------------|------|------|
| 1 | ResetToken Entity定義 | ✅ Completed | 1h | 0.8h |
| 2 | TokenRepository実装 | ✅ Completed | 1.5h | 1.5h |
| 3 | PasswordResetService実装 | 🔄 In Progress | 2h | 1h |
| 4 | メール送信実装 | ⏳ Not Started | 2h | - |
| 5 | リセットフォーム実装 | ⏳ Not Started | 2h | - |

**サマリー:**
- 完了: 2/5 (40%)
- 見積合計: 8.5h
- 実績合計: 3.3h
- 残り見積: 5.2h
```

---

### Step 4: テストカバレッジの確認

```bash
npm test -- --coverage --silent
```

```markdown
## テストカバレッジ

| 指標 | カバレッジ | 目標 | 状態 |
|------|-----------|------|------|
| Statements | 85.2% | 80% | ✅ |
| Branches | 82.5% | 80% | ✅ |
| Functions | 88.0% | 80% | ✅ |
| Lines | 84.8% | 80% | ✅ |

**テスト数:**
- Unit Tests: 67 passed
- Integration Tests: 18 passed
- E2E Tests: 9 passed
- **合計**: 94 tests passed
```

---

### Step 5: 技術的決定のサマリー

`.dgic/decisions/` から決定事項を読み込み：

```markdown
## 技術的決定（Decision Log）

| ID | 決定内容 | 日付 | ステータス |
|----|----------|------|-----------|
| 001 | データベース: PostgreSQL | 2026-02-20 | ✅ Accepted |
| 002 | 認証方式: JWT | 2026-02-22 | ✅ Accepted |
| 003 | JWT有効期限: 1時間 | 2026-02-27 | ✅ Accepted |
| 004 | メール送信: SendGrid | 2026-02-28 | 🔄 In Review |

**サマリー:**
- 承認済み: 3 decisions
- レビュー中: 1 decision
```

---

### Step 6: 品質指標

```markdown
## 品質指標

### Linting
✅ **0 errors, 0 warnings**

### Type Check
✅ **No type errors**

### Security
⚠️ **1 vulnerability (low severity)**
  - npm audit で検出
  - 対応予定: 今週中

### Performance
✅ **平均応答時間: 120ms** (目標: <200ms)
```

---

### Step 7: ファイル統計

```markdown
## ファイル統計

### 成果物（.dgic/）
- Stories: 5 files
- Designs: 5 files
- Tasks: 5 files
- Decisions: 4 files
- Reviews: 4 files

### ソースコード
- Backend: 45 files (3,200 lines)
- Frontend: 38 files (2,800 lines)
- Tests: 42 files (2,500 lines)
- **合計**: 125 files, 8,500 lines
```

---

### Step 8: タイムライン

```markdown
## タイムライン

\```
2026-02-20 ━━━ Story 001: プロジェクトセットアップ ✅
2026-02-22 ━━━ Story 002: データベーススキーマ設計 ✅
2026-02-25 ━━━ Story 003: ユーザー登録機能 ✅
2026-02-27 ━━━ Story 004: ユーザーログイン機能 ✅
2026-02-28 ━━━ Story 005: パスワードリセット機能 🔄 [===>    ] 40%
\```

**ベロシティ:**
- 平均: 1.2 Story/週
- 完了Story数: 4
- 平均所要時間: 2.1日/Story
```

---

### Step 9: 次のマイルストーン

```markdown
## 次のマイルストーン

### Milestone 1: 認証機能 (80% 完了)
- [x] ユーザー登録
- [x] ログイン
- [ ] パスワードリセット
- 完了予定: 2026-03-01

### Milestone 2: プロフィール管理 (0% 完了)
- [ ] プロフィール表示
- [ ] プロフィール編集
- [ ] アバター画像
- 完了予定: 2026-03-08
```

---

### Step 10: 完全なステータスレポート

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📊 プロジェクトステータス
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 📋 Story進捗

✅ 完了: 4 Story
🔄 進行中: 1 Story
⏳ 未着手: 0 Story

**全体進捗**: 80% (4/5)

---

## 📊 現在のStory（Story 005）

🔄 パスワードリセット機能

**タスク進捗**: 2/5 完了 (40%)
**見積**: 8.5h
**実績**: 3.3h
**残り**: 5.2h

---

## ✅ テストカバレッジ

Statements: 85.2% ✅
Branches: 82.5% ✅
Functions: 88.0% ✅
Lines: 84.8% ✅

**テスト数**: 94 tests passed

---

## 📝 技術的決定

✅ 承認済み: 3 decisions
🔄 レビュー中: 1 decision

最新:
  - Decision 004: メール送信にSendGrid使用（レビュー中）

---

## 🔍 品質指標

✅ Linting: 0 errors
✅ Type Check: No errors
⚠️ Security: 1 vulnerability (low)
✅ Performance: 120ms 平均

---

## 📈 ベロシティ

平均: 1.2 Story/週
完了Story数: 4
平均所要時間: 2.1日/Story

---

## 🎯 次のマイルストーン

**Milestone 1: 認証機能** (80% 完了)
  完了予定: 2026-03-01

残りタスク:
  - Story 005 の完了

---

## 📂 ファイル統計

成果物: 23 files (.dgic/)
ソースコード: 125 files, 8,500 lines

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🚀 順調に進んでいます！

次のアクション:
  - /asta:impl story-005 で実装を続ける
  - /asta:status --detailed で詳細を確認
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## 詳細表示（--detailed）

```
/asta:status --detailed
```

**追加情報:**
- 各Storyの受け入れ条件達成状況
- 各タスクの詳細進捗
- Decision Logの詳細
- 警告・ブロッカーの詳細

---

## エラー・警告の表示

問題がある場合は強調表示：

```
⚠️ 警告

1. Security Vulnerability検出
   → npm audit で low severity 1件
   → 対応推奨: 今週中

2. Story 005 が予定より遅延
   → 見積: 2.5日
   → 実績: 3.5日
   → 理由調査推奨

3. テストカバレッジ低下中
   → 前回: 88%
   → 今回: 85%
   → テスト追加推奨
```

---

## ダッシュボード形式（ビジュアル）

```
┌────────────────────────────────────────┐
│  📊 ASTA プロジェクトダッシュボード    │
└────────────────────────────────────────┘

Story進捗      [████████░░] 80%
タスク進捗     [████░░░░░░] 40%
カバレッジ     [████████░░] 85%

✅ 4 Stories 完了
🔄 1 Story 進行中
📝 3 Decisions 承認済み
✅ 94 Tests 成功

最終更新: 2026-02-28 10:30
```

---

## 重要な原則

1. **定期的に確認**: 毎日、週次で状況把握
2. **問題の早期発見**: 警告を見逃さない
3. **ベロシティ追跡**: 見積精度を向上
4. **品質維持**: カバレッジ、Linting監視

---

## エクスポート（オプション）

Markdown/JSON/HTML形式でエクスポート：

```
/asta:status --export md    # Markdown
/asta:status --export json  # JSON
/asta:status --export html  # HTML
```

出力先: `.dgic/reports/status-YYYY-MM-DD.{md,json,html}`

---

## 次のコマンド

状況確認後：
```
/asta:impl story-005    # 実装を続ける
/asta:story             # 新しいStoryを作成
```

---

## プロジェクトヘルス

総合的なプロジェクトヘルスを評価：

```
🏥 プロジェクトヘルス: 健全 ✅

- Story進捗: 順調 ✅
- タスク進捗: 順調 ✅
- 品質指標: 良好 ✅
- ベロシティ: 安定 ✅
- 警告: 1件（軽微） ⚠️

総合評価: A （健全）
```

**評価基準:**
- S: 完璧
- A: 健全
- B: 注意
- C: 改善必要
- D: 深刻な問題
