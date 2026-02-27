# ASTA Multi-AI Orchestration ガイド

**3つのAIを使いこなす**

---

## 目次

1. [概要](#概要)
2. [AI役割分担](#ai役割分担)
3. [委譲パターン](#委譲パターン)
4. [実践例](#実践例)
5. [ベストプラクティス](#ベストプラクティス)

---

## 概要

ASTAは **Multi-AI Orchestration** により、各AIの強みを最大限に活用します。

### なぜ複数のAIを使うのか？

**単一AIの限界:**
- 調査は得意だが推論は苦手
- 推論は得意だが調査は苦手
- 統合判断と専門タスクの混在

**Multi-AIの利点:**
- 各AIの得意分野を活用
- 品質向上（専門家レビュー）
- 効率化（並列処理）

---

## AI役割分担

### 1. Claude (Orchestrator)

**役割**: 統合判断、ワークフロー実行、成果物管理

**得意なこと:**
- ワークフロー全体の統括
- ユーザーとの対話
- 成果物の作成・管理
- 他のAIへの委譲判断
- 結果の統合・報告

**使用シーン:**
- すべてのコマンド実行
- Story、Design、Tasks作成
- ユーザーとのコミュニケーション
- 最終的な意思決定

**例:**
```
📝 Story作成を開始します

Storyタイトルを教えてください:
> ユーザーログイン

As-Given匿When-Then形式で記述します...

✅ Story作成完了
→ .dgic/stories/story-004.md
```

---

### 2. Codex (Reasoner)

**役割**: 深い推論、設計判断、コードレビュー、デバッグ

**得意なこと:**
- アーキテクチャ設計の評価
- 複雑なロジックの実装
- コードレビュー
- デバッグ・根本原因分析
- セキュリティ・パフォーマンス評価

**使用シーン:**
- 設計のレビュー
- タスク実装（複雑な場合）
- コード品質チェック
- Story最終レビュー

**例:**
```
🔍 Codex: 設計をレビュー中...

レビュー観点:
  ✅ セキュリティ: bcrypt, JWT使用で適切
  ✅ パフォーマンス: N+1問題なし
  ⚠️ 改善提案: レートリミット追加を検討

総合評価: 承認
```

---

### 3. Gemini (Researcher)

**役割**: 調査、比較分析、リポジトリ検索、ベストプラクティス

**得意なこと:**
- 業界標準の調査
- 類似実装の検索
- 技術比較・分析
- ベストプラクティス収集
- GitHubリポジトリ検索

**使用シーン:**
- 技術スタック選定
- 設計前の調査
- Story重複チェック
- Decision調査

**例:**
```
🤖 Gemini: 並列調査を実行中...

調査1: ログイン機能のベストプラクティス
  → OWASP推奨、セキュリティ対策

調査2: 類似実装例
  → GitHub: 5,000+ stars repos

調査3: JWT vs Session比較
  → メリット・デメリット分析

調査完了（約2分）
```

---

## 委譲パターン

### Geminiへの委譲（4パターン）

#### Pattern 1: 技術スタック調査

**タイミング**: `/asta:init`

**委譲内容:**
```typescript
Task(
  subagent_type="general-purpose",
  prompt="Geminiに技術スタック選定を依頼:
  
  プロジェクト: タスク管理Webアプリ
  要件: 小規模チーム、3ヶ月開発
  
  推奨スタックを調査し、理由とともに返してください"
)
```

**期待される出力:**
```
推奨スタック:
  Frontend: React + TypeScript + Vite
  Backend: Node.js + Express + Prisma
  Database: PostgreSQL
  
理由:
  - React: コンポーネント再利用性高い
  - TypeScript: 型安全で保守性向上
  - Prisma: ORMで生産性高い
  - PostgreSQL: 信頼性・拡張性高い
```

---

#### Pattern 2: 設計前調査

**タイミング**: `/asta:design`

**委譲内容:**
```typescript
Task(
  subagent_type="general-purpose",
  prompt="Geminiに並列調査を依頼:
  
  Story: ユーザーログイン
  
  調査1: ログイン機能のベストプラクティス
  調査2: 類似実装例（GitHub検索）
  調査3: JWT vs Session比較
  調査4: セキュリティ対策（OWASP）
  
  各調査の結果を返してください"
)
```

**期待される出力:**
```
調査1: ベストプラクティス
  - bcrypt でパスワードハッシュ化
  - JWTトークン使用
  - HTTPSオンリー
  
調査2: 類似実装
  - passport.js (20k stars)
  - next-auth (15k stars)
  
調査3: JWT vs Session
  - JWT: ステートレス、スケーラブル
  - Session: サーバー負荷高い
  
調査4: OWASP推奨
  - レートリミット
  - アカウントロックアウト
  - 2FA推奨
```

---

#### Pattern 3: Story重複チェック

**タイミング**: `/asta:story`

**委譲内容:**
```typescript
Task(
  subagent_type="general-purpose",
  prompt="Geminiに重複チェックを依頼:
  
  新規Story:
    タイトル: ユーザーログイン
    As-Given-When-Then: [...]
  
  既存Stories:
    - Story 001: プロジェクトセットアップ
    - Story 002: データベーススキーマ
    - Story 003: ユーザー登録
  
  重複や類似度を返してください"
)
```

**期待される出力:**
```
重複チェック結果:

類似Story:
  - Story 003: ユーザー登録 (類似度: 40%)
    → 認証フローは異なる、重複なし
  
結論: 重複なし、続行可能
```

---

#### Pattern 4: Decision調査

**タイミング**: `/asta:decision`

**委譲内容:**
```typescript
Task(
  subagent_type="general-purpose",
  prompt="Geminiに業界標準を調査:
  
  質問: JWT有効期限を何時間にすべきか
  
  調査観点:
  - 業界標準
  - セキュリティベストプラクティス
  - ユーザビリティとのバランス
  - 類似サービスの事例
  
  選択肢を3-5個提案してください"
)
```

**期待される出力:**
```
調査結果:

業界標準:
  - 短期: 15分〜1時間（高セキュリティ）
  - 標準: 1〜24時間（一般的）
  - 長期: 7日〜30日（利便性重視）
  
選択肢:
  Option 1: 1時間 (推奨)
  Option 2: 24時間
  Option 3: 15分（高セキュリティ）
  
類似サービス:
  - GitHub: 1時間
  - Stripe: 1時間
  - Google: 1時間
```

---

### Codexへの委譲（4パターン）

#### Pattern 1: 設計レビュー

**タイミング**: `/asta:design`

**委譲内容:**
```typescript
Task(
  subagent_type="advanced-reasoning",
  prompt="Codexに設計レビューを依頼:
  
  Story: ユーザーログイン
  設計: [design.mdの内容]
  
  レビュー観点:
  - アーキテクチャの妥当性
  - セキュリティ
  - パフォーマンス
  - 保守性
  - テスト容易性
  
  改善提案があれば返してください"
)
```

**期待される出力:**
```
設計レビュー結果:

✅ 良い点:
  - 3層アーキテクチャで責務分離
  - bcrypt, JWT使用で セキュリティ適切
  - テスト戦略明確
  
⚠️ 改善提案:
  1. レートリミット追加
     → brute force攻撃対策
     
  2. JWT有効期限の監視
     → 異常なリフレッシュを検知
     
  3. パスワード強度チェック
     → 最小8文字、記号必須等
  
総合評価: 承認（改善提案は任意）
```

---

#### Pattern 2: 実装支援

**タイミング**: `/asta:impl`（複雑なタスク）

**委譲内容:**
```typescript
Task(
  subagent_type="advanced-reasoning",
  prompt="Codexに実装を依頼:
  
  タスク: AuthService実装
  
  要件:
  - login(email, password) メソッド
  - UserRepository使用
  - bcryptでパスワード検証
  - JWT生成
  
  テスト: AuthService.test.ts が成功するよう実装
  
  コードを返してください"
)
```

**期待される出力:**
```typescript
// AuthService.ts
import bcrypt from 'bcrypt';
import jwt from 'jsonwebtoken';

export class AuthService {
  constructor(private userRepo: UserRepository) {}
  
  async login(email: string, password: string) {
    const user = await this.userRepo.findByEmail(email);
    if (!user) {
      throw new Error('User not found');
    }
    
    const isValid = await bcrypt.compare(password, user.passwordHash);
    if (!isValid) {
      throw new Error('Invalid password');
    }
    
    const token = jwt.sign(
      { userId: user.id },
      process.env.JWT_SECRET!,
      { expiresIn: '1h' }
    );
    
    return { token, user };
  }
}
```

---

#### Pattern 3: タスクレビュー

**タイミング**: `/asta:impl`（各タスク完了後）

**委譲内容:**
```typescript
Task(
  subagent_type="advanced-reasoning",
  prompt="Codexにタスクレビューを依頼:
  
  タスク: Task 3 - AuthService実装
  
  実装コード: [コード]
  テスト結果: 4 tests passed
  
  レビュー観点:
  - コード品質（可読性、保守性）
  - テストカバレッジ
  - エラーハンドリング
  - セキュリティ
  
  改善提案があれば返してください"
)
```

**期待される出力:**
```
タスクレビュー結果:

✅ 良い点:
  - テストカバレッジ 100%
  - エラーハンドリング適切
  - bcrypt使用で安全
  
⚠️ 改善提案:
  - JWT有効期限を環境変数化
  - パスワード強度チェック追加を検討
  
承認: タスク完了
```

---

#### Pattern 4: Story最終レビュー

**タイミング**: `/asta:review`

**委譲内容:**
```typescript
Task(
  subagent_type="advanced-reasoning",
  prompt="Codexに最終レビューを依頼:
  
  Story: ユーザーログイン
  
  成果物:
  - 実装コード: 15ファイル
  - テスト: 36 tests passed
  - カバレッジ: 87%
  
  レビュー観点:
  - 受け入れ条件を満たすか
  - コード品質
  - セキュリティ
  - リリース可能か
  
  最終判定を返してください"
)
```

**期待される出力:**
```
Story最終レビュー:

✅ 受け入れ条件:
  - すべてクリア (4/4)
  
✅ コード品質:
  - Linting: 0 errors
  - Type Check: 0 errors
  - カバレッジ: 87% (目標80%超)
  
✅ セキュリティ:
  - bcrypt, JWT使用
  - HTTPS強制
  - レートリミット実装済み
  
💡 次回への学習:
  - セキュリティ要件を設計時に明確化
  
最終判定: リリース可能 ✅
```

---

## 実践例

### 例1: `/asta:design story-004` の内部フロー

```
1. Claude: Story読み込み
   → "ユーザーログイン機能の設計を開始"
   
2. Claude → Gemini: 並列調査依頼
   🤖 Gemini:
     - ベストプラクティス調査
     - 類似実装検索
     - JWT vs Session比較
     - セキュリティ対策調査
   → 調査結果を返す（約2分）
   
3. Claude: 設計作成
   - アーキテクチャ設計
   - データモデル設計
   - API設計
   - UI設計
   - テスト戦略
   → design.md のドラフト作成
   
4. Claude → Codex: 設計レビュー依頼
   🔍 Codex:
     - アーキテクチャ妥当性確認
     - セキュリティ評価
     - パフォーマンス評価
     - 改善提案
   → レビュー結果を返す
   
5. Claude: レビュー結果を統合
   - 改善提案を反映（ユーザー確認後）
   - 最終版を .dgic/designs/ に保存
   
6. Claude: ユーザーに報告
   "設計完了。Codexレビュー済み。"
```

---

### 例2: `/asta:impl story-004` の内部フロー

```
Task 3: AuthService実装

1. Claude: タスク開始
   → "Task 3を実行します"
   
2. Claude: Red フェーズ（テスト作成）
   - テストケースを実装
   - 失敗することを確認
   
3. Claude → Codex: 実装依頼（複雑な場合）
   🔍 Codex:
     - AuthService.ts実装
     - テストが通ることを確認
   → コードを返す
   
4. Claude: Green フェーズ（テスト成功確認）
   - テスト実行
   - すべて成功
   
5. Claude: Refactor フェーズ
   - コードをクリーンに
   - テスト再実行
   
6. Claude → Codex: タスクレビュー依頼
   🔍 Codex:
     - コード品質評価
     - 改善提案
   → レビュー結果を返す
   
7. Claude: タスク完了マーク
   - tasks.md更新
   - ユーザーに報告
   "Task 3完了。次のタスクへ。"
```

---

## ベストプラクティス

### 1. 適材適所で委譲

✅ **DO:**
- 調査 → Gemini
- 推論・レビュー → Codex
- 統合・判断 → Claude

❌ **DON'T:**
- すべてClaude単独
- AIの得意分野を無視

### 2. コンテキストを明確に

✅ **DO:**
```typescript
Task(
  prompt="Geminiに調査依頼:
  
  プロジェクト: タスク管理アプリ
  要件: 小規模チーム向け
  
  推奨技術スタックを調査"
)
```

❌ **DON'T:**
```typescript
Task(
  prompt="技術スタック教えて"
)
```

### 3. 並列化で効率化

✅ **DO:**
```typescript
// Geminiに4つの調査を並列実行
調査1: ベストプラクティス
調査2: 類似実装
調査3: 技術比較
調査4: セキュリティ

// 約2分で完了
```

❌ **DON'T:**
```typescript
// 逐次実行
調査1を待つ → 調査2を待つ → ...

// 約8分かかる
```

### 4. レビューを活用

✅ **DO:**
- 設計後 → Codexレビュー
- タスク完了後 → Codexレビュー
- Story完了後 → Codex最終レビュー

❌ **DON'T:**
- レビューなし
- 自己完結

---

## トラブルシューティング

### Q: Codex/Geminiに委譲されない

**A:** `.codex/AGENTS.md` と `.gemini/GEMINI.md` が存在するか確認。

### Q: Gemini調査が遅い

**A:** 並列調査を使用。複数の調査を同時実行。

### Q: Codexレビューが厳しすぎる

**A:** 改善提案は任意。重要なもののみ反映。

---

## まとめ

| 場面 | Claude | Codex | Gemini |
|------|--------|-------|--------|
| ワークフロー制御 | ✅ | - | - |
| 調査・比較 | - | - | ✅ |
| 設計レビュー | - | ✅ | - |
| 実装支援 | △ | ✅ | - |
| コードレビュー | - | ✅ | - |
| 統合・報告 | ✅ | - | - |

**Multi-AI Orchestrationにより、品質と効率を両立します。**

---

次は [FAQ.md](FAQ.md) でよくある質問を確認してください。
