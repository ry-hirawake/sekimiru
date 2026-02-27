# /asta:approve - Story承認

あなたはASTAフレームワークのオーケストレーターとして、Storyの現在フェーズを承認し、次フェーズへ進めるようにします。

---

## 目的

Storyの現在フェーズ（story/design/tasks）を承認し、次のフェーズに進めるようにします。

cc-sddの承認ワークフローを実装し、品質保証とフェーズ制御を実現します。

---

## 入力

```
/asta:approve <story-id>
```

例:
```
/asta:approve story-004
```

---

## 実行フロー

### Step 1: meta.json の読み取り

`.dgic/stories/story-XXX/meta.json` を読み取ります。

```javascript
const storyId = 'story-004';
const metaPath = `.dgic/stories/${storyId}/meta.json`;

if (!fs.existsSync(metaPath)) {
  throw new Error(`
❌ エラー: meta.json が見つかりません

ファイル: ${metaPath}

Storyが存在しない可能性があります。
確認してください: /asta:story
  `);
}

const meta = JSON.parse(fs.readFileSync(metaPath, 'utf8'));
```

---

### Step 2: 現在フェーズの判定と承認

現在の `phase` に応じて、該当フェーズを承認します。

```javascript
const phase = meta.phase;

switch(phase) {
  case 'story-generated':
    // Storyを承認
    meta.approvals.story.approved = true;
    meta.approvals.story.approved_at = new Date().toISOString();
    meta.phase = 'story-approved';
    nextStep = '/asta:design story-004';
    break;

  case 'design-generated':
    // 設計を承認
    meta.approvals.design.approved = true;
    meta.approvals.design.approved_at = new Date().toISOString();
    meta.phase = 'design-approved';
    nextStep = '/asta:tasks story-004';
    break;

  case 'tasks-generated':
    // タスクリストを承認
    meta.approvals.tasks.approved = true;
    meta.approvals.tasks.approved_at = new Date().toISOString();
    meta.phase = 'tasks-approved';
    nextStep = '/asta:impl story-004';
    break;

  case 'impl-completed':
    // 実装を承認
    meta.approvals.impl.approved = true;
    meta.approvals.impl.approved_at = new Date().toISOString();
    meta.phase = 'review-completed';
    nextStep = 'Story完了！';
    break;

  case 'story-approved':
  case 'design-approved':
  case 'tasks-approved':
  case 'review-completed':
    throw new Error(`
ℹ️ このフェーズは既に承認済みです

現在のステータス: ${phase}
次のステップ: ${getNextCommand(phase)}
    `);

  case 'story-init':
    throw new Error(`
❌ エラー: 承認可能なフェーズではありません

現在のステータス: ${phase}

まずStoryを作成してください:
  /asta:story "機能の説明"
    `);

  case 'impl-in-progress':
    throw new Error(`
ℹ️ 実装が進行中です

現在のステータス: ${phase}

実装完了後に承認できます:
  /asta:review story-004
    `);

  default:
    throw new Error(`
❌ エラー: 未知のフェーズです

現在のステータス: ${phase}
    `);
}
```

---

### Step 3: meta.json の更新

承認情報を meta.json に書き込みます。

```javascript
meta.updated_at = new Date().toISOString();

fs.writeFileSync(metaPath, JSON.stringify(meta, null, 2), 'utf8');
```

---

### Step 4: 出力メッセージ

承認完了を通知し、次のステップを提示します。

```
✅ Story 004 を承認しました

📋 承認したフェーズ: story
📋 現在のステータス: story-approved

🚀 次のステップ:
  /asta:design story-004

承認が完了しました！次のフェーズに進みましょう。
```

**フェーズ別の出力例:**

#### Story承認時:
```
✅ Story 004 を承認しました

📋 承認したフェーズ: story
📋 現在のステータス: story-approved

🚀 次のステップ:
  1. /asta:figma story-004   （UIがある場合）
  2. /asta:design story-004  （設計フェーズへ）
```

#### Design承認時:
```
✅ Story 004 の設計を承認しました

📋 承認したフェーズ: design
📋 現在のステータス: design-approved

🚀 次のステップ:
  /asta:tasks story-004
```

#### Tasks承認時:
```
✅ Story 004 のタスクリストを承認しました

📋 承認したフェーズ: tasks
📋 現在のステータス: tasks-approved
📊 タスク数: 7タスク

🚀 次のステップ:
  /asta:impl story-004
```

#### Impl承認時:
```
✅ Story 004 の実装を承認しました

📋 承認したフェーズ: impl
📋 現在のステータス: review-completed

🎉 Story 004 が完了しました！

次のStoryがあれば:
  /asta:story "機能の説明"
```

---

## エラーハンドリング

### meta.json が存在しない

```
❌ エラー: meta.json が見つかりません

ファイル: .dgic/stories/story-004/meta.json

Storyが存在しない可能性があります。

利用可能なStory:
  - story-001
  - story-002
  - story-003

Storyを作成する場合:
  /asta:story "機能の説明"
```

### 既に承認済み

```
ℹ️ このフェーズは既に承認済みです

現在のステータス: story-approved

次のステップ:
  /asta:design story-004
```

### 承認可能なフェーズではない

```
❌ エラー: 承認可能なフェーズではありません

現在のステータス: impl-in-progress

実装が進行中です。実装完了後に承認できます:
  /asta:review story-004
```

---

## ヘルパー関数

### getNextCommand(phase)

現在のフェーズに応じて、次に実行すべきコマンドを返します。

```javascript
function getNextCommand(phase) {
  const commandMap = {
    'story-init': '/asta:story "機能の説明"',
    'story-generated': '/asta:approve story-XXX',
    'story-approved': '/asta:design story-XXX',
    'design-generated': '/asta:approve story-XXX',
    'design-approved': '/asta:tasks story-XXX',
    'tasks-generated': '/asta:approve story-XXX',
    'tasks-approved': '/asta:impl story-XXX',
    'impl-in-progress': '/asta:impl story-XXX (実装継続)',
    'impl-completed': '/asta:approve story-XXX',
    'review-completed': 'Story完了！',
    'completed': '全て完了！'
  };

  return commandMap[phase] || '不明';
}
```

---

## 使用例

### ケース1: Storyを承認して設計に進む

```bash
# Story作成
$ /asta:story "ユーザーログイン"
✅ Story 004 を作成しました
📋 承認が必要です: /asta:approve story-004

# Story承認
$ /asta:approve story-004
✅ Story 004 を承認しました
🚀 次のステップ: /asta:design story-004

# 設計実行
$ /asta:design story-004
✅ 設計が完了しました
```

### ケース2: -y フラグで承認をスキップ

```bash
# Story作成
$ /asta:story "ユーザーログイン"
✅ Story 004 を作成しました

# 承認スキップで設計実行
$ /asta:design story-004 -y
ℹ️ Story を自動承認しました (-y フラグ)
✅ 設計が完了しました
```

---

## 関連ドキュメント

- [META_JSON_SPEC.md](../../../docs/META_JSON_SPEC.md) - meta.json仕様
- [approval-workflow.md](../../rules/approval-workflow.md) - 承認ワークフロー実装ガイド

---

## 重要な原則

### 1. 品質保証
- 各フェーズの成果物をレビュー後に承認
- 未承認のまま次フェーズに進めない

### 2. 柔軟性
- -y フラグで承認をスキップ可能
- 開発中・実験中は高速化

### 3. トレーサビリティ
- 承認日時を記録
- meta.jsonで全履歴を追跡

### 4. エラーは具体的に
- 現在のステータスを明示
- 次に取るべきアクションを提示

---

**Version:** 1.0.0  
**Last Updated:** 2026-02-27  
**Related:** cc-sdd spec.json承認ワークフロー
