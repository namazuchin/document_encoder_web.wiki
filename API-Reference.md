# API リファレンス

Document Encoder Web の主要なサービスとコンポーネントのAPI仕様。

## 目次

- [Services](#services)
  - [GeminiClient](#geminiclient)
  - [ScreenshotService](#screenshotservice)
  - [IndexedDBService](#indexeddbservice)
  - [StorageService](#storageservice)
  - [YouTubeService](#youtubeservice)
  - [ArchiveService](#archiveservice)
- [Contexts](#contexts)
  - [AppContext](#appcontext)
- [Types](#types)

## Services

### GeminiClient

Google Gemini API とのやり取りを行うクライアント。

#### 初期化

```typescript
const client = new GeminiClient(apiKey: string);
```

**Parameters:**
- `apiKey` (string): Google Gemini API Key

#### Methods

##### uploadFile

ファイルを Gemini API にアップロードします（再開可能アップロード）。

```typescript
async uploadFile(
  file: File,
  mimeType: string,
  onProgress?: (progress: number) => void
): Promise<string>
```

**Parameters:**
- `file` (File): アップロードするファイル
- `mimeType` (string): ファイルのMIMEタイプ（例: `'video/mp4'`）
- `onProgress` (optional): 進捗コールバック（0-100）

**Returns:**
- `Promise<string>`: Gemini のファイルURI（例: `'files/abc123'`）

**Throws:**
- アップロード失敗時にエラー

**Example:**
```typescript
const client = new GeminiClient(apiKey);
const fileUri = await client.uploadFile(
  videoFile,
  'video/mp4',
  (progress) => console.log(`Progress: ${progress}%`)
);
```

##### waitForProcessing

Gemini がファイル処理を完了するまで待機します（ポーリング）。

```typescript
async waitForProcessing(fileName: string): Promise<void>
```

**Parameters:**
- `fileName` (string): ファイルURI（例: `'files/abc123'`）

**Returns:**
- `Promise<void>`: 処理完了時に解決

**Throws:**
- タイムアウトまたは処理失敗時にエラー

**Example:**
```typescript
await client.waitForProcessing('files/abc123');
```

##### generateContent

Gemini モデルを使用してコンテンツを生成します。

```typescript
async generateContent(
  model: string,
  prompt: string,
  fileUri?: string,
  mimeType?: string,
  screenshotInstruction?: string
): Promise<string>
```

**Parameters:**
- `model` (string): モデル名（例: `'gemini-1.5-flash-002'`）
- `prompt` (string): ユーザープロンプト
- `fileUri` (optional): ファイルURI（動画またはスクリーンショット）
- `mimeType` (optional): ファイルのMIMEタイプ
- `screenshotInstruction` (optional): スクリーンショット指示（プロンプトに追加）

**Returns:**
- `Promise<string>`: 生成されたMarkdownテキスト

**Throws:**
- 生成失敗時にエラー

**Example:**
```typescript
const markdown = await client.generateContent(
  'gemini-1.5-flash-002',
  'この動画の内容を要約してください',
  'files/abc123',
  'video/mp4'
);
```

---

### ScreenshotService

ffmpeg.wasm を使用して動画からスクリーンショットを抽出します。

#### Methods

##### extractScreenshots

```typescript
async extractScreenshots(
  videoFile: File,
  frequency: ScreenshotFrequency,
  onProgress?: (progress: number) => void
): Promise<File[]>
```

**Parameters:**
- `videoFile` (File): 動画ファイル
- `frequency` (ScreenshotFrequency): 抽出頻度（`'minimal'` | `'moderate'` | `'detailed'`）
- `onProgress` (optional): 進捗コールバック（0-100）

**Returns:**
- `Promise<File[]>`: 抽出されたスクリーンショット（PNGファイル配列）

**Throws:**
- ffmpeg エラー時にエラー

**Example:**
```typescript
const screenshots = await ScreenshotService.extractScreenshots(
  videoFile,
  'moderate',
  (progress) => console.log(`Extracting: ${progress}%`)
);
```

##### getSystemPrompt

抽出頻度に基づいてシステムプロンプトを生成します。

```typescript
getSystemPrompt(
  frequency: ScreenshotFrequency,
  language: Language
): string
```

**Parameters:**
- `frequency` (ScreenshotFrequency): 抽出頻度
- `language` (Language): 言語（`'ja'` | `'en'`）

**Returns:**
- `string`: システムプロンプトテキスト

**Example:**
```typescript
const prompt = ScreenshotService.getSystemPrompt('moderate', 'ja');
```

---

### IndexedDBService

IndexedDB を使用して大容量ファイルを永続化します。

#### Methods

##### saveVideoFiles

```typescript
async saveVideoFiles(files: File[]): Promise<void>
```

**Parameters:**
- `files` (File[]): 保存する動画ファイル配列

**Returns:**
- `Promise<void>`

**Example:**
```typescript
await IndexedDBService.saveVideoFiles([videoFile1, videoFile2]);
```

##### getVideoFiles

```typescript
async getVideoFiles(): Promise<File[] | null>
```

**Returns:**
- `Promise<File[] | null>`: 保存されたファイル、または存在しない場合は `null`

**Example:**
```typescript
const files = await IndexedDBService.getVideoFiles();
if (files) {
  console.log(`Found ${files.length} files`);
}
```

##### hasVideoFiles

```typescript
async hasVideoFiles(): Promise<boolean>
```

**Returns:**
- `Promise<boolean>`: ファイルが存在するかどうか

**Example:**
```typescript
if (await IndexedDBService.hasVideoFiles()) {
  // ファイルが存在
}
```

##### deleteVideoFiles

```typescript
async deleteVideoFiles(): Promise<void>
```

**Returns:**
- `Promise<void>`

**Example:**
```typescript
await IndexedDBService.deleteVideoFiles();
```

---

### StorageService

LocalStorage を使用して設定を永続化します。

#### Methods

##### getSettings

```typescript
getSettings(): AppSettings
```

**Returns:**
- `AppSettings`: アプリ設定（デフォルト値を含む）

**Example:**
```typescript
const settings = StorageService.getSettings();
console.log(settings.apiKey);
```

##### saveSettings

```typescript
saveSettings(settings: AppSettings): void
```

**Parameters:**
- `settings` (AppSettings): 保存する設定

**Example:**
```typescript
StorageService.saveSettings({
  apiKey: 'your-api-key',
  model: 'gemini-1.5-flash-002',
  maxFileSize: 1024,
  language: 'ja'
});
```

##### getPresets

```typescript
getPresets(): PromptPreset[]
```

**Returns:**
- `PromptPreset[]`: プロンプトプリセット配列（組み込み + カスタム）

**Example:**
```typescript
const presets = StorageService.getPresets();
```

##### savePresets

```typescript
savePresets(presets: PromptPreset[]): void
```

**Parameters:**
- `presets` (PromptPreset[]): 保存するプリセット配列

**Example:**
```typescript
const customPresets = presets.filter(p => !p.isBuiltIn);
StorageService.savePresets(customPresets);
```

##### getDashboardState

```typescript
getDashboardState(): DashboardState
```

**Returns:**
- `DashboardState`: ダッシュボードの永続化された状態

**Example:**
```typescript
const state = StorageService.getDashboardState();
console.log(state.selectedSource); // 'file' | 'youtube'
```

##### saveDashboardState

```typescript
saveDashboardState(state: DashboardState): void
```

**Parameters:**
- `state` (DashboardState): 保存する状態

**Example:**
```typescript
StorageService.saveDashboardState({
  selectedSource: 'file',
  prompt: 'この動画を要約してください',
  useScreenshots: true,
  screenshotFrequency: 'moderate',
  outputLanguage: 'ja'
});
```

##### exportConfiguration

```typescript
exportConfiguration(): string
```

**Returns:**
- `string`: JSON形式の設定（APIキーを除く）

**Example:**
```typescript
const json = StorageService.exportConfiguration();
const blob = new Blob([json], { type: 'application/json' });
// ダウンロード処理...
```

##### importConfiguration

```typescript
importConfiguration(jsonString: string): { success: boolean; error?: string }
```

**Parameters:**
- `jsonString` (string): インポートするJSON文字列

**Returns:**
- `{ success: boolean; error?: string }`: インポート結果

**Example:**
```typescript
const result = StorageService.importConfiguration(jsonData);
if (result.success) {
  window.location.reload();
} else {
  console.error(result.error);
}
```

##### clearSettings

```typescript
clearSettings(): void
```

**Example:**
```typescript
StorageService.clearSettings();
```

##### clearDashboardState

```typescript
clearDashboardState(): void
```

**Example:**
```typescript
StorageService.clearDashboardState();
```

---

### YouTubeService

YouTube URL からビデオIDを抽出し、タイトルを取得します。

#### Methods

##### extractVideoId

```typescript
extractVideoId(url: string): string | null
```

**Parameters:**
- `url` (string): YouTube URL

**Returns:**
- `string | null`: ビデオID、または無効な場合は `null`

**Example:**
```typescript
const videoId = YouTubeService.extractVideoId('https://www.youtube.com/watch?v=dQw4w9WgXcQ');
// => 'dQw4w9WgXcQ'
```

##### fetchVideoTitle

```typescript
async fetchVideoTitle(url: string): Promise<string>
```

**Parameters:**
- `url` (string): YouTube URL

**Returns:**
- `Promise<string>`: 動画のタイトル

**Throws:**
- 無効なURLまたは取得失敗時にエラー

**Example:**
```typescript
try {
  const title = await YouTubeService.fetchVideoTitle(url);
  console.log(`Title: ${title}`);
} catch (error) {
  console.error('Failed to fetch title');
}
```

---

### ArchiveService

Markdown と画像を ZIP ファイルにアーカイブします。

#### Methods

##### createArchive

```typescript
async createArchive(
  markdown: string,
  screenshots: File[]
): Promise<Blob>
```

**Parameters:**
- `markdown` (string): Markdown コンテンツ
- `screenshots` (File[]): スクリーンショット画像配列

**Returns:**
- `Promise<Blob>`: ZIP ファイルの Blob

**Example:**
```typescript
const zipBlob = await ArchiveService.createArchive(
  '# ドキュメント\n\n内容...',
  screenshots
);

// ダウンロード
const url = URL.createObjectURL(zipBlob);
const a = document.createElement('a');
a.href = url;
a.download = 'document.zip';
a.click();
```

---

## Contexts

### AppContext

グローバル状態管理のための React Context。

#### 使用方法

```typescript
import { useApp } from '@/contexts/AppContext';

const MyComponent = () => {
  const { settings, updateSettings, t } = useApp();

  // ...
};
```

#### API

##### settings

```typescript
settings: AppSettings
```

現在のアプリ設定。

##### updateSettings

```typescript
updateSettings(updates: Partial<AppSettings>): void
```

設定を部分的に更新します。

**Example:**
```typescript
updateSettings({ language: 'en' });
```

##### isProcessing

```typescript
isProcessing: boolean
```

処理中かどうか。

##### progress

```typescript
progress: number
```

処理進捗（0-100）。

##### statusMessage

```typescript
statusMessage: string
```

現在の状態メッセージ。

##### setProcessingState

```typescript
setProcessingState(state: {
  isProcessing: boolean;
  progress?: number;
  statusMessage?: string;
}): void
```

処理状態を更新します。

**Example:**
```typescript
setProcessingState({
  isProcessing: true,
  progress: 50,
  statusMessage: 'アップロード中...'
});
```

##### logs

```typescript
logs: ProcessingLog[]
```

処理ログの配列。

##### addLog

```typescript
addLog(message: string, type: LogType): void
```

ログを追加します。

**Parameters:**
- `message` (string): ログメッセージ
- `type` (LogType): `'info'` | `'success'` | `'error'` | `'warning'`

**Example:**
```typescript
addLog('ファイルをアップロードしました', 'success');
```

##### clearLogs

```typescript
clearLogs(): void
```

全ログをクリアします。

##### presets

```typescript
presets: PromptPreset[]
```

プロンプトプリセット配列。

##### addPreset

```typescript
addPreset(preset: PromptPreset): void
```

カスタムプリセットを追加します。

##### updatePreset

```typescript
updatePreset(id: string, updates: Partial<PromptPreset>): void
```

プリセットを更新します。

##### deletePreset

```typescript
deletePreset(id: string): void
```

カスタムプリセットを削除します。

##### language

```typescript
language: Language
```

現在の表示言語（`'ja'` | `'en'`）。

##### t

```typescript
t: Translations
```

翻訳オブジェクト。

**Example:**
```typescript
const { t } = useApp();
return <Text>{t.dashboard.title}</Text>;
```

---

## Types

### AppSettings

```typescript
interface AppSettings {
  apiKey: string;
  model: string;
  maxFileSize: number;  // MB
  language: Language;   // 'ja' | 'en'
}
```

### PromptPreset

```typescript
interface PromptPreset {
  id: string;
  name: string;
  prompt: string;
  isBuiltIn: boolean;
}
```

### ProcessingLog

```typescript
interface ProcessingLog {
  id: string;
  timestamp: number;
  message: string;
  type: LogType;  // 'info' | 'success' | 'error' | 'warning'
}
```

### DashboardState

```typescript
interface DashboardState {
  selectedSource: 'file' | 'youtube';
  youtubeUrl?: string;
  youtubeTitle?: string;
  prompt: string;
  selectedPresetId?: string;
  useScreenshots: boolean;
  screenshotFrequency: ScreenshotFrequency;
  outputLanguage: Language;
}
```

### ScreenshotFrequency

```typescript
type ScreenshotFrequency = 'minimal' | 'moderate' | 'detailed';
```

### Language

```typescript
type Language = 'ja' | 'en';
```

### LogType

```typescript
type LogType = 'info' | 'success' | 'error' | 'warning';
```

---

## 使用例

### 完全なワークフロー

```typescript
import { GeminiClient } from '@/services/gemini';
import { ScreenshotService } from '@/services/screenshot';
import { ArchiveService } from '@/services/archive';
import { IndexedDBService } from '@/services/indexedDB';
import { useApp } from '@/contexts/AppContext';

const processVideo = async (videoFile: File) => {
  const { settings, addLog, setProcessingState } = useApp();

  try {
    setProcessingState({ isProcessing: true, progress: 0 });

    // 1. ファイルを保存
    await IndexedDBService.saveVideoFiles([videoFile]);
    addLog('ファイルを保存しました', 'info');

    // 2. Gemini にアップロード
    const client = new GeminiClient(settings.apiKey);
    const fileUri = await client.uploadFile(
      videoFile,
      videoFile.type,
      (progress) => setProcessingState({ progress: progress * 0.3 })
    );
    addLog('アップロード完了', 'success');

    // 3. 処理完了を待機
    await client.waitForProcessing(fileUri);
    addLog('動画処理完了', 'success');

    // 4. スクリーンショット抽出
    const screenshots = await ScreenshotService.extractScreenshots(
      videoFile,
      'moderate',
      (progress) => setProcessingState({ progress: 30 + progress * 0.3 })
    );
    addLog(`${screenshots.length}枚のスクリーンショットを抽出`, 'success');

    // 5. コンテンツ生成
    const markdown = await client.generateContent(
      settings.model,
      'この動画の内容を要約してください',
      fileUri,
      videoFile.type,
      ScreenshotService.getSystemPrompt('moderate', settings.language)
    );
    addLog('ドキュメント生成完了', 'success');

    // 6. アーカイブ作成
    const zipBlob = await ArchiveService.createArchive(markdown, screenshots);
    setProcessingState({ progress: 100 });

    // 7. ダウンロード
    const url = URL.createObjectURL(zipBlob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'document.zip';
    a.click();

    addLog('完了しました', 'success');
  } catch (error) {
    addLog(`エラー: ${error.message}`, 'error');
  } finally {
    setProcessingState({ isProcessing: false });
  }
};
```

---

## 注意事項

- **非同期処理**: すべての Service メソッドは Promise を返します
- **エラーハンドリング**: try-catch で適切にエラーを処理してください
- **進捗管理**: `onProgress` コールバックで UI を更新
- **メモリ管理**: 大容量ファイルは IndexedDB に保存
