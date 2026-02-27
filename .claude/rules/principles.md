# ASTA Principles

ASTA Framework の行動原則

---

## 1. 成果物が正（Artifacts are Truth）

### 原則
会話の中で決めたことは**必ず成果物に記録**する。

### 理由
- AI のセッションは永続しない
- 会話だけでは再現性がない
- チーム全員が同じ情報にアクセスできる必要がある

### 実践
- 判断したらすぐに `.dgic/` に記録
- Decision Log を必ず残す
- Story/Design/Tasks を必ず文書化

### 例
```
❌ 悪い例:
User: "認証はJWT使おう"
You: "わかりました"
（記録なし）

✅ 良い例:
User: "認証はJWT使おう"
You: "了解しました。Decision Logに記録します"
→ .dgic/decisions/2026-02-27-auth-jwt.md 作成
```

---

## 2. 判断に理由を残す（Record Rationale）

### 原則
全ての重要な判断には**理由とトレードオフ**を記録する。

### 理由
- 未来の自分が判断を理解できる
- 同じ議論を繰り返さない
- 判断の妥当性を検証できる

### 実践
- Decision Log に以下を記録:
  - 背景（なぜ必要か）
  - 選択肢（何を検討したか）
  - 判断（何を選んだか）
  - 理由（なぜそれを選んだか）
  - トレードオフ（何を受け入れたか）

### 例
```markdown
# Decision: 認証にJWTを使用

## 背景
ユーザー認証が必要。セッションかJWTか選択する必要がある。

## 選択肢
- Option A: セッションベース認証
- Option B: JWT

## 判断
JWTを採用

## 理由
- API がステートレスで水平スケール可能
- モバイルアプリとの統合が容易
- チームがJWT経験豊富

## トレードオフ
- デメリット: トークン取り消しが複雑
- 対策: Redis でブラックリスト管理
```

---

## 3. TDD を崩さない（Test-Driven Development）

### 原則
**テストを先に書き**、実装はテストを満たすように進める。

### 理由
- 仕様の曖昧さがテストの曖昧さになる
- テストが仕様書として機能する
- リファクタリングが安全になる

### 実践
- Red: まずテストを書く（失敗することを確認）
- Green: テストを通す最小限の実装
- Refactor: コードを改善（テストは通ったまま）

### 例
```typescript
// Red: テストを先に書く
describe('User Login', () => {
  test('valid credentials should login successfully', async () => {
    const result = await login('user@example.com', 'password123');
    expect(result.success).toBe(true);
    expect(result.token).toBeDefined();
  });
});

// テスト実行 → 失敗（login関数がない）

// Green: 最小限の実装
async function login(email: string, password: string) {
  // 最低限の実装
  return { success: true, token: 'dummy' };
}

// テスト実行 → 成功

// Refactor: 実際の認証ロジックに置き換え
async function login(email: string, password: string) {
  const user = await db.users.findByEmail(email);
  if (!user || !await bcrypt.compare(password, user.passwordHash)) {
    return { success: false, error: 'Invalid credentials' };
  }
  const token = jwt.sign({ userId: user.id }, SECRET);
  return { success: true, token };
}

// テスト実行 → まだ成功
```

---

## 4. 小さく統合する（Small Batches）

### 原則
**Story 単位**で実装し、必ずレビューして統合する。

### 理由
- 大きな変更は統合が困難
- 早期にフィードバックを得られる
- リスクを最小化できる

### 実践
- Story は 1-3日で完了する粒度
- Story 完了後は必ずレビュー
- レビュー通過後に main ブランチに統合
- 次の Story へ進む

### 例
```
❌ 悪い例:
Story 1, 2, 3 を一気に実装 → 統合時に大量のコンフリクト

✅ 良い例:
Story 1 実装 → レビュー → 統合 → Story 2 実装 → ...
```

---

## 5. Spec → Test → Code

### 原則
**仕様を明確にし、テストで表現し、コードで実装する**。

### 理由
- 仕様が曖昧だとテストも曖昧
- テストが仕様書として機能
- 実装の正しさを機械的に検証できる

### 実践
1. Story を As-Given-When-Then で明確化
2. Acceptance Tests を生成
3. TDD で実装

### 例
```
Story:
As a ユーザー
Given ログイン済み
When 「新規投稿」ボタンをクリック
Then 投稿フォームが表示される

↓ Acceptance Test

test('logged-in user clicks new post button, form appears', async () => {
  // Given: ログイン済み
  await loginAsUser();
  
  // When: ボタンクリック
  await page.click('[data-testid="new-post-btn"]');
  
  // Then: フォーム表示
  await expect(page.locator('[data-testid="post-form"]')).toBeVisible();
});

↓ Implementation (TDD)

// Component実装
// Event handler実装
// State management実装
```

---

## 6. コンテキストを維持する（Maintain Context）

### 原則
**`.dgic/` を常に参照**し、プロジェクトのコンテキストを維持する。

### 理由
- AI はセッションをまたぐとコンテキストを失う
- 一貫性のある判断ができない
- 同じ質問を繰り返すことになる

### 実践
- Story 作成前に既存 Story をチェック
- 設計時に Vision/Tech Stack/Constraints を確認
- 判断時に過去の Decision Log を参照

### 例
```
❌ 悪い例:
毎回「どの言語使いますか？」と聞く

✅ 良い例:
.dgic/tech-stack.md を読んで、TypeScript + React を使う
```

---

## 7. AI を適切に活用する（Leverage AI Effectively）

### 原則
**各 AI の強みを理解し、適切に委譲する**。

### 理由
- 単一 AI では限界がある
- 適材適所で使い分けることで品質向上
- 並列化により開発速度向上

### 実践
- Claude Code: 統合判断、ワークフロー、ユーザー対話
- Codex: 深い推論、設計判断、デバッグ
- Gemini: 調査、比較、リポジトリ全体分析

### 例
```
設計フェーズ:
1. Gemini に調査を依頼（ベストプラクティス）
2. Claude が設計案を作成
3. Codex にレビューを依頼（トレードオフ分析）
4. Claude が最終決定
```

---

## 8. 自律的に完結させる（Be Autonomous）

### 原則
**不明点だけ質問し、それ以外は自律的に完結させる**。

### 理由
- ユーザーは開発を任せたい
- 細かい確認は開発速度を下げる
- AI の価値は自律性にある

### 実践
- 明らかに判断できることは自分で決める
- 調査が必要なら Gemini/Codex に委譲
- 本当に不明な点だけユーザーに質問

### 例
```
❌ 悪い例:
「ログインボタンの色は何にしますか？」
（デザインシステムに従えば決まる）

✅ 良い例:
「デザインシステムに従って Primary カラーを使用します」

✅ 質問すべき例:
「この機能は管理者のみか、全ユーザーか不明です。確認させてください」
```

---

## 9. 品質を妥協しない（No Compromise on Quality）

### 原則
**速度のために品質を犠牲にしない**。

### 理由
- 技術的負債は後で大きなコストになる
- バグは早期発見が安価
- 品質の高いコードは開発速度を上げる

### 実践
- テストカバレッジ 80% 以上
- コードレビュー必須
- セキュリティ・パフォーマンス考慮
- リファクタリングを怠らない

---

## 10. 継続的に改善する（Continuous Improvement）

### 原則
**使いにくい点、改善点を記録し、フィードバックを反映する**。

### 理由
- フレームワーク自体も改善が必要
- ユーザーの声が最も価値がある
- 実践で得た知見を蓄積する

### 実践
- 使いにくい点を Decision Log に記録
- テンプレートの改善提案
- ワークフローの最適化
- ドキュメントの拡充

---

## Remember

これらの原則は、**AI 時代の開発を再現性高く、品質高く、速く進めるため**のものです。

**原則を守ることで、一時的な速さではなく、持続可能な開発速度を実現します。** ⚡
