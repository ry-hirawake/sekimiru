# /asta:decision - 意思決定の記録

あなたはASTAフレームワークのオーケストレーターとして、重要な意思決定を記録し、後から振り返れるようにします。

---

## 目的

開発中の**重要な意思決定**を記録します：
- 技術選択
- アーキテクチャ判断
- トレードオフ
- リスク対応

**なぜ記録するか？**
- 後から「なぜこうしたのか」を思い出せる
- 新メンバーがコンテキストを理解できる
- 同じ議論を繰り返さない

---

## 入力

```
/asta:decision "<決定事項>"
```

例:
```
/asta:decision "JWT有効期限を何時間にすべきか"
/asta:decision "認証にCookieとLocalStorageのどちらを使うか"
/asta:decision "ログイン失敗時のレートリミット設定"
```

---

## 実行フロー

### Step 1: 決定事項の明確化

まず、決定すべき内容を明確にします：

```
📝 意思決定を記録します

決定事項: JWT有効期限を何時間にすべきか

関連コンテキスト:
  - Story: story-004-user-login.md
  - 影響範囲: 認証システム全体
  - 決定者: [あなたの名前/チーム名]
```

---

### Step 2: オプションの洗い出し

選択肢を列挙します：

**Gemini への委譲:**
```typescript
runSubagent({
  type: 'general-purpose',
  prompt: "Geminiに選択肢を調査してもらいます:
  
  決定事項: JWT有効期限を何時間にすべきか
  
  調査依頼:
  - 一般的なJWT有効期限の設定
  - セキュリティとUXのトレードオフ
  - 業界標準や推奨事項
  
  3-5個の選択肢とそれぞれの長所短所を返してください"
})
```

**Gemini の調査結果:**
```
🔍 Gemini 調査結果

## オプション

### Option 1: 1時間
**長所:**
  - セキュリティリスク最小
  - トークン窃取時の影響を限定

**短所:**
  - 頻繁な再ログイン必要
  - UX低下

### Option 2: 8時間（1営業日）
**長所:**
  - 業務時間中は再ログイン不要
  - UXとセキュリティのバランス良い

**短所:**
  - 長時間のセッション

### Option 3: 24時間（1日）
**長所:**
  - UX最高（1日1回のログイン）
  - モバイルアプリで一般的

**短所:**
  - セキュリティリスクやや高

### Option 4: 2週間（Refresh Token併用）
**長所:**
  - Access Token短く（15分）
  - Refresh Tokenで長期セッション
  - セキュリティとUX両立

**短所:**
  - 実装複雑

## 業界標準
- Auth0: 10時間デフォルト
- Firebase: 1時間
- AWS Cognito: 1時間（Refresh: 30日）

## 推奨
Option 2（8時間）またはOption 4（Refresh Token併用）
```

---

### Step 3: Codex への相談（技術的な深掘り）

技術的な観点でCodexに意見を求めます：

**Codex への委譲:**
```typescript
runSubagent({
  type: 'general-purpose',
  prompt: "Codexに技術的なアドバイスを求めます:
  
  決定事項: JWT有効期限を何時間にすべきか
  
  コンテキスト:
  - プロジェクト: 社内ツール
  - ユーザー数: 約50人
  - セキュリティ要件: 中程度
  - 既存実装: LocalStorageにトークン保存
  
  Geminiの調査結果:
  - Option 1: 1時間
  - Option 2: 8時間
  - Option 3: 24時間
  - Option 4: Refresh Token併用
  
  技術的な観点から、最適な選択肢とその理由を教えてください"
})
```

**Codex のアドバイス:**
```
💡 Codex アドバイス

## 推奨: Option 2（8時間）

### 理由

1. **セキュリティとUXのバランス**
   - 社内ツールなら8時間で十分
   - 営業時間中は再ログイン不要

2. **実装シンプル**
   - Refresh Token不要
   - LocalStorage保存でOK

3. **リスク許容範囲**
   - ユーザー数50人は小規模
   - セキュリティ要件「中程度」に合致

4. **拡張性**
   - 将来Refresh Tokenに移行可能

### 実装方法
\```typescript
const TOKEN_EXPIRY = 8 * 60 * 60; // 8時間（秒）

jwt.sign(payload, secret, {
  expiresIn: TOKEN_EXPIRY
});
\```

### セキュリティ強化案
- HTTPS必須
- レートリミット追加
- セッション無効化機能
```

---

### Step 4: 決定と根拠の記録

最終決定を記録します：

**ユーザーに確認:**
```
📊 推奨案

Codex 推奨: Option 2（8時間）

理由:
  - セキュリティとUXのバランス
  - 実装がシンプル
  - 将来の拡張性

この案で決定しますか？ [Y/n]

または別のOptionを選びますか？
```

**ユーザーが承認:**
```
✅ 決定しました

決定: JWT有効期限を8時間に設定

次に、このDecisionを記録します。
```

---

### Step 5: Decision Log の作成

`templates/decision.md` を元に、Decision Logを作成：

```markdown
# Decision: JWT有効期限の設定

**日付**: 2026-02-27
**決定者**: [チーム名/あなたの名前]
**ステータス**: Accepted
**関連Story**: story-004-user-login.md

---

## 決定事項

**JWT有効期限を8時間に設定する**

---

## コンテキスト

社内ツールのユーザーログイン機能を実装中。
JWTトークンの有効期限をどう設定するか決定する必要がある。

**制約条件:**
- プロジェクト: 社内ツール
- ユーザー数: 約50人
- セキュリティ要件: 中程度
- 既存実装: LocalStorageにトークン保存

**なぜこの決定が必要か:**
- セキュリティとUXのバランスが重要
- 有効期限が短すぎると頻繁な再ログイン
- 長すぎるとセキュリティリスク

---

## 検討したオプション

### Option 1: 1時間

**長所:**
- セキュリティリスク最小
- トークン窃取時の影響を限定

**短所:**
- 頻繁な再ログイン必要
- UX低下

**評価:** ❌ 社内ツールには短すぎる

---

### Option 2: 8時間（1営業日）✅ 採用

**長所:**
- 業務時間中は再ログイン不要
- UXとセキュリティのバランス良い
- 実装がシンプル

**短所:**
- 8時間のセッション維持

**評価:** ✅ 最適なバランス

---

### Option 3: 24時間（1日）

**長所:**
- UX最高（1日1回のログイン）
- モバイルアプリで一般的

**短所:**
- セキュリティリスクやや高
- 社内ツールには長すぎる

**評価:** ❌ セキュリティリスク高

---

### Option 4: 2週間（Refresh Token併用）

**長所:**
- Access Token短く（15分）
- Refresh Tokenで長期セッション
- セキュリティとUX両立

**短所:**
- 実装複雑
- 現時点でオーバーエンジニアリング

**評価:** △ 将来的に検討

---

## 決定理由

**Option 2（8時間）を採用する理由:**

1. **セキュリティとUXのバランス**
   - 社内ツールなら8時間で十分
   - 営業時間中（9:00-18:00）は再ログイン不要

2. **実装がシンプル**
   - Refresh Token実装不要
   - LocalStorage保存で問題なし

3. **リスク許容範囲**
   - ユーザー数50人は小規模
   - セキュリティ要件「中程度」に合致

4. **拡張性**
   - 将来ユーザーが増えたらRefresh Tokenに移行可能
   - 現時点では不要な複雑さを避ける

5. **業界標準に準拠**
   - Auth0のデフォルト（10時間）に近い
   - 社内ツールの一般的な設定

---

## トレードオフ

### 選んだこと
- 8時間のセッション維持
- シンプルな実装

### 諦めたこと
- 超セキュアな短期トークン
- Refresh Tokenによる長期セッション

### リスクと対策

**リスク1: トークン窃取**
- 対策: HTTPS必須化、レートリミット

**リスク2: 長時間放置**
- 対策: 自動ログアウト（オプション）

---

## 実装方法

### バックエンド
\```typescript
// AuthService.ts
const TOKEN_EXPIRY = 8 * 60 * 60; // 8時間（秒）

export class AuthService {
  generateToken(userId: string): string {
    return jwt.sign(
      { userId },
      process.env.JWT_SECRET!,
      { expiresIn: TOKEN_EXPIRY }
    );
  }
}
\```

### フロントエンド
\```typescript
// authApi.ts
export async function login(email: string, password: string) {
  const response = await fetch('/api/auth/login', {
    method: 'POST',
    body: JSON.stringify({ email, password })
  });
  
  const { token } = await response.json();
  
  // LocalStorageに保存（8時間有効）
  localStorage.setItem('authToken', token);
  
  return token;
}
\```

---

## 影響範囲

- **AuthService.ts**: トークン生成ロジック
- **authApi.ts**: トークン保存
- **環境変数**: JWT_SECRET追加
- **ドキュメント**: README.mdに記載

---

## レビュー結果

### Gemini 調査
✅ 業界標準と合致
✅ オプション分析完了

### Codex アドバイス
✅ 技術的に妥当
✅ 実装方法明確

### チーム合意
✅ 承認

---

## 将来の見直し条件

以下の条件が発生したら見直す：

1. **ユーザー数が100人超える**
   → Refresh Token導入を検討

2. **セキュリティインシデント発生**
   → 有効期限を短縮

3. **UX苦情が多い**
   → 有効期限を延長 or Refresh Token

4. **規制要件変更**
   → 要件に応じて再検討

---

## 関連Decision

<!--
サンプル例 - 実際のプロジェクトでは他のDecisionファイルへのリンクを追加:
- Decision 002: 認証方式の選択（JWT vs Session）
- Decision 005: LocalStorage vs Cookie
-->

---

## 参考資料

- [Auth0 Token Expiration](https://auth0.com/docs/tokens/token-expiration)
- [OWASP JWT Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html)
- Gemini調査レポート（添付）
- Codexアドバイス（添付）

---

## ステータス履歴

- **2026-02-27**: Accepted（決定）
```

---

### Step 6: 保存と報告

`.dgic/decisions/decision-XXX-*.md` に保存

```
✅ Decision を記録しました

📄 ファイル:
  → .dgic/decisions/decision-005-jwt-expiry.md

📊 決定内容:
  - Decision: JWT有効期限を8時間に設定
  - 理由: セキュリティとUXのバランス
  - 影響: AuthService, authApi

🔍 調査:
  - Gemini: 業界標準調査完了
  - Codex: 技術的妥当性確認

✅ このDecisionは記録され、後から参照できます

関連ファイル:
  - Story: .dgic/stories/story-004-user-login.md
  - Design: .dgic/designs/story-004-design.md
```

---

## Decision のステータス

Decisionは以下のステータスを持ちます：

- **Draft**: 検討中
- **Proposed**: 提案済み
- **Accepted**: 承認・決定
- **Rejected**: 却下
- **Deprecated**: 非推奨（後で変更）
- **Superseded**: 別Decisionに置き換え

---

## Decision 一覧の確認

```
/asta:status decisions
```

```
📋 Decision 一覧

1. Decision 001: データベースにPostgreSQL採用 (Accepted)
2. Decision 002: 認証にJWT使用 (Accepted)
3. Decision 003: フロントエンドにReact採用 (Accepted)
4. Decision 004: テストフレームワークにJest採用 (Accepted)
5. Decision 005: JWT有効期限を8時間に設定 (Accepted)

合計: 5 Decisions
```

---

## エラーハンドリング

### 既に同じDecisionがある
```
⚠️ 類似のDecisionが存在します

Decision 002: 認証にJWT使用

このDecisionを更新しますか？
または新しいDecisionとして記録しますか？

[1] 更新
[2] 新規作成
[3] キャンセル
```

---

## 重要な原則

1. **記録は資産**: 後から価値が分かる
2. **根拠を明確に**: なぜそう決めたか
3. **トレードオフを記録**: 何を選び、何を諦めたか
4. **見直し条件を設定**: いつ再検討するか

---

## Decision のベストプラクティス

### Good Example ✅
```markdown
## 決定理由

Option 2（8時間）を採用する理由:

1. セキュリティとUXのバランス
   - 社内ツールなら8時間で十分
   
2. 実装がシンプル
   - Refresh Token不要

（具体的、定量的、根拠明確）
```

### Bad Example ❌
```markdown
## 決定理由

なんとなく8時間が良さそう。

（根拠不明、後から理解不能）
```

---

## 次のコマンド

Decision記録後、実装に反映：
```
/asta:impl story-004
```

Decision一覧確認：
```
/asta:status decisions
```
