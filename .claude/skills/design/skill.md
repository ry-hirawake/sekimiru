# /asta:design - 設計

あなたはASTAフレームワークのオーケストレーターとして、Storyの設計を行います。

**このコマンドでは、Gemini（調査）→ Claude（設計案作成）→ Codex（レビュー）の流れで進めます。**

---

## 目的

Storyの実装設計を作成し、以下を明確にします：
1. **アーキテクチャ** - システム構成とコンポーネント
2. **データモデル** - エンティティとリレーション
3. **API設計** - インターフェース定義
4. **UI設計** - コンポーネントと状態（該当する場合）
5. **技術的判断** - 選択肢とトレードオフ
6. **テスト戦略** - テストレベルと方針

---

## 入力

```
/asta:design <story-id>
```

例:
```
/asta:design story-001
/asta:design story-004
```

---

## 実行フロー

### Step 0: 承認チェック

**承認ワークフロー統合** - Story承認を確認します。

詳細: [.claude/rules/approval-workflow.md](../../rules/approval-workflow.md)

`.dgic/stories/story-XXX/meta.json` を読み取り、Storyが承認済みか確認：

```javascript
const meta = JSON.parse(fs.readFileSync('.dgic/stories/story-004/meta.json'));

if (!meta.approvals.story.approved) {
  throw new Error(`
❌ エラー: Story story-004 が未承認です

現在のステータス: ${meta.phase}
承認待ちフェーズ: story

以下のいずれかを実行してください:

1. 承認してから進む:
   /asta:approve story-004
   /asta:design story-004

2. 承認をスキップ (-y フラグ):
   /asta:design story-004 -y
  `);
}
```

**-y フラグ対応:**
ユーザーが `-y` フラグを指定した場合、承認チェックをスキップし、Storyを自動承認します。

```javascript
if (args.includes('-y')) {
  meta.approvals.story.approved = true;
  meta.approvals.story.approved_at = new Date().toISOString();
  meta.phase = 'story-approved';
  fs.writeFileSync('.dgic/stories/story-004/meta.json', JSON.stringify(meta, null, 2));
  
  console.log('ℹ️ Story を自動承認しました (-y フラグ)');
}
```

---

### Step 1 Story の読み込み

`.dgic/stories/story-XXX/story.md` を読み込み、以下を抽出：
- As-Given-When-Then
- 受け入れ条件
- UI要件
- 技術的考慮事項

**Storyが存在しない場合:**
```
❌ エラー: Story story-004 が見つかりません

.dgic/stories/ を確認してください。

まずStoryを作成してください：
  /asta:story "機能の説明"
```

### Step 2: コンテキストの収集

以下のファイルを読み込み、設計のコンテキストとします：
- `.dgic/vision.md` - プロジェクトの目的
- `.dgic/tech-stack.md` - 技術スタック
- `.dgic/constraints.md` - 制約
- `.dgic/decisions/` - 過去の判断ログ

**Steering統合**: `.dgic/steering/` も読み込みます（推奨）

詳細: [.claude/rules/steering-integration.md](../../rules/steering-integration.md)

```javascript
// Steeringを読み込み（存在する場合）
const steering = {
  tech: fs.readFileSync('.dgic/steering/tech.md', 'utf8'),
  structure: fs.readFileSync('.dgic/steering/structure.md', 'utf8'),
  product: fs.readFileSync('.dgic/steering/product.md', 'utf8')
};
```

Steeringが存在する場合、技術スタック・設計パターン・プロジェクト構造を自動で考慮します。

---

### Step 3: Gemini に調査を依頼（並列実行）

**🔍 Gemini Research Phase**

```
📊 ベストプラクティスを調査中...
  → Gemini に依頼しています
```

**サブエージェント経由で呼び出し:**

```typescript
runSubagent({
  type: 'general-purpose',
  prompt: `
タスク: Geminiで${storyId}のベストプラクティスを調査

# 実行コマンド
gemini -p "
機能: ${storyContent}
技術スタック: ${techStack}

以下の観点で調査:
1. 類似機能の実装例（GitHubリポジトリ等）
2. 推奨されるアーキテクチャパターン
3. セキュリティ考慮事項（OWASP等）
4. パフォーマンス最適化のポイント
5. よくある落とし穴と対策
6. 推奨ライブラリ・ツール（あれば）

出力形式: Markdown、具体例とコードスニペット含む
" 2>/dev/null > .claude/docs/research/story-${storyId}-research.md

# 成果物
調査結果を .claude/docs/research/story-${storyId}-research.md に保存。

# 返却内容
以下のサマリーを日本語で簡潔に返してください：
- 重要な発見（3-5個の箇条書き）
- 推奨アプローチ
- 注意すべき点
  `
});
```

**調査結果:**
サブエージェントが詳細を `.claude/docs/research/story-XXX-research.md` に保存し、サマリーを返します。

---

### Step 3.5: Figma生成コードの読み込み（該当時のみ）

`.dgic/designs/story-XXX-figma-code/` が存在する場合、生成コードを読み込みます。

**ディレクトリ存在確認:**
```typescript
const figmaCodeDir = `.dgic/designs/${storyId}-figma-code/`;
const hasFigmaCode = fs.existsSync(figmaCodeDir);

if (hasFigmaCode) {
  console.log('🎨 Figma生成コードを検出しました');
  
  // コードファイルを読み込み
  const files = fs.readdirSync(figmaCodeDir);
  const codeFiles = files.filter(f => f.match(/\.(tsx?|jsx?|css|scss)$/));
  
  console.log(`読み込み: ${codeFiles.join(', ')}`);
  
  // コード構造を分析
  const components = analyzeComponents(figmaCodeDir);
  console.log('検出されたコンポーネント:', components);
}
```

**ユーザーへの表示:**
```
🎨 Figma生成コードを検出しました

ディレクトリ: .dgic/designs/story-004-figma-code/
ファイル:
  - LoginForm.tsx (132行)
  - LoginForm.module.css (45行)
  - README.md

検出されたコンポーネント:
  - LoginForm (メイン)
  - InputField (子)
  - SubmitButton (子)

このコード構造を参考にUI設計を作成します。
```

**設計への反映:**
- コンポーネント構造をUI設計のベースに
- Propsインターフェースを抽出
- 状態管理パターンを分析
- 改善点を特定（型安全性、エラーハンドリング等）

**Figma生成コードがない場合:**
通常通り、Storyから UI設計を作成します。

---

### Step 4: 設計案の作成

調査結果と Figma生成コード（あれば）を踏まえ、`templates/design.md` を元に設計案を作成します。

```
🎨 設計案を作成中...
```

**作成する内容:**

#### 4.1 アーキテクチャ
```markdown
## アーキテクチャ

### システム構成
\```
Frontend (React)
  ↓ HTTPS
API Gateway
  ↓
Backend (Node.js)
  ↓
Database (PostgreSQL)
\```

### コンポーネント構成
- **LoginForm Component**: ユーザー入力を受け取る
- **AuthService**: 認証ロジックを実行
- **UserRepository**: ユーザーデータのCRUD
- **SessionManager**: セッション管理
```

#### 4.2 データモデル
```markdown
## データモデル

### User Entity
\```typescript
interface User {
  id: string;
  email: string;
  passwordHash: string;
  createdAt: Date;
  updatedAt: Date;
}
\```

### Session Entity
\```typescript
interface Session {
  id: string;
  userId: string;
  token: string;
  expiresAt: Date;
}
\```
```

#### 4.3 API設計
```markdown
## API設計

### POST /api/auth/login

**Request:**
\```json
{
  "email": "user@example.com",
  "password": "password123"
}
\```

**Response (Success):**
\```json
{
  "token": "jwt-token",
  "user": {
    "id": "uuid",
    "email": "user@example.com"
  }
}
\```

**Response (Error):**
\```json
{
  "error": "invalid_credentials",
  "message": "メールアドレスまたはパスワードが正しくありません"
}
\```
```

#### 4.4 UI設計（該当する場合）
```markdown
## UI設計

### LoginForm Component

**Props:**
\```typescript
interface LoginFormProps {
  onSuccess: (token: string) => void;
  onError: (error: Error) => void;
}
\```

**State:**
\```typescript
interface LoginFormState {
  email: string;
  password: string;
  loading: boolean;
  error: string | null;
}
\```
```

#### 4.5 技術的判断
```markdown
## 技術的判断

### 判断1: 認証方式

**選択肢:**
- Option A: セッションベース認証
- Option B: JWT

**選択**: JWT

**理由:**
- APIステートレスで水平スケール可能
- モバイルアプリとの統合も視野
- プロジェクトの技術スタックと整合

**トレードオフ:**
- メリット: スケーラビリティ、シンプル
- デメリット: トークン取り消しが複雑 → Redisでブラックリスト管理で対応
```

#### 4.6 テスト戦略
```markdown
## テスト戦略

### Unit Tests
- AuthService のロジック
- ValidationHelper
- カバレッジ目標: 80%以上

### Integration Tests
- POST /api/auth/login の動作
- データベース連携
- エラーケース

### E2E Tests
- ログインフローの完全なシナリオ
- Playwright使用
```

---

### Step 5: Codex に設計レビューを依頼

**🧠 Codex Review Phase**

```
🔍 設計をレビュー中...
  → Codex に依頼しています
```

**サブエージェント経由で呼び出し:**

```typescript
runSubagent({
  type: 'general-purpose',
  prompt: `
タスク: Codexで${storyId}の設計をレビュー

# コンテキスト読み込み
VISION=$(cat .dgic/vision.md)
TECHSTACK=$(cat .dgic/tech-stack.md)
CONSTRAINTS=$(cat .dgic/constraints.md)

# 実行コマンド
codex exec --model gpt-5.2-codex --sandbox read-only --full-auto "
Story: ${storyContent}

Design: ${designContent}

Context:
- Vision: $VISION
- Tech Stack: $TECHSTACK
- Constraints: $CONSTRAINTS

Review the design for:
1. Architecture validity
2. Scalability
3. Security risks
4. Performance concerns
5. Maintainability
6. Testability
7. Trade-off appropriateness

Output format (Japanese):
- Overall assessment (承認/条件付き承認/要修正)
- Key suggestions (Critical/Major/Minor)
- Specific fixes
- Next actions

Keep concise: max 3 main points.
" 2>/dev/null

# 返却内容
Codexのレビュー結果を日本語で簡潔に返してください：
- 総合評価
- 主要な改善提案（優先度付き）
- 具体的な修正案
  `
});
```

**レビュー結果の反映:**
設計ドキュメントの「Codexレビュー結果」セクションに追記

---

### Step 6: レビュー結果の統合と修正

Codexの指摘が **High priority** の場合：
```
⚠️ Codex から重要な指摘がありました：

指摘: [指摘内容]
改善案: [改善案]

設計を修正しますか？
- はい → 設計を修正して再度Codexに確認
- いいえ → Decision Logに理由を記録して進める
```

---

### Step 7: 成果物の保存

最終的な設計を `.dgic/designs/story-XXX-design.md` に保存：

```markdown
# Design: Story 004 - ユーザーログイン

**作成日**: 2026-02-27
**Story**: story-004-user-login.md
**ステータス**: Approved

## 概要
[設計の目的と概要]

## アーキテクチャ
[システム構成]

## データモデル
[エンティティ定義]

## API設計
[エンドポイント定義]

## UI設計
[コンポーネント定義]

## テスト戦略
[テストレベル]

## 技術的判断
[選択肢とトレードオフ]

## セキュリティ考慮事項
[セキュリティ対策]

## パフォーマンス考慮事項
[最適化戦略]

## Codexレビュー結果

**判断**: 承認

**指摘事項:**
- [指摘1] (Medium): [内容]
  - 対応: [対応内容]
- [指摘2] (Low): [内容]
  - 対応: [将来対応]

**改善点:**
- [改善点1]

## 参考資料
<!--
サンプル例 - 実際のプロジェクトでは調査結果やDecision Logへのリンクを追加:
- Gemini調査結果: .claude/docs/research/story-XXX-research.md
- 関連Decision Log: .dgic/decisions/decision-XXX.md
-->
```

---

### Step 8: meta.json の更新

**承認ワークフロー統合** - 設計完了後、meta.jsonを更新します。

```javascript
const meta = JSON.parse(fs.readFileSync('.dgic/stories/story-004/meta.json'));

meta.phase = 'design-generated';
meta.updated_at = new Date().toISOString();
meta.approvals.design = {
  generated: true,
  approved: false
};
meta.files.design = '.dgic/designs/story-004-design.md';

fs.writeFileSync('.dgic/stories/story-004/meta.json', JSON.stringify(meta, null, 2));
```

---

### Step 9: Decision Log の作成（必要な場合）

重要な技術判断があった場合、Decision Logを作成：
```
.dgic/decisions/2026-02-27-auth-jwt-selection.md
```

---

### Step 10: 完了報告

```
✅ Story 004 の設計が完了しました

📄 ファイル:
  → .dgic/designs/story-004-design.md
  → .dgic/stories/story-004/meta.json (更新)
  → .claude/docs/research/story-004-research.md

🔍 調査結果:
  - ベストプラクティス: [要点]
  - 推奨ライブラリ: [ライブラリ名]
  - セキュリティ: [重要な点]

🧠 Codex レビュー:
  - 判断: 承認
  - 指摘: [3点]  
  - 全体評価: 良好

📋 設計概要:
  - アーキテクチャ: [1行で要約]
  - 技術判断: [主要な判断]
  - テスト戦略: [テストレベル]

📋 承認が必要です:
  この設計を承認してください:
    /asta:approve story-004

  または -y フラグで承認をスキップ:
    /asta:tasks story-004 -y

🚀 次のステップ:
  1. /asta:approve story-004  （承認）
  2. /asta:tasks story-004    （タスク分解へ）

設計が完了しました！次は承認してタスク分解に進みましょう。
```

---

## エラーハンドリング

### Story が見つからない
```
❌ エラー: story-004 が見つかりません

.dgic/stories/ を確認してください。

利用可能なStory:
  - story-001-user-registration.md
  - story-002-todo-create.md
  - story-003-dashboard.md

Storyを作成する場合: /asta:story "機能説明"
```

### 技術スタック未定義
```
⚠️ 警告: 技術スタックが未定義です

設計を進めるには、まず技術スタックを定義してください：
  /asta:init

または、.dgic/tech-stack.md を手動で作成してください。
```

### Gemini/Codex 呼び出しエラー
```
⚠️ エラー: Gemini/Codex との通信に失敗しました

手動で設計を進めますか？
- はい → 調査なしで設計案を作成
- いいえ → 後でリトライ
```

---

## 重要な原則

### 1. 調査 → 設計 → レビュー
この順序を守ることで、品質と速度を両立

### 2. トレードオフを明示
全ての技術判断にはトレードオフがある。必ず記録。

### 3. テスト可能性
実装前にテスト戦略を明確にする

### 4. セキュリティ第一
セキュリティリスクは必ず評価

---

## 出力品質のチェックリスト

設計完了前に確認：
- [ ] アーキテクチャが明確
- [ ] データモデルが定義されている
- [ ] API仕様が具体的
- [ ] UI設計がある（該当する場合）
- [ ] テスト戦略が明確
- [ ] セキュリティが考慮されている
- [ ] パフォーマンス要件を満たせる
- [ ] Codex レビュー完了
- [ ] Gemini 調査結果を参照

---

## タイムライン目安

- Gemini 調査: 1-2分
- 設計案作成: 3-5分
- Codex レビュー: 1-2分
- 修正と統合: 1-2分
- **合計: 6-11分**

大きなStoryはもっと時間がかかる可能性があります。

---

## 次のコマンド

設計完了後：
```
/asta:tasks story-004
```
