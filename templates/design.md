# Design: Story XXX - [タイトル]

**作成日**: YYYY-MM-DD  
**Story**: story-XXX-[title].md  
**ステータス**: Draft / In Review / Approved

---

## 概要

[この設計の目的と概要を1-2段落で説明]

---

## アーキテクチャ

### システム構成

```
[図またはテキストでアーキテクチャを説明]

例:
Frontend (React) 
  ↓ HTTPS
API Gateway
  ↓
Backend (Node.js)
  ↓
Database (PostgreSQL)
```

### コンポーネント構成

- **Component A**: [役割と責務]
- **Component B**: [役割と責務]
- **Component C**: [役割と責務]

### レイヤー構成

```
Presentation Layer (UI Components)
  ↓
Application Layer (Business Logic)
  ↓
Domain Layer (Entities, Value Objects)
  ↓
Infrastructure Layer (DB, External APIs)
```

---

## データモデル

### エンティティ

#### Entity 1: [名前]

```typescript
interface EntityName {
  id: string;
  field1: string;
  field2: number;
  createdAt: Date;
  updatedAt: Date;
}
```

**フィールド説明:**
- `id`: [説明]
- `field1`: [説明]
- `field2`: [説明]

#### Entity 2: [名前]

[同様に定義]

### リレーション

```
Entity1 ─── has many ─── Entity2
Entity2 ─── belongs to ─── Entity1
```

---

## API設計

### エンドポイント

#### POST /api/resource

**リクエスト:**
```json
{
  "field1": "value",
  "field2": 123
}
```

**レスポンス（成功）:**
```json
{
  "id": "uuid",
  "field1": "value",
  "field2": 123,
  "createdAt": "2026-02-27T00:00:00Z"
}
```

**レスポンス（エラー）:**
```json
{
  "error": "error_code",
  "message": "Human readable message"
}
```

**ステータスコード:**
- `201`: Created
- `400`: Bad Request
- `401`: Unauthorized
- `500`: Internal Server Error

---

## UI設計

### 画面構成

#### Screen 1: [画面名]

**レイアウト:**
```
+---------------------------+
| Header                    |
+---------------------------+
| Main Content              |
|   - Element 1             |
|   - Element 2             |
+---------------------------+
| Footer                    |
+---------------------------+
```

**状態遷移:**
```
Initial → Loading → Success
                  → Error
```

### コンポーネント

#### Component: [名前]

**Props:**
```typescript
interface Props {
  prop1: string;
  prop2: number;
  onAction: () => void;
}
```

**状態:**
```typescript
interface State {
  loading: boolean;
  data: Data | null;
  error: Error | null;
}
```

---

## テスト戦略

### テストレベル

#### 1. Unit Tests
- **対象**: [テスト対象]
- **ツール**: [Jest / Vitest / pytest]
- **カバレッジ目標**: 80%以上

#### 2. Integration Tests
- **対象**: [API統合、DB連携など]
- **ツール**: [Supertest / pytest]

#### 3. E2E Tests
- **対象**: [ユーザーシナリオ]
- **ツール**: [Playwright / Cypress]

#### 4. Visual Regression Tests（UIがある場合）
- **対象**: [UI コンポーネント]
- **ツール**: [Chromatic / Percy]

---

## 技術的判断

### 判断1: [判断内容]

**選択肢:**
- Option A: [説明]
- Option B: [説明]

**選択**: Option A

**理由:**
- [理由1]
- [理由2]

**トレードオフ:**
- メリット: [メリット]
- デメリット: [デメリット]

### 判断2: [判断内容]

[同様に記述]

---

## セキュリティ考慮事項

### 認証・認可
- [認証方式]
- [認可の仕組み]

### データ保護
- [暗号化]
- [個人情報の扱い]

### 脆弱性対策
- [SQLインジェクション対策]
- [XSS対策]
- [CSRF対策]

---

## パフォーマンス考慮事項

### 目標
- レスポンスタイム: [XXms以内]
- スループット: [XX req/sec]

### 最適化戦略
- [キャッシング戦略]
- [データベースインデックス]
- [非同期処理]

---

## 依存関係

### 外部ライブラリ
- [library-name]: [バージョン] - [用途]

### 外部サービス
- [service-name]: [用途]

### 内部依存
- [他のモジュール/Story]

---

## リスクと対策

### リスク1: [リスク内容]
- **影響度**: High / Medium / Low
- **発生確率**: High / Medium / Low
- **対策**: [対策内容]

### リスク2: [リスク内容]
[同様に記述]

---

## 実装の順序

1. [ステップ1]
2. [ステップ2]
3. [ステップ3]
4. [ステップ4]

---

## レビューチェックリスト

設計レビュー時にチェックする項目：

- [ ] アーキテクチャは適切か
- [ ] データモデルは正規化されているか
- [ ] APIインターフェースは一貫性があるか
- [ ] セキュリティ要件を満たしているか
- [ ] パフォーマンス要件を満たせる設計か
- [ ] テスト可能な設計か
- [ ] 拡張性はあるか
- [ ] 既存のコードベースと整合しているか

---

## Codexレビュー結果

[Codexによるレビューコメントをここに記載]

**指摘事項:**
- [指摘1]
- [指摘2]

**改善案:**
- [改善案1]
- [改善案2]

---

## 参考資料

- [調査資料（Gemini調査結果へのリンク）]
- [関連ドキュメント]
- [外部リソース]

---

## 更新履歴

- YYYY-MM-DD: 初版作成
- YYYY-MM-DD: Codexレビュー反映
- YYYY-MM-DD: 承認
