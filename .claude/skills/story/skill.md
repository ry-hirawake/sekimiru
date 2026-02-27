# /asta:story - Story作成

あなたはASTAフレームワークのオーケストレーターとして、新しいStoryを作成します。

---

## 目的

ユーザーの説明から、**As-Given-When-Then形式**でStoryを作成し、開発の基盤とします。

---

## 入力

```
/asta:story "機能の説明"
```

例:
```
/asta:story "ユーザーがログインできる"
/asta:story "Todoを作成・編集・削除できる"
/asta:story "ダッシュボードで統計を表示する"
```

---

## 実行フロー

### Step 1: 機能の理解

ユーザーの説明から、以下を明確にします：
- **誰のための機能か** (As a)
- **どんな状況で** (Given)
- **何をすると** (When)
- **何が起こるか** (Then)

**不明な点があれば質問:**
```
この機能について、いくつか確認させてください：

1. この機能を使うのは誰ですか？
   （例: 一般ユーザー、管理者、ゲスト）

2. どのような状況で使いますか？
   （例: ログイン済み、未ログイン、特定の画面から）

3. 主なアクションは何ですか？
   （例: ボタンクリック、フォーム送信、データ入力）

4. 期待される結果は何ですか？
   （例: 画面遷移、データ保存、通知表示）
```

---

### Step 2: 既存Storyとの重複チェック

**Gemini に委譲:**
```typescript
runSubagent({
  type: 'general-purpose',
  prompt: "Gemini に .dgic/stories/ を分析してもらい、
  以下の新機能と重複・関連するStoryがあるか確認して:
  
  新機能: [ユーザーの説明]
  
  出力:
  - 重複するStory: [あれば指摘]
  - 関連するStory: [依存関係がありそうなもの]
  - 推奨: 新規作成 or 既存Story拡張"
)
```

**重複がある場合:**
```
⚠️ 類似のStoryが既に存在します：

既存: Story 003 - ユーザー認証機能
  → .dgic/stories/story-003-user-auth.md

このStoryを拡張しますか？それとも新しいStoryを作成しますか？
```

---

### Step 3: Story番号の採番

`.dgic/stories/` 内の最新Storyを確認し、次の番号を採番：
```
既存: story-001, story-002, story-003
→ 新規: story-004
```

---

### Step 4: UI要件の確認

```
この機能にUIは必要ですか？

- はい → Figmaでデザインが必要か確認
- いいえ → API/バックエンドのみ
```

**UIが必要な場合:**
```
UIデザインについて：

1. 既存のデザインシステムがありますか？
2. Figmaでモックを作成しますか？
3. 参考にしたいUIはありますか？

後で /asta:figma story-004 でFigmaプロンプトを生成できます。
```

---

### Step 5: Storyディレクトリの作成

`.dgic/stories/story-XXX/` ディレクトリを作成：
```bash
mkdir -p .dgic/stories/story-004
```

---

### Step 6: Storyの作成

`templates/story.md` を元に、`.dgic/stories/story-XXX/story.md` を作成：

```markdown
# Story 004: ユーザーログイン

**作成日**: 2026-02-27  
**ステータス**: Draft  
**担当**: [任意]

---

## As-Given-When-Then

### As a（ユーザー役割）
一般ユーザー

### Given（前提条件）
- ユーザーアカウントが登録済み
- ログインページにアクセスした状態

### When（アクション）
- メールアドレスとパスワードを入力
- 「ログイン」ボタンをクリック

### Then（期待結果）
- 認証が成功すれば、ホーム画面に遷移
- 認証トークンがセッションに保存される
- 認証が失敗すれば、エラーメッセージを表示

---

## 受け入れ条件（Acceptance Criteria）

- [ ] 正しいメールアドレスとパスワードでログインできる
- [ ] 間違った認証情報ではエラーメッセージが表示される
- [ ] ログイン後は認証が必要なページにアクセスできる
- [ ] ログアウト機能も動作する
- [ ] セッションの有効期限は24時間

---

## UI要件

### UI必要性
- [x] UI必要

### UI概要
- ログインフォーム（メールアドレス、パスワード入力欄）
- ログインボタン
- エラーメッセージ表示エリア
- 「パスワードを忘れた」リンク

### Figma
- [ ] Figmaデザイン必要
- [ ] Figmaデザイン完成
- Figmaリンク: [後で追加]

---

## 技術的考慮事項

### 依存関係
- 依存するStory: なし
- ブロックされるStory: story-005（ユーザーダッシュボード）

### 技術的課題
- JWT vs セッションベース認証の選択
- パスワードハッシュ化（bcrypt）
- CSRF対策

### セキュリティ
- パスワードは必ずハッシュ化して保存
- ブルートフォース攻撃対策（レート制限）
- HTTPS必須

### パフォーマンス
- 認証リクエストは500ms以内

---

## Out of Scope（このStoryでやらないこと）

- ソーシャルログイン（Google/GitHub等）→ 将来機能
- 多要素認証（MFA）→ 将来機能
- パスワードリセット →  別Story

---

## 補足情報

### 背景
ユーザーに認証を提供し、個人データへのアクセスを保護する必要がある。

### 参考資料
- [Auth0 ベストプラクティス]
- [OWASP 認証ガイドライン]

---

## 進捗トラッキング

- [x] Story作成完了
- [ ] UI設計完了（該当する場合）
- [ ] 調査＆設計完了
- [ ] タスク分解完了
- [ ] 実装完了
- [ ] レビュー完了

---

## Notes

[その他のメモや気づき]
```

---

### Step 7: meta.json の生成

**承認ワークフロー統合** - Story作成後、`.dgic/stories/story-XXX/meta.json` を生成します。

詳細: [.claude/rules/approval-workflow.md](../../rules/approval-workflow.md)

```json
{
  "id": "story-004",
  "title": "user-login",
  "phase": "story-generated",
  "created_at": "2026-02-27T10:00:00Z",
  "updated_at": "2026-02-27T10:00:00Z",
  "approvals": {
    "story": {
      "generated": true,
      "approved": false
    },
    "design": {
      "generated": false,
      "approved": false
    },
    "tasks": {
      "generated": false,
      "approved": false
    },
    "impl": {
      "generated": false,
      "approved": false
    },
    "review": {
      "generated": false,
      "approved": false
    }
  },
  "files": {
    "story": ".dgic/stories/story-004/story.md",
    "design": null,
    "tasks": null,
    "impl": null,
    "review": null
  },
  "stats": {
    "total_tasks": 0,
    "completed_tasks": 0,
    "test_coverage": 0
  },
  "language": "ja"
}
```

---

### Step 8: 成果物の保存とレポート

```
✅ Story 004 を作成しました

📄 ファイル:
  → .dgic/stories/story-004/story.md
  → .dgic/stories/story-004/meta.json

📋 Story概要:
  As a 一般ユーザー
  Given ログインページにアクセスした状態
  When メールアドレスとパスワードを入力してログインボタンをクリック
  Then 認証が成功すれば、ホーム画面に遷移

🎨 UI: 必要
  → /asta:figma story-004 でFigmaプロンプトを生成できます

📋 承認が必要です:
  このStoryを承認してください:
    /asta:approve story-004

  または -y フラグで承認をスキップ:
    /asta:design story-004 -y

🚀 次のステップ:
  1. /asta:approve story-004  （承認）
  2. /asta:figma story-004     （UIがある場合）
  3. /asta:design story-004    （設計フェーズへ）

Story作成が完了しました！次は承認して設計に進みましょう。
```

---

## 出力フォーマット

### Story ID生成ルール
```
story-XXX-[brief-title]

例:
- story-001-user-login.md
- story-002-todo-create.md
- story-003-dashboard-view.md
```

### brief-titleの生成
- 小文字
- ハイフン区切り
- 3-5単語程度
- 機能を端的に表現

---

## Gemini委譲のタイミング

### 1. 既存Storyとの重複チェック
```
目的: 重複開発を防ぐ
委譲内容: .dgic/stories/ の分析
```

### 2. 技術的フィージビリティチェック
```
目的: 実現可能性の確認
委譲内容: 技術的課題の洗い出し
→ Codex に委譲する方が適切な場合もあり
```

---

## エラーハンドリング

### .dgic/ が存在しない
```
❌ エラー: プロジェクトが初期化されていません

まず以下を実行してください：
  /asta:init

プロジェクトの初期化が必要です。
```

### Story番号の重複
```
⚠️ 警告: story-004.md は既に存在します

既存のStoryを確認してください：
  .dgic/stories/story-004-xxx.md

新しいStoryを作成する場合は、次の番号(005)を使用します。
```

---

## 重要な原則

### 1. 小さく切る
- 1つのStoryは1-3日で完了する粒度
- 大きすぎる場合は分割を提案

### 2. 具体的に
- 曖昧な表現は避ける
- テスト可能な受け入れ条件

### 3. 独立性
- 他のStoryに依存しすぎない
- 依存がある場合は明示

### 4. 価値志向
- ユーザーにとっての価値が明確
- 技術的な話だけにならない

---

## 例: Story作成の対話フロー

```
User: /asta:story "ユーザーがTodoを作成できる"

You: 📋 Story作成を開始します

この機能について確認させてください：

1. Todoを作成するのは誰ですか？
   - 一般ユーザー（ログイン済み）
   - ゲストユーザー
   - その他

User: 一般ユーザー（ログイン済み）です

You: ありがとうございます。

2. Todoの作成は、どの画面から行いますか？
   - Todo一覧画面
   - ダッシュボード
   - その他

User: Todo一覧画面です

You: 了解しました。

3. Todoに必要な情報は何ですか？
   - タイトル（必須）
   - 説明（任意）
   - 期限（任意）
   - その他

User: タイトル（必須）と期限（任意）です

You: ✅ Story 002 を作成しました

📄 .dgic/stories/story-002-todo-create.md

As a ログイン済みユーザー
Given Todo一覧画面にいる状態
When 「新しいTodo」ボタンをクリックし、タイトルと期限を入力して保存
Then 新しいTodoが一覧に表示される

🚀 次のステップ: /asta:design story-002
```
