# Design Principles

**目的**: 設計ドキュメント生成時の原則・ガイドラインを定義

---

## 設計の目的

設計ドキュメントは以下を明確にする:

1. **WHAT to build** (何を作るか) - Requirements から
2. **HOW to build** (どう作るか) - Architecture, Components, APIs
3. **WHY these choices** (なぜその選択か) - Trade-offs, Alternatives

設計は**実装の青写真**であり、**コミュニケーションツール**である。

---

## 原則1: 完全性 (Completeness)

### 全ての要件をカバー

**必須**:
- Story内の全ての受け入れ条件が設計に反映されている
- 抜け漏れがない（チェックリスト確認）

**方法**:
```
Requirements:
1. ユーザーはログインできる
2. ログイン失敗時はエラーメッセージを表示
3. 2FA対応

Design:
- Component: LoginForm (要件1)
- Error handling (要件2)
- 2FA flow (要件3)
✅ 全て対応
```

### データフローの完全性

**必須**:
- データの入口から出口まで追跡可能
- 状態遷移が明確
- エラーケースも含む

---

## 原則2: 明確性 (Clarity)

### 曖昧さを排除

**❌ 悪い例**:
```
- ユーザー情報を取得する
- データを処理する
- 結果を表示する
```

**✅ 良い例**:
```
- API `GET /api/users/:id` を呼び出し
- Response `{ id, name, email }` を User型にパース
- UserProfile コンポーネントに渡して表示
```

### インターフェースの明示

**必須**:
- 全てのコンポーネント・関数にインターフェースを定義
- 型定義を記載（TypeScript想定）
- 引数・戻り値を明記

**例**:
```typescript
interface UserProfileProps {
  userId: string;
  onEditClick?: () => void;
}

function UserProfile(props: UserProfileProps): JSX.Element {
  // ...
}
```

---

## 原則3: 実装可能性 (Implementability)

### テスト駆動を前提

**必須**:
- 各コンポーネント・関数がテスト可能
- モック・スタブの境界が明確
- テストケースのヒントを記載

### 段階的実装を考慮

**必須**:
- 大きな機能は段階的に実装可能な単位に分割
- 各段階で動作確認できる
- MVP（Minimum Viable Product）を明示

**例**:
```
Phase 1 (MVP):
- ログイン画面（email + password）
- JWT認証

Phase 2:
- 2FA機能追加
- Remember me

Phase 3:
- ソーシャルログイン
```

---

## 原則4: トレードオフの明示 (Trade-off Visibility)

### 技術選択の理由

**必須**:
- なぜそのライブラリを選んだか
- 他の選択肢と比較
- 長所・短所を明記

**例**:
```
選択: Socket.io

理由:
- フォールバック機能（古いブラウザ対応）✅
- Room機能（チャット実装に最適）✅
- バンドルサイズ: 30KB（やや大きい）⚠️

代替案:
- native WebSocket: 軽量だがフォールバックなし
- SockJS: 型定義が不完全
```

### パフォーマンス vs メンテナンス性

**必須**:
- トレードオフを明示
- プロジェクトの優先順位に従う

Steering `tech.md` の原則を参照:
```
優先順位: メンテナンス性 > パフォーマンス
→ 読みやすいコードを優先
```

---

## 原則5: ビジュアルコミュニケーション (Visual Communication)

### 図を活用

**推奨**:
- アーキテクチャ図（Mermaid記法）
- データフロー図
- 状態遷移図

**例**:
```mermaid
graph LR
  A[Client] -->|HTTP POST| B[API Gateway]
  B --> C[Auth Service]
  C --> D[Database]
  D --> C
  C --> B
  B --> A
```

### コードサンプル

**推奨**:
- 主要なインターフェース・型定義
- 複雑なロジックの疑似コード
- APIリクエスト・レスポンスのサンプル

---

## 原則6: Steeringとの整合性 (Consistency with Steering)

### Steering参照は必須

**必須**:
- `.dgic/steering/tech.md` の技術スタックに従う
- `.dgic/steering/structure.md` のディレクトリ構成に従う
- 既存パターンを壊さない

**方法**:
```
設計時に以下を確認:
1. Steeringを読み込み
2. 新規コンポーネントの配置先を決定
3. 命名規則に従う
4. 既存の類似実装を参照
```

### 新パターンの提案

**許可**:
- より良いパターンがあれば提案可能
- Steeringとの差異を明記
- Steering更新を提案

**例**:
```
💡 提案: Feature-based 構成を導入

理由:
- 機能ごとに独立したモジュール
- テスト・メンテナンスが容易

Steering更新:
- structure.md に新パターンを追記
```

---

## 原則7: セキュリティファースト (Security First)

### セキュリティを設計段階で考慮

**必須**:
- 認証・認可の設計
- 機密データの扱い
- インプットバリデーション
- エラーメッセージ（情報漏洩防止）

**チェックリスト**:
- [ ] 認証は必要か？（JWT, Session, OAuth）
- [ ] 認可は必要か？（Role-based, Permission-based）
- [ ] 機密データは暗号化されるか？
- [ ] SQLインジェクション対策は？
- [ ] XSS対策は？
- [ ] CSRF対策は？

---

## 原則8: エラーハンドリング (Error Handling)

### 正常系だけでなく異常系も設計

**必須**:
- 予想されるエラーケースをリストアップ
- エラーハンドリングの方法を明記
- ユーザーへのフィードバック方法

**例**:
```
正常系:
1. ユーザーがログインフォームを送信
2. API認証成功
3. ダッシュボードにリダイレクト

異常系:
1. 認証失敗 → エラーメッセージ表示
2. ネットワークエラー → リトライ促す
3. サーバーエラー → サポートに連絡促す
```

---

## 原則9: パフォーマンス考慮 (Performance Consideration)

### パフォーマンス目標を設定

**推奨**:
- レスポンス時間の目標
- 同時処理数
- データ量の想定

**例**:
```
目標:
- API応答: 200ms以内
- 画面描画: 1秒以内
- 同時ユーザー: 1000人
```

### ボトルネックの特定

**推奨**:
- パフォーマンスリスクを明記
- 最適化戦略を記載

**例**:
```
リスク:
- 大量データフェッチ（10,000+件）

対策:
- ページネーション（100件/page）
- Virtual scrolling
- Server-side filtering
```

---

## 原則10: 拡張性 (Extensibility)

### 将来の変更を想定

**推奨**:
- 変更される可能性が高い部分を明記
- 拡張ポイントを設計

**例**:
```
拡張ポイント:
- 認証方式: 現在はJWT、将来OAuth追加可能
- 通知方法: 現在はEmail、将来Slack/SMS追加可能

設計:
interface NotificationProvider {
  send(message: string): Promise<void>;
}

class EmailProvider implements NotificationProvider { ... }
// 将来: class SlackProvider implements NotificationProvider { ... }
```

---

## 設計ドキュメント構成

### 必須セクション

1. **概要** (Overview)
   - Storyの要約
   - 設計の主要決定事項

2. **アーキテクチャ** (Architecture)
   - 全体構成図
   - 主要コンポーネント
   - データフロー

3. **コンポーネント設計** (Component Design)
   - 各コンポーネントの責務
   - インターフェース定義
   - 依存関係

4. **API設計** (API Design)
   - エンドポイント一覧
   - リクエスト・レスポンス型
   - エラーコード

5. **データモデル** (Data Model)
   - データベーススキーマ
   - 型定義
   - バリデーションルール

6. **セキュリティ** (Security)
   - 認証・認可
   - 脆弱性対策
   - 機密データの扱い

7. **エラーハンドリング** (Error Handling)
   - エラーケース一覧
   - ハンドリング方法

8. **テスト戦略** (Test Strategy)
   - テスト範囲
   - テストケーススケルトン

9. **実装ガイド** (Implementation Guide)
   - 実装順序
   - ファイル配置
   - 依存関係

10. **参考資料** (References)
    - Discovery結果へのリンク
    - 公式ドキュメント
    - 関連Decision Log

---

## 設計レビューチェックリスト

設計完成後、以下を確認:

### 完全性
- [ ] 全ての要件がカバーされている
- [ ] データフローが完全（入口→出口）
- [ ] エラーケースも含まれている

### 明確性
- [ ] 曖昧な表現がない
- [ ] インターフェースが明示されている
- [ ] 型定義が記載されている

### 実装可能性
- [ ] テスト可能な設計
- [ ] 段階的実装が可能
- [ ] MVPが定義されている

### 一貫性
- [ ] Steeringに従っている
- [ ] 既存パターンと整合
- [ ] 命名規則に従っている

### セキュリティ
- [ ] 認証・認可が設計されている
- [ ] 脆弱性対策が考慮されている

### パフォーマンス
- [ ] 目標が設定されている
- [ ] ボトルネックが特定されている

---

## よくある間違い

### ❌ 実装詳細を書きすぎ

設計はHOW（どう作るか）だが、コードではない。

**悪い例**:
```typescript
// 関数の詳細実装を書く
function login(email: string, password: string) {
  const hashedPassword = bcrypt.hash(password, 10);
  const user = db.query("SELECT * FROM users WHERE email = ?", [email]);
  if (user.password !== hashedPassword) {
    throw new Error("Invalid credentials");
  }
  // ... 50行のコード
}
```

**良い例**:
```typescript
// インターフェースと責務のみ
function login(email: string, password: string): Promise<User>

責務:
1. パスワードをハッシュ化
2. データベースからユーザー検索
3. パスワード照合
4. JWTトークン生成

エラー:
- InvalidCredentialsError: 認証失敗
- DatabaseError: DB接続エラー
```

### ❌ 抽象的すぎる

具体性がないと実装できない。

**悪い例**:
```
- ユーザー管理機能を実装する
```

**良い例**:
```
コンポーネント:
- UserList: ユーザー一覧表示
- UserDetail: ユーザー詳細表示
- UserForm: ユーザー作成・編集
- UserDeleteButton: ユーザー削除

API:
- GET /api/users
- GET /api/users/:id
- POST /api/users
- PUT /api/users/:id
- DELETE /api/users/:id
```

---

## ツール使用ガイド

### Discovery結果の活用
- `research.md` を読み込み
- 技術選択の根拠に利用
- 参考資料セクションにリンク

### Steering参照
- `.dgic/steering/` を読み込み
- 技術スタック・パターンを確認
- 一貫性を保つ

---

**実装優先度**: Phase 2 - Important
**適用範囲**: `/asta:design` コマンド
