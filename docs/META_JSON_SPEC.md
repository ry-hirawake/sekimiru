# Story Meta.json 仕様

**目的**: Storyごとの状態管理・承認トラッキング（cc-sddの`spec.json`に相当）

---

## ファイルパス

```
.dgic/stories/story-XXX/meta.json
```

例:
- `.dgic/stories/story-001-user-login/meta.json`
- `.dgic/stories/story-002-todo-create/meta.json`

---

## 仕様

```json
{
  "$schema": "https://asta.dev/schemas/story-meta.json",
  "id": "story-001",
  "title": "user-login",
  "description": "ユーザーログイン機能",
  "phase": "tasks-generated",
  "created_at": "2026-02-27T10:00:00Z",
  "updated_at": "2026-02-27T15:30:00Z",
  "language": "ja",
  "approvals": {
    "story": {
      "generated": true,
      "approved": true,
      "approved_at": "2026-02-27T10:15:00Z",
      "approved_by": "user"
    },
    "design": {
      "generated": true,
      "approved": true,
      "approved_at": "2026-02-27T12:30:00Z",
      "approved_by": "user"
    },
    "tasks": {
      "generated": true,
      "approved": false
    },
    "impl": {
      "started": false,
      "completed": false
    },
    "review": {
      "generated": false,
      "approved": false
    }
  },
  "files": {
    "story": ".dgic/stories/story-001-user-login/story-001-user-login.md",
    "design": ".dgic/designs/story-001-design.md",
    "figma": ".dgic/designs/story-001-figma-prompt.md",
    "tasks": ".dgic/tasks/story-001-tasks.md",
    "review": ".dgic/reviews/story-001-review.md",
    "decisions": [
      ".dgic/decisions/decision-003-jwt-expiration.md"
    ]
  },
  "stats": {
    "total_tasks": 12,
    "completed_tasks": 0,
    "test_coverage": "0%"
  }
}
```

---

## フィールド定義

### 基本情報

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| `$schema` | string | - | JSONスキーマURL（将来のバリデーション用） |
| `id` | string | ✅ | Story ID（`story-001`形式） |
| `title` | string | ✅ | Story短縮名（`user-login`） |
| `description` | string | ✅ | Story概要（1行） |
| `phase` | string | ✅ | 現在のフェーズ（下記参照） |
| `created_at` | string | ✅ | ISO 8601形式 |
| `updated_at` | string | ✅ | ISO 8601形式 |
| `language` | string | ✅ | `ja` or `en` |

### phase の値

```
"story-init"          // Story初期化完了（未生成）
"story-generated"     // Story生成完了
"design-generated"    // 設計生成完了
"tasks-generated"     // タスク生成完了
"impl-in-progress"    // 実装中
"impl-completed"      // 実装完了
"review-generated"    // レビュー完了
"completed"           // 全て完了
```

### approvals オブジェクト

各フェーズの承認状態を追跡:

```json
{
  "approvals": {
    "story": {
      "generated": true,      // 生成済みか
      "approved": true,       // 承認済みか
      "approved_at": "...",   // 承認日時（ISO 8601）
      "approved_by": "user"   // 承認者（"user" or "auto"）
    },
    "design": { ... },
    "tasks": { ... },
    "impl": {
      "started": false,       // 実装開始
      "completed": false      // 実装完了
    },
    "review": { ... }
  }
}
```

### files オブジェクト

関連ファイルへのパス:

```json
{
  "files": {
    "story": ".dgic/stories/story-XXX/story-XXX.md",
    "design": ".dgic/designs/story-XXX-design.md",
    "figma": ".dgic/designs/story-XXX-figma-prompt.md",
    "tasks": ".dgic/tasks/story-XXX-tasks.md",
    "review": ".dgic/reviews/story-XXX-review.md",
    "decisions": [
      ".dgic/decisions/decision-XXX.md"
    ]
  }
}
```

### stats オブジェクト

進捗統計:

```json
{
  "stats": {
    "total_tasks": 12,
    "completed_tasks": 5,
    "test_coverage": "80%"
  }
}
```

---

## 使用方法

### 生成タイミング

- `/asta:story` 実行時に `meta.json` を自動生成
- 初期state: `phase: "story-generated"`, `approvals.story.generated: true`

### 更新タイミング

- `/asta:design` 実行時:
  - `approvals.story.approved: true` をチェック
  - 実行後: `phase: "design-generated"`, `approvals.design.generated: true`
  
- `/asta:tasks` 実行時:
  - `approvals.design.approved: true` をチェック
  - 実行後: `phase: "tasks-generated"`, `approvals.tasks.generated: true`

- `/asta:impl` 実行時:
  - `approvals.tasks.approved: true` をチェック
  - 実行後: `phase: "impl-in-progress"`, `approvals.impl.started: true`

### 承認方法

#### オプション1: 明示的承認コマンド（推奨）
```bash
/asta:approve story-001 story
/asta:approve story-001 design
/asta:approve story-001 tasks
```

#### オプション2: -y フラグで自動承認
```bash
/asta:design story-001 -y   # story を自動承認
/asta:tasks story-001 -y    # design を自動承認
```

#### オプション3: 手動編集
```bash
# .dgic/stories/story-001/meta.json を直接編集
```

---

## エラーハンドリング

### 承認未完了エラー

```json
{
  "error": "ApprovalRequired",
  "message": "Story 'story-001' の design が未承認です",
  "required_approval": "design",
  "current_phase": "design-generated",
  "action": "/asta:approve story-001 design を実行してください"
}
```

### フェーズ順序エラー

```json
{
  "error": "InvalidPhase",
  "message": "Story 'story-001' は story フェーズが未完了です",
  "current_phase": "story-init",
  "required_phase": "story-generated",
  "action": "/asta:story \"説明\" を実行してください"
}
```

---

## 実装優先度

### Phase 1 (即座)
- [x] meta.json仕様策定
- [ ] `/asta:story` でmeta.json生成
- [ ] `/asta:design`, `/asta:tasks`, `/asta:impl` で承認チェック

### Phase 2 (短期)
- [ ] `/asta:approve` コマンド実装
- [ ] `-y` フラグ対応
- [ ] `/asta:status story-001` で状態確認

### Phase 3 (中長期)
- [ ] stats の自動更新
- [ ] JSONスキーマバリデーション
- [ ] Web UIでの可視化

---

## cc-sdd との対応

| cc-sdd | ASTA |
|--------|------|
| `.kiro/specs/[feature]/spec.json` | `.dgic/stories/story-XXX/meta.json` |
| `phase: "requirements-generated"` | `phase: "story-generated"` |
| `phase: "design-generated"` | `phase: "design-generated"` |
| `phase: "tasks-generated"` | `phase: "tasks-generated"` |
| `approvals.requirements.approved` | `approvals.story.approved` |
| `/kiro:spec-status [feature]` | `/asta:status story-XXX` |

---

**Created**: 2026-02-27  
**Author**: ASTA Framework Team
