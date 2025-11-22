# 開発者マニュアル

Document Encoder Web の開発に参加する方向けのガイドです。

## 目次

- [開発環境のセットアップ](#開発環境のセットアップ)
- [アーキテクチャ概要](#アーキテクチャ概要)
- [開発ワークフロー](#開発ワークフロー)
- [コーディング規約](#コーディング規約)
- [テスト](#テスト)
- [デプロイ](#デプロイ)
- [貢献ガイドライン](#貢献ガイドライン)

## 開発環境のセットアップ

### 必要な環境

- **Node.js**: v18以上推奨（v20推奨）
- **npm**: v9以上
- **Git**: v2.x
- **エディタ**: VSCode推奨（TypeScript/React対応）

### セットアップ手順

1. **リポジトリのクローン**
   ```bash
   git clone https://github.com/namazuchin/document_encoder_web.git
   cd document_encoder_web
   ```

2. **依存パッケージのインストール**
   ```bash
   npm install
   ```

3. **開発サーバーの起動**
   ```bash
   npm run dev
   ```
   ブラウザで `http://localhost:5173` にアクセス

4. **API Keyの設定**（テスト用）
   - アプリの設定画面からGemini API Keyを入力
   - または `.env.local` に `VITE_GEMINI_API_KEY=your_key` を設定（オプション）

### 推奨VSCode拡張機能

- **ESLint** (`dbaeumer.vscode-eslint`)
- **Prettier** (`esbenp.prettier-vscode`)
- **TypeScript** (組み込み)
- **ES7+ React/Redux/React-Native snippets** (`dsznajder.es7-react-js-snippets`)

## アーキテクチャ概要

詳細は [CLAUDE.md](https://github.com/namazuchin/document_encoder_web/blob/main/CLAUDE.md) を参照。

### 技術スタック

```
Frontend Framework:  React 19.2 + TypeScript
Build Tool:          Vite 7.2
UI Framework:        Chakra UI v3 + Emotion
Routing:             React Router v7
Video Processing:    ffmpeg.wasm
API Integration:     Google Gemini API
Storage:             LocalStorage + IndexedDB
Hosting:             Cloudflare Pages
```

### ディレクトリ構造

```
src/
├── components/          # Reactコンポーネント
│   ├── dashboard/      # ダッシュボード専用
│   │   ├── FileUpload.tsx
│   │   ├── PromptSection.tsx
│   │   ├── ProcessingLog.tsx
│   │   └── ResultPreview.tsx
│   └── layout/         # レイアウト
│       └── AppLayout.tsx
├── contexts/           # Context API
│   └── AppContext.tsx  # グローバル状態管理
├── i18n/              # 国際化
│   └── i18n.ts        # ja/en翻訳
├── pages/             # ページコンポーネント
│   ├── Dashboard.tsx
│   ├── Settings.tsx
│   └── PromptManager.tsx
├── services/          # ビジネスロジック
│   ├── gemini.ts      # Gemini APIクライアント
│   ├── screenshot.ts  # ffmpeg.wasm処理
│   ├── indexedDB.ts   # 大容量ファイル永続化
│   ├── storage.ts     # LocalStorageラッパー
│   ├── youtube.ts     # YouTube処理
│   └── archive.ts     # ZIP生成
├── types.ts           # 型定義
├── App.tsx            # ルートコンポーネント
└── main.tsx           # エントリーポイント
```

### 状態管理

**AppContext**（`src/contexts/AppContext.tsx`）:

```typescript
interface AppContextType {
  // 設定
  settings: AppSettings;
  updateSettings: (settings: Partial<AppSettings>) => void;

  // 処理状態
  isProcessing: boolean;
  progress: number;
  statusMessage: string;
  setProcessingState: (state) => void;

  // ログ
  logs: ProcessingLog[];
  addLog: (message: string, type: LogType) => void;
  clearLogs: () => void;

  // プリセット
  presets: PromptPreset[];
  addPreset: (preset: PromptPreset) => void;
  updatePreset: (id: string, preset: Partial<PromptPreset>) => void;
  deletePreset: (id: string) => void;

  // 国際化
  language: Language;
  t: Translations;
}
```

### データフロー

1. **ユーザー入力** → Dashboard.tsx
2. **ファイル保存** → IndexedDBService
3. **設定保存** → StorageService → LocalStorage
4. **動画処理** → GeminiClient.uploadFile()
5. **スクリーンショット** → ScreenshotService.extractScreenshots()
6. **ドキュメント生成** → GeminiClient.generateContent()
7. **結果表示** → ResultPreview.tsx
8. **ダウンロード** → ArchiveService.createArchive()

### 重要な実装パターン

#### 1. Storage Service の使用

```typescript
// 設定の読み書き
const settings = StorageService.getSettings();
StorageService.saveSettings(updatedSettings);

// ダッシュボード状態の永続化
const state = StorageService.getDashboardState();
StorageService.saveDashboardState(state);
```

#### 2. IndexedDB for Large Files

```typescript
// 大容量ファイルの保存
await IndexedDBService.saveVideoFiles(files);

// 取得
const files = await IndexedDBService.getVideoFiles();

// 削除
await IndexedDBService.deleteVideoFiles();
```

#### 3. 国際化

```typescript
// コンポーネント内
const { t, language } = useApp();

return <Text>{t.dashboard.title}</Text>;

// 新しい翻訳の追加
// 1. src/i18n/i18n.ts の Translations型に追加
// 2. translations.ja に日本語を追加
// 3. translations.en に英語を追加
```

#### 4. ログとフィードバック

```typescript
const { addLog } = useApp();

// 成功
addLog('ファイルをアップロードしました', 'success');

// 情報
addLog('処理中...', 'info');

// エラー
addLog('アップロードに失敗しました', 'error');
```

## 開発ワークフロー

### ブランチ戦略

- **main**: 本番環境（安定版）
- **develop**: 開発環境（次期リリース）
- **feature/xxx**: 新機能開発
- **fix/xxx**: バグ修正

### 開発の流れ

1. **Issue作成**
   - 機能追加やバグ修正の内容を明確化
   - ラベルを付与（enhancement, bug, etc.）

2. **ブランチ作成**
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/new-feature
   ```

3. **開発**
   - コードを書く
   - テストを追加・更新
   - コミットメッセージは明確に

4. **テスト実行**
   ```bash
   npm test        # ユニットテスト
   npm run build   # ビルド確認
   ```

5. **Pull Request作成**
   - `develop` ブランチに対して作成
   - 変更内容を詳細に記述
   - レビューを依頼

6. **レビュー対応**
   - フィードバックに対応
   - CI/CDが通ることを確認

7. **マージ**
   - レビュー承認後、マージ
   - ブランチを削除

### コミットメッセージ規約

Conventional Commits 形式を推奨：

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Type**:
- `feat`: 新機能
- `fix`: バグ修正
- `docs`: ドキュメント
- `style`: コードスタイル（機能変更なし）
- `refactor`: リファクタリング
- `test`: テスト追加・修正
- `chore`: ビルド・設定変更

**例**:
```
feat(dashboard): 複数ファイルアップロード機能を追加

ローカルファイルタブで複数のファイルを選択できるようにし、
各ファイルを順次処理してドキュメントをマージする機能を実装。

Closes #42
```

## コーディング規約

### TypeScript

- **型は明示的に**: 推論に頼りすぎない
  ```typescript
  // Good
  const handleClick = (e: React.MouseEvent<HTMLButtonElement>): void => {
    // ...
  };

  // Bad
  const handleClick = (e) => {
    // ...
  };
  ```

- **Interface vs Type**: 原則としてインターフェースを使用
  ```typescript
  // Good
  interface User {
    id: string;
    name: string;
  }

  // Type は Union や Intersection で使用
  type Status = 'pending' | 'processing' | 'completed';
  ```

### React

- **Functional Components**: クラスコンポーネントは使用しない
- **Hooks**: 適切に使用（useEffect の依存配列に注意）
- **Props**: インターフェースで型定義

  ```typescript
  interface Props {
    title: string;
    onSubmit: (value: string) => void;
    isLoading?: boolean;
  }

  export const MyComponent: React.FC<Props> = ({ title, onSubmit, isLoading = false }) => {
    // ...
  };
  ```

### ファイル命名

- **コンポーネント**: PascalCase (`Dashboard.tsx`, `FileUpload.tsx`)
- **サービス**: camelCase (`gemini.ts`, `screenshot.ts`)
- **テスト**: `*.test.ts` または `*.test.tsx`

### インポート順序

```typescript
// 1. React関連
import React, { useState, useEffect } from 'react';

// 2. 外部ライブラリ
import { Box, Text, Button } from '@chakra-ui/react';

// 3. 内部モジュール（絶対パス）
import { useApp } from '@/contexts/AppContext';
import { GeminiClient } from '@/services/gemini';

// 4. 相対パス
import { FileUpload } from './FileUpload';

// 5. 型定義
import type { AppSettings } from '@/types';
```

## テスト

### テストツール

- **フレームワーク**: Vitest
- **React Testing**: @testing-library/react
- **設定**: `vite.config.ts`

### テストの書き方

```typescript
// src/services/storage.test.ts
import { describe, it, expect, beforeEach, afterEach } from 'vitest';
import { StorageService } from './storage';

describe('StorageService', () => {
  beforeEach(() => {
    localStorage.clear();
  });

  afterEach(() => {
    localStorage.clear();
  });

  it('should save and retrieve settings', () => {
    const settings = {
      apiKey: 'test-key',
      model: 'gemini-1.5-flash-002',
      maxFileSize: 1024,
      language: 'ja' as const
    };

    StorageService.saveSettings(settings);
    const retrieved = StorageService.getSettings();

    expect(retrieved.apiKey).toBe('test-key');
    expect(retrieved.model).toBe('gemini-1.5-flash-002');
  });
});
```

### テスト実行

```bash
# 全テスト実行
npm test

# ウォッチモード
npm test -- --watch

# カバレッジ
npm test -- --coverage
```

### テスト方針

- **ユニットテスト**: サービス層（`src/services/*.ts`）を優先的にカバー
- **統合テスト**: 複雑なワークフロー
- **E2Eテスト**: 現在は未実装（将来的に Playwright を検討）

## デプロイ

### Cloudflare Pages（推奨）

#### 初回セットアップ

1. Cloudflare Pages にログイン
2. 「Create a project」→「Connect to Git」
3. リポジトリを選択
4. ビルド設定:
   - **Framework preset**: Vite
   - **Build command**: `npm run build`
   - **Build output directory**: `dist`
5. 「Save and Deploy」

#### 自動デプロイ

- `main` ブランチへのプッシュで本番環境に自動デプロイ
- `develop` ブランチでプレビュー環境を作成可能

#### 環境変数

Cloudflare Pages の設定で以下を追加（オプション）:
- `VITE_GEMINI_API_KEY`: デフォルトAPIキー（非推奨、ユーザーが入力すべき）

#### カスタムドメイン

1. Cloudflare Pages の設定→「Custom domains」
2. ドメインを追加
3. DNS設定を更新

### その他のホスティング

**Vercel / Netlify**:
- ビルドコマンド: `npm run build`
- 出力ディレクトリ: `dist`
- **重要**: `_headers` ファイルで COOP/COEP ヘッダーを設定

**セルフホスト**:
- Nginx/Apache で以下のヘッダーを追加:
  ```
  Cross-Origin-Opener-Policy: same-origin
  Cross-Origin-Embedder-Policy: require-corp
  ```

## 貢献ガイドライン

### バグ報告

[GitHub Issues](https://github.com/namazuchin/document_encoder_web/issues) で報告してください。

**テンプレート**:
```markdown
### 問題の説明
[何が起きたか]

### 再現手順
1. ...
2. ...
3. ...

### 期待される動作
[どうあるべきか]

### 環境
- OS: [e.g. macOS 14.0]
- Browser: [e.g. Chrome 120]
- Version: [e.g. v1.0.0]
```

### 機能リクエスト

**テンプレート**:
```markdown
### 機能の説明
[何を追加したいか]

### 動機
[なぜ必要か]

### 代替案
[他のアプローチ]
```

### Pull Request

**チェックリスト**:
- [ ] コードが規約に従っている
- [ ] テストを追加・更新した
- [ ] `npm test` が通る
- [ ] `npm run build` が成功する
- [ ] ドキュメントを更新した（必要な場合）
- [ ] コミットメッセージが規約に従っている

**レビュー観点**:
- コードの可読性
- パフォーマンス
- セキュリティ
- テストカバレッジ

## トラブルシューティング

### よくある開発時の問題

#### 1. SharedArrayBuffer エラー

**症状**: `SharedArrayBuffer is not defined`

**解決策**:
- 開発サーバーが正しくヘッダーを返しているか確認
- `vite.config.ts` の `server.headers` 設定を確認
- ブラウザのコンソールで `crossOriginIsolated` が `true` か確認

#### 2. IndexedDB エラー

**症状**: `Failed to open database`

**解決策**:
- ブラウザの IndexedDB をクリア（DevTools → Application → IndexedDB）
- プライベートモードでは制限がある場合あり

#### 3. ビルドエラー

**症状**: `npm run build` が失敗

**解決策**:
```bash
# node_modules を削除して再インストール
rm -rf node_modules package-lock.json
npm install

# キャッシュをクリア
npm run build -- --force
```

## リソース

- [React 公式ドキュメント](https://react.dev/)
- [Chakra UI v3 ドキュメント](https://www.chakra-ui.com/)
- [Vite ガイド](https://vitejs.dev/guide/)
- [Google Gemini API](https://ai.google.dev/docs)
- [ffmpeg.wasm](https://ffmpegwasm.netlify.app/)

## お問い合わせ

質問や提案は以下で受け付けています:
- [GitHub Issues](https://github.com/namazuchin/document_encoder_web/issues)
- [GitHub Discussions](https://github.com/namazuchin/document_encoder_web/discussions)
