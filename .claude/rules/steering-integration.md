# Steering 自動参照ガイド

このドキュメントは、ASTAコマンド実装時に**Steering**を自動参照する方法を定義します。

cc-sddのSteering概念を統合し、プロジェクト全体の一貫性を保ちます。

---

## 概要

**Steering** (`.dgic/steering/`) は、プロジェクト全体のパターン・原則・判断を記録したナレッジベースです。

すべてのASTAコマンドは、Steeringを自動参照し、プロジェクトの文脈に沿った成果物を生成します。

---

## Steering ファイル構成

```
.dgic/
└── steering/
    ├── product.md      # プロダクトの目的・価値・原則
    ├── tech.md         # 技術スタック・パターン・判断
    └── structure.md    # プロジェクト構造・命名規則
```

詳細: [templates/steering/](../../templates/steering/)

---

## コマンド別 Steering 参照パターン

### 1. /asta:story - Story作成

**参照する Steering**:
- `product.md` - プロダクトの目的・ターゲットユーザー

**参照タイミング**: Story作成時

**用途**:
- Storyがプロダクトの目的と整合しているか確認
- ターゲットユーザーの観点でStoryを記述

**実装例**:
```markdown
### Step 1A: Steering の読み込み

`.dgic/steering/product.md` を読み込み、プロダクトの文脈を理解します。

\```javascript
const productSteering = fs.readFileSync('.dgic/steering/product.md', 'utf8');

// プロダクトの目的を抽出
const productPurpose = extractSection(productSteering, '## プロダクトの目的');
const targetUsers = extractSection(productSteering, '## ターゲットユーザー');
\```

**Storyの検証**:
- このStoryはプロダクトの目的に沿っているか？
- ターゲットユーザーにとって価値があるか？
```

---

### 2. /asta:design - 設計

**参照する Steering**:
- `tech.md` - 技術スタック・設計パターン
- `structure.md` - プロジェクト構造・命名規則
- `product.md` - プロダクトの制約

**参照タイミング**: 設計案作成時

**用途**:
- 技術スタックと整合した設計
- プロジェクト構造に沿ったファイル配置
- 既存パターンの再利用

**実装例**:
```markdown
### Step 2A: Steering の読み込み

設計のコンテキストとして、Steeringを読み込みます。

\```javascript
const techSteering = fs.readFileSync('.dgic/steering/tech.md', 'utf8');
const structureSteering = fs.readFileSync('.dgic/steering/structure.md', 'utf8');

// 技術スタックを抽出
const techStack = extractSection(techSteering, '## 技術スタック');
const designPatterns = extractSection(techSteering, '## 設計パターン');

// プロジェクト構造を抽出
const directoryStructure = extractSection(structureSteering, '## ディレクトリ構成');
const namingConventions = extractSection(structureSteering, '## 命名規則');
\```

**設計時の活用**:
- 技術スタックに基づいたアーキテクチャ選択
- 既存の設計パターンの適用
- 命名規則に沿ったエンティティ・ファイル名
\```

---

### 3. /asta:tasks - タスク分解

**参照する Steering**:
- `structure.md` - ファイル配置・命名規則
- `tech.md` - テスト戦略

**参照タイミング**: タスク分解時

**用途**:
- 正しいファイルパスの指定
- プロジェクト固有のテスト戦略

**実装例**:
```markdown
### Step 2A: Steering の読み込み

タスク分解のコンテキストとして、Steeringを読み込みます。

\```javascript
const structureSteering = fs.readFileSync('.dgic/steering/structure.md', 'utf8');
const techSteering = fs.readFileSync('.dgic/steering/tech.md', 'utf8');

// ディレクトリ構成を抽出
const directoryStructure = extractSection(structureSteering, '## ディレクトリ構成');

// テスト戦略を抽出
const testStrategy = extractSection(techSteering, '## テスト戦略');
\```

**タスク分解時の活用**:
- タスクごとの実装ファイルパスを正確に指定
- プロジェクト固有のテスト要件を反映
\```

---

### 4. /asta:impl - 実装

**参照する Steering**:
- `tech.md` - コーディング規約・パターン
- `structure.md` - ファイル配置・インポート規則

**参照タイミング**: 実装コード生成時

**用途**:
- コーディング規約に沿った実装
- 正しいインポートパス
- プロジェクト固有のパターン適用

**実装例**:
```markdown
### Step 4A: Steering の読み込み

実装のコンテキストとして、Steeringを読み込みます。

\```javascript
const techSteering = fs.readFileSync('.dgic/steering/tech.md', 'utf8');
const structureSteering = fs.readFileSync('.dgic/steering/structure.md', 'utf8');

// コーディング規約を抽出
const codingConventions = extractSection(techSteering, '## コーディング規約');

// インポート規則を抽出
const importRules = extractSection(structureSteering, '## インポート規則');
\```

**実装時の活用**:
- コーディング規約に沿ったコード生成
- 正しい相対パス・エイリアスでのインポート
- 既存パターンの踏襲
\```

---

### 5. /asta:figma - Figmaプロンプト生成

**参照する Steering**:
- `product.md` - デザイン原則・ブランドガイド
- `tech.md` - UIフレームワーク

**参照タイミング**: Figmaプロンプト生成時

**用途**:
- デザイン原則に沿ったUI提案
- 技術制約を考慮したUI設計

**実装例**:
```markdown
### Step 2A: Steering の読み込み

\```javascript
const productSteering = fs.readFileSync('.dgic/steering/product.md', 'utf8');
const techSteering = fs.readFileSync('.dgic/steering/tech.md', 'utf8');

// デザイン原則を抽出
const designPrinciples = extractSection(productSteering, '## デザイン原則');

// UIフレームワークを抽出
const uiFramework = extractSection(techSteering, '## UIフレームワーク');
\```

**Figmaプロンプトへの反映**:
- デザイン原則をプロンプトに含める
- UIフレームワークの制約を明示
\```

---

### 6. /asta:validate-design - 設計検証

**参照する Steering**:
- `tech.md` - 技術判断原則
- `structure.md` - プロジェクト構造

**参照タイミング**: 設計検証時

**用途**:
- Steeringとの整合性チェック
- プロジェクト固有の原則違反を検知

---

### 7. /asta:validate-impl - 実装検証

**参照する Steering**:
- `tech.md` - コーディング規約
- `structure.md` - 命名規則

**参照タイミング**: 実装検証時

**用途**:
- 規約違反の検知
- パターン違反の検知

---

### 8. /asta:decision - Decision Log記録

**参照する Steering**:
- `tech.md` - 過去の技術判断

**参照タイミング**: Decision Log作成時

**用途**:
- 過去の判断との一貫性確認
- 矛盾する判断の検知

---

## Steering 参照の実装パターン

### パターン1: ファイル読み込み

```javascript
const fs = require('fs');
const path = require('path');

function loadSteering() {
  const steeringDir = '.dgic/steering';
  
  return {
    product: fs.readFileSync(path.join(steeringDir, 'product.md'), 'utf8'),
    tech: fs.readFileSync(path.join(steeringDir, 'tech.md'), 'utf8'),
    structure: fs.readFileSync(path.join(steeringDir, 'structure.md'), 'utf8')
  };
}
```

### パターン2: セクション抽出

```javascript
function extractSection(markdown, sectionTitle) {
  const lines = markdown.split('\n');
  const startIndex = lines.findIndex(line => line.trim() === sectionTitle);
  
  if (startIndex === -1) return null;
  
  const endIndex = lines.findIndex((line, idx) => 
    idx > startIndex && line.startsWith('## ')
  );
  
  const sectionLines = endIndex === -1 
    ? lines.slice(startIndex + 1)
    : lines.slice(startIndex + 1, endIndex);
  
  return sectionLines.join('\n').trim();
}
```

### パターン3: Gemini/Codexへの引き渡し

```typescript
runSubagent({
  type: 'general-purpose',
  prompt: `
# Steering情報

## プロダクト
${steering.product}

## 技術スタック
${steering.tech}

## プロジェクト構造
${steering.structure}

# タスク
上記のSteeringを考慮して、以下の設計を行ってください：
${storyContent}
  `
});
```

---

## Steering が存在しない場合

### エラーハンドリング

```javascript
function loadSteeringOrWarn() {
  const steeringDir = '.dgic/steering';
  
  if (!fs.existsSync(steeringDir)) {
    console.warn(`
⚠️ 警告: Steering が見つかりません

Steeringを作成することを推奨します:
  /asta:steering

Steeringなしで続行しますが、プロジェクトの文脈が反映されない可能性があります。
    `);
    return null;
  }
  
  return {
    product: fs.readFileSync(path.join(steeringDir, 'product.md'), 'utf8'),
    tech: fs.readFileSync(path.join(steeringDir, 'tech.md'), 'utf8'),
    structure: fs.readFileSync(path.join(steeringDir, 'structure.md'), 'utf8')
  };
}
```

---

## Steering更新の推奨タイミング

以下のタイミングで `/asta:steering` を実行し、Steeringを更新することを推奨：

1. **新しい技術判断を行った時**
   - 例: 新しいライブラリを採用
   - /asta:decision で記録後、/asta:steering で反映

2. **プロジェクト構造が変化した時**
   - 例: 新しいディレクトリ追加
   - /asta:steering で構造を同期

3. **設計パターンが確立した時**
   - 例: 共通パターンが3回以上登場
   - /asta:steering でパターンを記録

4. **定期的なレビュー**
   - 例: 週次・スプリント終了時
   - /asta:steering で同期チェック

---

## ベストプラクティス

### 1. Steeringを最新に保つ
- コマンド実行前に `/asta:steering` でチェック
- プロジェクトの進化に合わせて更新

### 2. Steeringの粒度
- 具体的すぎず、抽象的すぎず
- 3-5個のプロジェクトで適用できるレベル

### 3. Steeringとコードの同期
- `/asta:steering` の Sync モードで定期チェック
- ギャップがあれば、Steering or コードを更新

### 4. Steeringの可視化
- 全メンバーが参照できる場所に配置
- READMEからリンク

---

## 実装チェックリスト

各コマンドに以下を実装:

- [ ] **Steering読み込み**
  - 存在チェック
  - 警告メッセージ

- [ ] **Steeringの活用**
  - 適切なセクションを参照
  - 成果物に反映

- [ ] **Gemini/Codexへの引き渡し**
  - Steering情報をプロンプトに含める

- [ ] **ドキュメント記載**
  - skill.mdにSteering参照を記載

---

## 関連ドキュメント

- [/asta:steering](../../.claude/skills/steering/skill.md) - Steeringコマンド
- [templates/steering/](../../templates/steering/) - Steeringテンプレート

---

**Version:** 1.0.0  
**Last Updated:** 2026-02-27  
**Related:** cc-sdd Steering概念
