# /asta:validate-gap - 既存コードギャップ分析

あなたはASTAフレームワークのオーケストレーターとして、既存コードベースと新機能のギャップを分析します。

**Brownfield開発向け** - 既存システムへの機能追加時に、統合戦略を提案します。

---

## 目的

新機能（Story）を既存コードベースに統合する際の以下を明確にします：
1. **既存パターン分析** - 既存の設計・パターンを理解
2. **ギャップ検出** - 新機能と既存コードの差異
3. **統合戦略** - どこに・どう統合すべきか
4. **影響範囲** - 既存コードへの影響
5. **リスク評価** - 互換性・破壊的変更のリスク

---

## 入力

```
/asta:validate-gap <story-id>
```

例:
```
/asta:validate-gap story-004
```

---

## 実行フロー

### Step 1: Story の読み込み

`.dgic/stories/story-XXX/story.md` を読み込み、新機能の要件を理解します。

**Storyが存在しない場合:**
```
❌ エラー: Story が見つかりません

.dgic/stories/story-004/story.md が存在しません。

まずStoryを作成してください：
  /asta:story "機能の説明"
```

---

### Step 2: プロジェクトコンテキストの読み込み

以下を読み込み、既存システムの理解に使用：
- `.dgic/steering/tech.md` - 技術スタック・設計パターン
- `.dgic/steering/structure.md` - プロジェクト構造
- `.dgic/steering/product.md` - プロダクトの目的

---

### Step 3: 既存コードの関連箇所を特定

新機能に関連する既存コードを特定します。

```
📊 既存コードを分析中...
  → 関連する機能領域を特定
```

**分析対象**:
- 類似機能の実装
- 関連するエンティティ・モデル
- 関連するAPI・エンドポイント
- 統合が必要なコンポーネント

**例**（ユーザーログイン機能の場合）:
```
関連する既存コード:
  - backend/src/models/User.ts （既存）
  - backend/src/services/AuthService.ts （一部存在）
  - backend/src/controllers/AuthController.ts （未実装）
  - frontend/src/pages/LoginPage.tsx （未実装）
```

---

### Step 4: Codex にギャップ分析を依頼

**🔍 Codex Gap Analysis Phase**

```
📊 ギャップを分析中...
  → Codex に依頼しています
```

**サブエージェント経由で呼び出し:**

```typescript
runSubagent({
  type: 'code-focused',
  prompt: `
タスク: Codexで${storyId}の既存コードギャップを分析

# 新機能要件
${storyContent}

# プロジェクトコンテキスト
## 技術スタック
${techSteering}

## プロジェクト構造
${structureSteering}

# 既存コードベース
分析対象: ${projectRoot}

# 分析観点

## 1. 既存パターン分析
以下を特定してください：
- [ ] 類似機能の実装パターン
- [ ] 認証・認可の既存実装
- [ ] データモデルの既存設計
- [ ] API設計の既存パターン
- [ ] エラーハンドリングの既存パターン
- [ ] テストの既存パターン

## 2. ギャップ検出
新機能と既存コードの差異を特定：
- [ ] 既存で実装済みの要素
- [ ] 部分的に実装済みの要素
- [ ] 完全に新規の要素
- [ ] 既存コードの変更が必要な箇所

## 3. 統合戦略
新機能を既存コードに統合する方法を提案：
- [ ] 統合すべきファイル・モジュール
- [ ] 新規作成が必要なファイル
- [ ] 既存コードの変更箇所
- [ ] リファクタリングが必要な箇所

## 4. 影響範囲分析
既存コードへの影響を評価：
- [ ] 影響を受ける機能
- [ ] 変更が必要なテスト
- [ ] データマイグレーションの必要性
- [ ] APIの破壊的変更の有無

## 5. リスク評価
統合時のリスクを評価：
- [ ] 互換性リスク（High/Medium/Low）
- [ ] データ整合性リスク
- [ ] パフォーマンスリスク
- [ ] セキュリティリスク

# 出力形式
以下のJSON形式で結果を返してください：

\`\`\`json
{
  "existing_patterns": {
    "authentication": "JWT with express-jwt middleware",
    "data_model": "Prisma ORM with PostgreSQL",
    "api_design": "RESTful with Express.js",
    "error_handling": "Centralized error middleware",
    "testing": "Jest + Supertest"
  },
  "gap_analysis": {
    "fully_implemented": [
      "User model",
      "Database schema for users"
    ],
    "partially_implemented": [
      "AuthService (basic structure exists, needs login method)"
    ],
    "missing": [
      "Login endpoint",
      "Session management",
      "Login UI component"
    ],
    "requires_modification": [
      "User model (add lastLoginAt field)",
      "AuthService (add password validation)"
    ]
  },
  "integration_strategy": {
    "extend_existing": [
      {
        "file": "backend/src/services/AuthService.ts",
        "action": "Add login() method",
        "reason": "Service architecture already established"
      }
    ],
    "create_new": [
      {
        "file": "backend/src/controllers/AuthController.ts",
        "reason": "No controller exists for auth endpoints"
      },
      {
        "file": "frontend/src/components/LoginForm.tsx",
        "reason": "New UI component needed"
      }
    ],
    "refactor": [
      {
        "file": "backend/src/models/User.ts",
        "action": "Add lastLoginAt, loginAttempts fields",
        "reason": "Support login tracking"
      }
    ]
  },
  "impact_analysis": {
    "affected_features": [
      "User registration (shares User model)",
      "Profile page (may need login state)"
    ],
    "breaking_changes": false,
    "data_migration_required": true,
    "migration_script": "Add lastLoginAt column to users table"
  },
  "risk_assessment": {
    "compatibility_risk": "Low",
    "data_integrity_risk": "Low",
    "performance_risk": "Low",
    "security_risk": "Medium (password handling needs review)",
    "overall_risk": "Medium",
    "mitigation": [
      "Review password hashing implementation",
      "Add rate limiting for login attempts",
      "Comprehensive testing of auth flow"
    ]
  },
  "recommendations": [
    "Follow existing JWT pattern for consistency",
    "Reuse existing error handling middleware",
    "Add migration script before deploying",
    "Update existing tests to include login scenarios"
  ],
  "summary": "既存のUser modelとAuthServiceを拡張する形で実装可能。大きな破壊的変更は不要だが、データマイグレーションとセキュリティレビューが必要。"
}
\`\`\`
  `
});
```

---

### Step 5: ギャップ分析レポートの作成

`.dgic/stories/story-XXX/gap-analysis.md` にレポートを保存：

```markdown
# Gap Analysis: Story 004 - ユーザーログイン

**分析日**: 2026-02-27  
**Story**: story-004-user-login  
**プロジェクト**: [プロジェクト名]  
**分析者**: Codex (Claude)

---

## 総合評価

**統合難易度**: 🟢 Low（既存パターンに沿って実装可能）  
**リスク**: 🟡 Medium（セキュリティ考慮が必要）

既存のUser modelとAuthServiceを拡張する形で実装できます。大きな破壊的変更は不要ですが、データマイグレーションとセキュリティレビューが必要です。

---

## 既存パターン分析

### 認証・認可
- **実装方式**: JWT with express-jwt middleware
- **ライブラリ**: `jsonwebtoken`, `express-jwt`
- **パターン**: 
  - トークン生成: AuthService
  - トークン検証: Express middleware

### データモデル
- **ORM**: Prisma
- **データベース**: PostgreSQL
- **既存モデル**: User（基本構造は存在）

### API設計
- **スタイル**: RESTful
- **フレームワーク**: Express.js
- **パターン**: Controller → Service → Repository

### エラーハンドリング
- **方式**: Centralized error middleware
- **ファイル**: `backend/src/middleware/errorHandler.ts`

### テスト
- **フレームワーク**: Jest + Supertest
- **パターン**: Unit tests + Integration tests

---

## ギャップ分析

### ✅ 既に実装済み

1. **User model**
   - ファイル: `backend/src/models/User.ts`
   - 状態: 基本フィールド（id, email, passwordHash）は存在

2. **Database schema**
   - ファイル: `prisma/schema.prisma`
   - 状態: users テーブルは存在

### 🟡 部分的に実装済み

3. **AuthService**
   - ファイル: `backend/src/services/AuthService.ts`
   - 状態: 基本構造は存在、login()メソッドが未実装
   - 必要な対応: login()メソッドの追加

### ❌ 未実装

4. **Login endpoint**
   - ファイル: `backend/src/controllers/AuthController.ts`
   - 状態: 未作成
   - 必要な対応: 新規作成

5. **Session management**
   - 状態: セッション管理機能がない
   - 必要な対応: Session modelまたはJWT refresh token実装

6. **Login UI**
   - ファイル: `frontend/src/components/LoginForm.tsx`
   - 状態: 未作成
   - 必要な対応: 新規作成

### 🔧 変更が必要

7. **User model（拡張）**
   - ファイル: `backend/src/models/User.ts`
   - 変更内容:
     - `lastLoginAt: Date` フィールド追加
     - `loginAttempts: number` フィールド追加（レート制限用）

8. **Database migration**
   - 必要な対応: マイグレーションスクリプト作成
   - SQL:
     ```sql
     ALTER TABLE users ADD COLUMN last_login_at TIMESTAMP;
     ALTER TABLE users ADD COLUMN login_attempts INTEGER DEFAULT 0;
     ```

---

## 統合戦略

### 既存ファイルを拡張

#### 1. AuthService.ts
- **アクション**: `login(email, password)` メソッド追加
- **理由**: Service層のアーキテクチャが既に確立
- **実装内容**:
  - パスワード検証（bcrypt）
  - JWTトークン生成
  - lastLoginAt更新

#### 2. User.ts
- **アクション**: フィールド追加
- **理由**: ログイン追跡に必要
- **実装内容**:
  - `lastLoginAt?: Date`
  - `loginAttempts: number`

### 新規作成

#### 3. AuthController.ts
- **理由**: 認証エンドポイント用のControllerが未存在
- **実装内容**:
  - `POST /api/auth/login` エンドポイント
  - リクエストバリデーション
  - エラーハンドリング

#### 4. LoginForm.tsx
- **理由**: ログインUI未実装
- **実装内容**:
  - メール・パスワード入力フォーム
  - バリデーション
  - API通信

### リファクタリング（オプション）

#### 5. エラーハンドリングの統一
- 既存のerrorHandlerミドルウェアを使用
- 認証エラーの標準化

---

## 影響範囲分析

### 影響を受ける機能

1. **User registration**
   - 影響度: Low
   - 理由: User modelを共有
   - 対応: 新フィールドはオプショナルなので影響なし

2. **Profile page**
   - 影響度: Low
   - 理由: lastLoginAtを表示する可能性
   - 対応: 必要に応じてUIを更新

### 破壊的変更

**なし** - 既存APIに変更なし、新規エンドポイントのみ追加

### データマイグレーション

**必要** - users テーブルに新フィールド追加

マイグレーション手順:
1. マイグレーションスクリプト作成
2. 開発環境でテスト
3. ステージング環境で検証
4. 本番環境へデプロイ

---

## リスク評価

### 互換性リスク: 🟢 Low
- 既存APIに変更なし
- 新規フィールドはオプショナル
- 既存機能への影響最小限

### データ整合性リスク: 🟢 Low
- マイグレーションは単純（フィールド追加のみ）
- 既存データへの影響なし

### パフォーマンスリスク: 🟢 Low
- 認証クエリは軽量
- インデックスは既に存在（email）

### セキュリティリスク: 🟡 Medium
- パスワード処理が含まれる
- レート制限の実装が必要
- CSRF対策が必要

**リスク軽減策**:
1. パスワードハッシュ化の実装レビュー
2. レート制限の追加（5回/分）
3. CSRF対策の実装
4. セキュリティテストの実施

### 総合リスク: 🟡 Medium

---

## 推奨事項

### 必須

1. **既存JWTパターンを踏襲**
   - 理由: 一貫性の維持
   - 対応: AuthServiceで同じライブラリ使用

2. **既存エラーハンドリングを再利用**
   - 理由: エラーレスポンスの統一
   - 対応: errorHandlerミドルウェアを使用

3. **マイグレーションスクリプト作成**
   - 理由: データ整合性の保証
   - 対応: デプロイ前に実行

### 推奨

4. **既存テストパターンを踏襲**
   - 理由: テストの一貫性
   - 対応: Jest + Supertestで実装

5. **レート制限の追加**
   - 理由: セキュリティ強化
   - 対応: express-rate-limit使用

6. **ログイン履歴の記録**
   - 理由: 監査ログ
   - 対応: lastLoginAtの活用

---

## 実装順序の推奨

### Phase 1: バックエンド（既存拡張）
1. User model拡張（lastLoginAt, loginAttempts追加）
2. マイグレーションスクリプト作成・実行
3. AuthService.login() 実装

### Phase 2: バックエンド（新規）
4. AuthController.ts 作成
5. POST /api/auth/login エンドポイント実装
6. レート制限ミドルウェア追加

### Phase 3: フロントエンド
7. LoginForm.tsx 作成
8. API通信実装

### Phase 4: テスト
9. ユニットテスト追加
10. 統合テスト追加
11. E2Eテスト追加

---

## まとめ

**統合難易度**: 🟢 Low  
**推奨アプローチ**: 既存パターンを拡張

既存のアーキテクチャが整っているため、スムーズに統合できます。ただし、セキュリティ面での注意が必要です。

**次のステップ**:
1. このギャップ分析を確認
2. /asta:design story-004 で詳細設計（既存パターンを考慮）
3. /asta:tasks story-004 でタスク分解
4. /asta:impl story-004 で実装開始

---

**分析完了**: 2026-02-27 10:00:00
```

---

### Step 6: 完了報告

```
✅ Story 004 のギャップ分析が完了しました

📄 ファイル:
  → .dgic/stories/story-004/gap-analysis.md

📊 分析結果:
  - 統合難易度: 🟢 Low
  - 総合リスク: 🟡 Medium
  - データマイグレーション: 必要

🔍 既存コード状況:
  ✅ 実装済み: 2項目（User model, DB schema）
  🟡 部分実装: 1項目（AuthService）
  ❌ 未実装: 3項目（Login endpoint, Session, UI）
  🔧 要変更: 2項目（User model拡張, Migration）

⚠️ リスク:
  - セキュリティリスク: Medium
  - 軽減策: レート制限、CSRF対策、セキュリティレビュー

💡 推奨アクション:
  1. 既存パターンを踏襲（JWTパターン継続）
  2. マイグレーションスクリプト作成
  3. /asta:design story-004（ギャップ分析を考慮）

ギャップ分析が完了しました！既存コードとの統合戦略が明確になりました。
```

---

## エラーハンドリング

### Storyが存在しない

```
❌ エラー: Story が見つかりません

.dgic/stories/story-004/story.md が存在しません。

まずStoryを作成してください：
  /asta:story "機能の説明"
```

### Steeringが存在しない

```
⚠️ 警告: Steering が見つかりません

既存パターン分析の精度が低下する可能性があります。

Steeringを作成することを推奨します:
  /asta:steering

Steeringなしで続行しますか？ [Y/n]
```

### プロジェクトルートが空

```
⚠️ 警告: プロジェクトが初期化されていません

既存コードが見つかりません。これは新規プロジェクト（Greenfield）ですか？

Brownfield開発の場合:
  - プロジェクトルートを確認してください
  - 既存コードが存在することを確認してください

Greenfieldの場合:
  - ギャップ分析は不要です
  - /asta:design story-004 から開始してください
```

---

## 使用シーン

### シーン1: 既存システムへのログイン機能追加

```bash
# Story作成
$ /asta:story "ユーザーがログインできる"
✅ Story 004 を作成しました

# ギャップ分析（Brownfield）
$ /asta:validate-gap story-004
📊 既存コードを分析中...
✅ ギャップ分析完了
  → 既存のUser modelを拡張可能
  → AuthServiceに login() 追加が必要

# 設計（ギャップ分析を考慮）
$ /asta:design story-004
✅ 設計完了（既存パターンに沿った設計）
```

### シーン2: 新規プロジェクト（Greenfield）

```bash
# Story作成
$ /asta:story "ユーザーがログインできる"
✅ Story 004 を作成しました

# ギャップ分析（スキップ可能）
$ /asta:validate-gap story-004
⚠️ 既存コードが見つかりません
→ 新規プロジェクト（Greenfield）の場合、ギャップ分析は不要です

# 設計（ゼロから設計）
$ /asta:design story-004
✅ 設計完了
```

---

## 重要な原則

### 1. 既存パターンの尊重
- 既存の設計・パターンを優先
- 一貫性の維持

### 2. リスク評価
- 破壊的変更の回避
- 互換性の保証

### 3. 段階的統合
- 小さく統合
- 既存機能への影響を最小化

### 4. テストの充実
- 既存テストへの影響確認
- 回帰テストの実施

---

## 関連ドキュメント

- [validate-design.md](../validate-design/skill.md) - 設計検証
- [validate-impl.md](../validate-impl/skill.md) - 実装検証
- [steering-integration.md](../../rules/steering-integration.md) - Steering統合

---

**Version:** 1.0.0  
**Last Updated:** 2026-02-27  
**Related:** cc-sdd validate-gap（Brownfield対応）
