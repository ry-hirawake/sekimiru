# Tech Steering

**目的**: 技術スタック・設計パターン・技術判断の原則を定義

---

## 技術スタック

### Frontend
- **フレームワーク**: [React, Vue, Angular, etc.]
- **言語**: [TypeScript, JavaScript]
- **スタイリング**: [CSS Modules, Tailwind, Styled Components]
- **状態管理**: [Redux, Zustand, Jotai, etc.]

例:
- **フレームワーク**: React 18
- **言語**: TypeScript 5.0+
- **スタイリング**: Tailwind CSS
- **状態管理**: Zustand

### Backend
- **ランタイム**: [Node.js, Deno, Bun]
- **フレームワーク**: [Express, Fastify, Hono]
- **言語**: [TypeScript, Go, Rust]

例:
- **ランタイム**: Node.js 20+
- **フレームワーク**: Express
- **言語**: TypeScript

### Database
- **RDBMS**: [PostgreSQL, MySQL]
- **NoSQL**: [MongoDB, Redis]
- **ORM**: [Prisma, TypeORM, Drizzle]

例:
- **RDBMS**: PostgreSQL 15+
- **ORM**: Prisma

### Testing
- **ユニット**: [Jest, Vitest]
- **E2E**: [Playwright, Cypress]
- **Coverage目標**: [80%, 90%]

例:
- **ユニット**: Jest
- **E2E**: Playwright
- **Coverage目標**: 80%以上

### DevOps
- **CI/CD**: [GitHub Actions, GitLab CI]
- **Hosting**: [Vercel, AWS, GCP]
- **Monitoring**: [Sentry, Datadog]

---

## 設計パターン

### アーキテクチャ
- **パターン**: [Layered, Clean, Hexagonal, MVC]
- **説明**: [アーキテクチャの概要]

例:
- **パターン**: Layered Architecture
- **レイヤー**: Presentation → Application → Domain → Infrastructure

### API設計
- **スタイル**: [RESTful, GraphQL, tRPC]
- **認証**: [JWT, Session, OAuth]
- **バージョニング**: [URL, Header]

例:
- **スタイル**: RESTful API
- **認証**: JWT (Access Token + Refresh Token)
- **バージョニング**: URL (`/api/v1/`)

### コンポーネント設計
- **パターン**: [Atomic Design, Feature-based]
- **原則**: [Single Responsibility, Composition]

例:
- **パターン**: Feature-based
- **構成**: components/ (共通) + features/[feature]/ (機能固有)

---

## 技術判断の原則

開発時の技術的トレードオフを判断する基準:

1. **[原則1]**: [説明]
2. **[原則2]**: [説明]
3. **[原則3]**: [説明]

例:
1. **型安全性を最優先**: any禁止、strictモード必須
2. **パフォーマンス < メンテナンス性**: 読みやすさを優先
3. **早い失敗**: エラーは早期に検出、明確なエラーメッセージ
4. **テスタビリティ**: テストしやすい設計を優先

---

## 技術的制約

### 必須条件
- [制約1]
- [制約2]

例:
- TypeScript strictモード必須
- ESLint/Prettierによるコード整形
- 全てのAPIはOpenAPI仕様書を持つ

### 禁止事項
- [禁止1]
- [禁止2]

例:
- `any`型の使用（unknown推奨）
- console.log（デバッグ時のみ可）
- グローバル変数

---

## パフォーマンス目標

- **初回読み込み**: [3秒以内]
- **API応答時間**: [200ms以内]
- **バンドルサイズ**: [500KB以内]

---

## セキュリティ要件

- **認証**: [JWT, Session, OAuth]
- **暗号化**: [HTTPS必須, パスワードハッシュ化]
- **脆弱性対策**: [OWASP Top 10準拠]

例:
- JWT有効期限: AccessToken 1時間、RefreshToken 7日
- パスワード: bcrypt（saltRounds: 10）
- CORS設定: 特定オリジンのみ許可

---

## ライブラリ選定基準

新しいライブラリを追加する際の判断基準:

1. **メンテナンス性**: 直近6ヶ月以内の更新
2. **人気**: GitHub Stars 1000+、週間DL 10万+
3. **型定義**: TypeScript対応（@types含む）
4. **ライセンス**: MIT, Apache 2.0
5. **バンドルサイズ**: 必要最小限

---

## 技術的負債の方針

- **許容範囲**: [どこまで負債を許容するか]
- **返済計画**: [定期的なリファクタリング]

例:
- プロトタイプでは負債許容、本実装前に解消
- 四半期に1回、技術的負債返済週間を設ける

---

## 更新履歴

- YYYY-MM-DD: 初版作成
- YYYY-MM-DD: [変更内容]

---

**このファイルは**: 技術的な意思決定の指針です。
**更新タイミング**: 新技術導入・アーキテクチャ変更時（頻度: 中）
