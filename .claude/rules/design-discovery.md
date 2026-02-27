# Design Discovery Framework

**目的**: 設計前の調査・分析を体系化し、適切な深さで実施する

---

## Discovery の必要性

設計を始める前に、以下を明確にする必要がある:

1. **類似事例**: 同じような機能は他でどう実装されているか？
2. **技術選択**: 使うべきライブラリ・パターンは何か？
3. **統合点**: 既存システムとどう連携するか？
4. **制約条件**: パフォーマンス・セキュリティ・互換性の要件は？

---

## Discovery Level の判定

Story内容から機能のタイプを判定し、適切なdiscovery levelを選択:

### Level 0: Skip（調査不要）
**判定基準**:
- 既存パターンの単純な繰り返し
- CRUD操作のみ（Create/Read/Update/Delete）
- UIの微調整

**例**:
- 新しいボタンを追加
- 既存フォームに入力フィールド追加
- 既存APIエンドポイントの複製

**Discovery内容**: なし（既存パターンを参照するのみ）

---

### Level 1: Light（軽量調査）
**判定基準**:
- 既存システムの拡張
- よく知られたパターンの適用
- 統合点が明確

**例**:
- 既存認証システムに2FAを追加
- 新しいエンティティを追加（既存と同じパターン）
- 既知のライブラリの導入

**Discovery内容**:
1. **統合点の確認** (15分)
   - 既存コードのどこと連携するか
   - 既存APIの確認
   - 既存データモデルの確認

2. **パターン確認** (15分)
   - プロジェクト内の類似実装を検索
   - 命名規則の確認
   - ディレクトリ配置の確認

3. **ライブラリ確認** (10分)
   - 既にインストールされているライブラリを確認
   - バージョン互換性チェック

**合計時間**: 30-40分

**成果物**: `research.md` の簡略版

---

### Level 2: Full（詳細調査）
**判定基準**:
- 新しいアーキテクチャパターン
- 未使用の技術スタックの導入
- 複雑な統合・連携
- パフォーマンス・セキュリティが重要

**例**:
- リアルタイム通信機能（WebSocket, SSE）
- 新しい支払いシステム統合
- 大規模データ処理パイプライン
- 新しい認証方式の導入

**Discovery内容**:

#### 1. 技術調査 (60分)
**WebSearch / WebFetch 推奨**

- **公式ドキュメント**:
  - 最新バージョンの確認
  - 推奨パターン・ベストプラクティス
  - セキュリティガイドライン

- **ライブラリ評価**:
  - npm trends: ダウンロード数、メンテナンス状況
  - GitHub: Stars, Issues, 最終更新日
  - Bundlephobia: バンドルサイズ
  - ライセンス確認

- **比較分析**:
  - 代替ライブラリとの比較（3-5個）
  - 長所・短所のマトリクス
  - プロジェクトへの適合性評価

#### 2. アーキテクチャ調査 (45分)
**既存コードベース分析 (Grep, Read推奨)**

- **既存パターンの確認**:
  - 類似機能の実装方法
  - 使用されているデザインパターン
  - エラーハンドリングの方法

- **統合戦略**:
  - データフロー図の作成
  - API境界の設計
  - 依存関係の整理

- **リスク評価**:
  - パフォーマンスボトルネック
  - セキュリティリスク
  - 後方互換性の問題

#### 3. ベストプラクティス調査 (30分)
**WebSearch 推奨**

- **業界標準**:
  - OWASP（セキュリティ）
  - W3C（Webアクセシビリテ ィ）
  - 業界特化のガイドライン

- **参考事例**:
  - 有名企業の実装例
  - オープンソースプロジェクトの実装
  - ブログ記事・技術書

#### 4. 制約・要件の特定 (15分)

- **パフォーマンス**:
  - 応答時間の目標
  - 同時接続数
  - データ量

- **セキュリティ**:
  - 認証・認可の要件
  - データ暗号化
  - 脆弱性対策

- **互換性**:
  - ブラウザ対応
  - モバイル対応
  - 既存システムとの互換性

**合計時間**: 2-3時間

**成果物**: 完全な `research.md`

---

## Discovery 実行タイミング

**`/asta:design` コマンド内で自動実行**:

```
1. Story内容を読み込み
2. 機能タイプを判定（Skip/Light/Full）
3. 適切なdiscoveryを実行
4. research.mdに結果を保存
5. 設計を開始（discoveryの結果を活用）
```

---

## research.md フォーマット

### Light Discovery

```markdown
# Research: Story-XXX

## Discovery Level
Light（既存拡張、統合点確認）

## 統合点
- **既存機能**: `src/features/auth/`
- **統合API**: `POST /api/auth/login`
- **データモデル**: `User` model

## 参考実装
- `src/features/auth/Login.tsx`: 既存ログインフォーム
- 命名規則: PascalCase for components

## ライブラリ
- `react-hook-form`: 既にインストール済み (v7.45.0)
- 追加不要

## 次のステップ
- 既存パターンに従って2FA機能を追加
```

### Full Discovery

```markdown
# Research: Story-XXX

## Discovery Level
Full（新規アーキテクチャ、詳細調査）

## 調査サマリー
WebSocketベースのリアルタイム通信を導入。
Socket.io vs native WebSocket を比較し、Socket.ioを選定。

---

## 技術調査

### ライブラリ比較

| 項目 | Socket.io | native WebSocket | SockJS |
|------|-----------|------------------|--------|
| 人気 | ★★★★★ | ★★★☆☆ | ★★☆☆☆ |
| フォールバック | ✅ | ❌ | ✅ |
| バンドルサイズ | 30KB | 0KB | 45KB |
| 型定義 | ✅ | ✅ | ⚠️ |

**選定理由**:
- フォールバック機能（古いブラウザ対応）
- Room機能（チャットルーム実装に最適）
- 豊富なドキュメント・事例

### 公式ドキュメント
- Socket.io v4.7: https://socket.io/docs/v4/
- 認証: https://socket.io/docs/v4/middlewares/
- スケーリング: Redis adapter推奨

---

## アーキテクチャ調査

### 既存パターン
- プロジェクトは Express ベース
- REST API: `src/api/routes/`
- 認証: JWT (middleware: `src/middlewares/auth.ts`)

### 統合戦略
```
Client (React)
  ↓ Socket.io client
WebSocket Server (Express + Socket.io)
  ↓ JWT validation
  ↓ Room join/leave
  ↓ Message broadcast
Database (PostgreSQL)
```

### データフロー
1. Client connects with JWT token
2. Server validates token
3. Client joins room (e.g., "chat-room-123")
4. Messages broadcast to room members
5. Messages persist to DB asynchronously

### リスク
- **スケーラビリティ**: 単一サーバーの限界（対策: Redis adapter）
- **接続切断**: 再接続ロジックが必要
- **セキュリティ**: JWT expiration during connection

---

## ベストプラクティス

### Socket.io 推奨パターン
- Namespace分離: `/chat`, `/notifications`
- Event naming: `chat:message`, `chat:typing`
- エラーハンドリング: `error` event

### セキュリティ
- JWT validation in middleware
- Rate limiting（メッセージ送信制限）
- XSS対策（メッセージサニタイズ）

### パフォーマンス
- Binary data: Buffer vs string
- Compression: `perMessageDeflate`
- Heartbeat: `pingInterval`, `pingTimeout`

---

## 制約・要件

### パフォーマンス目標
- 接続確立: 500ms以内
- メッセージ遅延: 100ms以内
- 同時接続: 1000+

### セキュリティ要件
- JWT必須（接続時に検証）
- Rate limiting: 10 messages/sec/user
- メッセージサニタイズ

### 互換性
- Browser: Chrome 90+, Firefox 88+, Safari 14+
- Fallback: long-polling for old browsers

---

## 参考資料
- [Socket.io Official Docs](https://socket.io/docs/v4/)
- [How Discord Handles Millions of WebSockets](https://example.com)
- [WebSocket Security Best Practices](https://example.com)

---

## 次のステップ
1. Socket.io server setup
2. Client connection implementation
3. Room management
4. Message persistence
```

---

## ツール使用ガイド

### WebSearch / WebFetch
- 公式ドキュメント検索
- ライブラリ比較
- ベストプラクティス調査
- セキュリティガイドライン

### Grep / Read
- 既存コードのパターン検索
- 類似実装の発見
- 統合点の確認

### Glob
- プロジェクト構造の理解
- 関連ファイルの発見

---

## エラー対処

### 調査が不十分
```
⚠️ 警告: 外部APIの公式ドキュメントが未確認です

推奨:
- WebFetchで公式ドキュメントを確認
- 最新バージョンの仕様を確認
```

### 過剰な調査
```
⚠️ 注意: 簡単な機能にFull Discoveryは不要です

推奨:
- Level 1 (Light) で十分
- 既存パターンを参照するのみ
```

---

## cc-sdd との対応

| cc-sdd | ASTA |
|--------|------|
| `design-discovery-full.md` | Discovery Level 2 (Full) |
| `design-discovery-light.md` | Discovery Level 1 (Light) |
| `research.md` | `research.md` (同じ) |

---

**実装優先度**: Phase 2 - Important
**実装場所**: `/asta:design` コマンド内
