# ASTA 承認ワークフロー - 実装ガイド

このドキュメントは、ASTAコマンド実装時に**meta.json**を用いた承認ワークフローを統合する方法を定義します。

---

## 概要

cc-sddの`spec.json`に相当する**meta.json**をStory単位で管理し、フェーズ間の承認を制御します。

---

## meta.json の構造

仕様: [docs/META_JSON_SPEC.md](../../docs/META_JSON_SPEC.md)

```json
{
  "id": "story-004",
  "title": "user-login",
  "phase": "design-generated",
  "created_at": "2026-02-27T10:00:00Z",
  "updated_at": "2026-02-27T15:30:00Z",
  "approvals": {
    "story": {
      "generated": true,
      "approved": true,
      "approved_at": "2026-02-27T10:15:00Z"
    },
    "design": {
      "generated": true,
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
    "story": ".dgic/stories/story-004-user-login.md",
    "design": ".dgic/designs/story-004-design.md",
    "tasks": ".dgic/tasks/story-004-tasks.md",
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

## フェーズ状態遷移

```
story-init
  ↓ /asta:story
story-generated (Story承認待ち)
  ↓ /asta:approve (または -y)
story-approved
  ↓ /asta:design
design-generated (Design承認待ち)
  ↓ /asta:approve (または -y)
design-approved
  ↓ /asta:tasks
tasks-generated (Tasks承認待ち)
  ↓ /asta:approve (または -y)
tasks-approved
  ↓ /asta:impl
impl-in-progress
  ↓ /asta:review
review-completed
  ↓ 全て完了
completed
```

---

## コマンド別実装パターン

### 1. /asta:story - meta.json生成

**実装内容:**
- Story作成後、`meta.json`を生成
- phase: `"story-generated"`
- approvals.story.generated: `true`

**実装例:**
```markdown
### Step 6A: meta.json の生成

Story作成後、`.dgic/stories/story-XXX/meta.json` を生成します。

\```json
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
    "design": { "generated": false, "approved": false },
    "tasks": { "generated": false, "approved": false },
    "impl": { "generated": false, "approved": false },
    "review": { "generated": false, "approved": false }
  },
  "files": {
    "story": ".dgic/stories/story-004-user-login.md",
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
\```

**出力メッセージ:**
\```
✅ Story 004 を作成しました

📄 ファイル:
  → .dgic/stories/story-004-user-login.md
  → .dgic/stories/story-004/meta.json

📋 承認が必要です:
  このStoryを承認してください:
    /asta:approve story-004

  または -y フラグで承認をスキップ:
    /asta:design story-004 -y
\```
```

---

### 2. /asta:design - 承認チェック

**実装内容:**
- 実行前に `meta.json` を読み取り
- `approvals.story.approved === true` をチェック
- OKなら設計実行、NGならエラー
- 設計完了後、phase: `"design-generated"` に更新

**実装例:**
```markdown
### Step 1A: 承認チェック

`.dgic/stories/story-XXX/meta.json` を読み取り、Story承認を確認します。

**承認チェック:**
\```javascript
const meta = JSON.parse(fs.readFileSync('.dgic/stories/story-004/meta.json'));

if (!meta.approvals.story.approved) {
  throw new Error(`
❌ エラー: Story story-004 が未承認です

まずStoryを承認してください:
  /asta:approve story-004

または -y フラグで承認をスキップ:
  /asta:design story-004 -y
  `);
}
\```

**-y フラグ対応:**
ユーザーが `-y` を指定した場合、承認チェックをスキップし、自動承認します。

\```javascript
if (args.includes('-y')) {
  // Storyを自動承認
  meta.approvals.story.approved = true;
  meta.approvals.story.approved_at = new Date().toISOString();
  meta.phase = 'story-approved';
  fs.writeFileSync('.dgic/stories/story-004/meta.json', JSON.stringify(meta, null, 2));
}
\```

---

### Step 6B: meta.json の更新

設計完了後、meta.jsonを更新します。

\```json
{
  "phase": "design-generated",
  "updated_at": "2026-02-27T11:30:00Z",
  "approvals": {
    "design": {
      "generated": true,
      "approved": false
    }
  },
  "files": {
    "design": ".dgic/designs/story-004-design.md"
  }
}
\```

**出力メッセージ:**
\```
✅ 設計が完了しました

📄 ファイル:
  → .dgic/designs/story-004-design.md

📋 承認が必要です:
  この設計を承認してください:
    /asta:approve story-004

  または -y フラグで承認をスキップ:
    /asta:tasks story-004 -y
\```
```

---

### 3. /asta:tasks - 承認チェック

**実装内容:**
- `approvals.design.approved === true` をチェック
- タスク分解後、phase: `"tasks-generated"` に更新

**実装例:**
```markdown
### Step 1A: 承認チェック

`.dgic/stories/story-XXX/meta.json` を読み取り、Design承認を確認します。

\```javascript
const meta = JSON.parse(fs.readFileSync('.dgic/stories/story-004/meta.json'));

if (!meta.approvals.design.approved) {
  throw new Error(`
❌ エラー: Design story-004 が未承認です

まず設計を承認してください:
  /asta:approve story-004

または -y フラグで承認をスキップ:
  /asta:tasks story-004 -y
  `);
}
\```
```

---

### 4. /asta:impl - 承認チェック

**実装内容:**
- `approvals.tasks.approved === true` をチェック
- 実装開始時、phase: `"impl-in-progress"` に更新
- 実装完了後、phase: `"impl-completed"` に更新

---

### 5. /asta:approve - 承認コマンド

**新規コマンド:**
```
/asta:approve <story-id>
```

**実装内容:**
- 現在のphaseに応じて、該当フェーズを承認
- phase遷移を実行

**実装例:**
```markdown
# /asta:approve - Story承認

Storyの現在フェーズを承認し、次フェーズへ進めるようにします。

## 入力

\```
/asta:approve <story-id>
\```

## 実行フロー

### Step 1: meta.json の読み取り

\```javascript
const meta = JSON.parse(fs.readFileSync('.dgic/stories/story-004/meta.json'));
\```

### Step 2: 現在フェーズの判定

\```javascript
const phase = meta.phase;

switch(phase) {
  case 'story-generated':
    meta.approvals.story.approved = true;
    meta.approvals.story.approved_at = new Date().toISOString();
    meta.phase = 'story-approved';
    break;
  case 'design-generated':
    meta.approvals.design.approved = true;
    meta.approvals.design.approved_at = new Date().toISOString();
    meta.phase = 'design-approved';
    break;
  case 'tasks-generated':
    meta.approvals.tasks.approved = true;
    meta.approvals.tasks.approved_at = new Date().toISOString();
    meta.phase = 'tasks-approved';
    break;
  default:
    throw new Error('承認可能なフェーズではありません');
}
\```

### Step 3: meta.json の更新

\```javascript
meta.updated_at = new Date().toISOString();
fs.writeFileSync('.dgic/stories/story-004/meta.json', JSON.stringify(meta, null, 2));
\```

### Step 4: 出力メッセージ

\```
✅ Story 004 を承認しました

📋 現在のステータス: design-approved

🚀 次のステップ:
  /asta:tasks story-004
\```
```

---

## エラーメッセージ標準化

### ApprovalRequired エラー

```
❌ エラー: Story story-004 が未承認です

現在のステータス: story-generated
承認待ちフェーズ: story

以下のいずれかを実行してください:

1. 承認してから進む:
   /asta:approve story-004
   /asta:design story-004

2. 承認をスキップ (-y フラグ):
   /asta:design story-004 -y
```

### InvalidPhase エラー

```
❌ エラー: 無効なフェーズです

現在のステータス: story-init
実行しようとしたコマンド: /asta:tasks

まず以下を完了してください:
  1. /asta:story "機能の説明"
  2. /asta:design story-004
  3. /asta:tasks story-004
```

---

## ベストプラクティス

### 1. meta.json は常に最新に保つ
- 各コマンド実行時に必ず更新
- updated_at を正確に記録

### 2. -y フラグの適切な使用
- 開発中・実験中は `-y` で高速化
- 本番環境では承認プロセスを厳守

### 3. エラーは具体的に
- 現在のステータスを明示
- 次に取るべきアクションを提示

### 4. ファイルパスは相対パス
- `.dgic/` からの相対パス
- meta.json.files に記録

---

## 実装チェックリスト

各コマンドに以下を実装:

- [ ] **meta.json 読み取り**
  - ファイル存在チェック
  - JSON パース

- [ ] **承認チェック**
  - 前フェーズの承認確認
  - -y フラグ対応

- [ ] **Phase更新**
  - 適切なphase値への遷移
  - updated_at の更新

- [ ] **approvals更新**
  - generated/approved フラグ
  - approved_at タイムスタンプ

- [ ] **files更新**
  - 生成ファイルのパス記録

- [ ] **エラーハンドリング**
  - ApprovalRequired
  - InvalidPhase
  - FileNotFound

---

**Version:** 1.0.0  
**Last Updated:** 2026-02-27  
**Related Docs:** [META_JSON_SPEC.md](../../docs/META_JSON_SPEC.md)
