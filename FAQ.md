# よくある質問（FAQ）

Document Encoder Web についてよく寄せられる質問と回答です。

## 目次

- [一般](#一般)
- [料金・制限](#料金制限)
- [セキュリティ・プライバシー](#セキュリティプライバシー)
- [機能](#機能)
- [技術的な質問](#技術的な質問)
- [トラブル](#トラブル)

## 一般

### Document Encoder Web とは何ですか？

動画ファイル（ローカルまたはYouTube）を Google Gemini API で解析し、構造化された Markdown ドキュメントを生成する Web アプリケーションです。ブラウザ上で完結するため、インストール不要で利用できます。

### どんな用途に使えますか？

- **教育**: 講義動画から学習ノートを自動作成
- **ビジネス**: 会議動画から議事録を生成
- **技術**: チュートリアル動画を文書化
- **メディア**: 動画コンテンツを記事化
- **アーカイブ**: 動画の内容をテキスト検索可能な形式で保存

### 無料で使えますか？

アプリ自体は無料ですが、Google Gemini API の使用には制限があります：
- **無料枠**: 1日あたり一定のリクエスト数まで無料
- **有料プラン**: 超過分は従量課金

詳細は [Google AI Pricing](https://ai.google.dev/pricing) を参照してください。

### モバイルで使えますか？

技術的には可能ですが、以下の理由から推奨しません：
- メモリ制限により大容量動画の処理が困難
- ffmpeg.wasm のパフォーマンスが低い
- バッテリー消費が大きい

デスクトップブラウザ（Chrome, Edge, Firefox）を推奨します。

### オフラインで使えますか？

一部機能のみ：
- **オフライン可**: UI の表示、設定の管理
- **オンライン必須**: Gemini API へのアクセス、YouTube処理

完全なオフライン利用はできません。

## 料金・制限

### Gemini API Key はどこで取得できますか？

[Google AI Studio](https://aistudio.google.com/app/apikey) で無料で取得できます。
1. Google アカウントでログイン
2. 「Get API Key」をクリック
3. 新しいプロジェクトを作成または既存を選択
4. APIキーをコピー

### 無料枠でどれくらい使えますか？

Gemini API の無料枠（2025年1月時点）:
- **gemini-1.5-flash**: 1日あたり1500リクエスト（RPD）、1分あたり15リクエスト（RPM）
- **gemini-1.5-pro**: 1日あたり50リクエスト、1分あたり2リクエスト

動画1本の処理で通常1-2リクエスト消費します。

最新情報は [Google AI Pricing](https://ai.google.dev/pricing) を確認してください。

### ファイルサイズに制限はありますか？

- **デフォルト**: 1GB まで（設定で変更可能）
- **Gemini API**: 最大2GB（モデルによる）
- **ブラウザ**: メモリ制限あり（推奨は1GB以下）

大きすぎるファイルはブラウザクラッシュの原因になります。

### 処理時間はどれくらいかかりますか？

動画のサイズと長さに依存します：
- **10分・500MB**: 約3-5分
- **30分・1GB**: 約10-15分
- **1時間・2GB**: 約20-30分

処理内容：
1. アップロード: ファイルサイズに比例
2. スクリーンショット抽出: 動画の長さと頻度に比例
3. Gemini 解析: 動画の長さに比例

### 複数の動画を同時に処理できますか？

複数ファイルを選択できますが、**順次処理**されます（並列処理ではありません）。
- 3つの動画 → 3倍の時間がかかる
- 処理状況は個別に表示
- 最終的に1つのドキュメントにマージ

## セキュリティ・プライバシー

### APIキーはどこに保存されますか？

ブラウザの **LocalStorage** に平文で保存されます。
- サーバーには送信されません
- 同じブラウザ・同じPC内でのみアクセス可能
- 他のWebサイトからはアクセスできません

**注意**: 共用PCでは使用後に「ストレージをクリア」してください。

### 動画ファイルはどこにアップロードされますか？

**Google Gemini API のみ**にアップロードされます。
- 本アプリのサーバーには保存されません
- ローカルのブラウザ（IndexedDB）に一時的に保存
- Gemini での保存期間は48時間（その後自動削除）

### 動画の内容は他人に見られますか？

- **Gemini API**: Googleのプライバシーポリシーに従う
- **本アプリ**: 動画をサーバーに送信しないため、開発者を含む第三者は閲覧不可
- **YouTube**: 公開動画のURLのみ送信

機密情報を含む動画を処理する場合、Google の利用規約とプライバシーポリシーを確認してください。

### データをエクスポートできますか？

設定とプリセットを JSON 形式でエクスポート可能です：
- エクスポートされる: モデル設定、言語、カスタムプリセット
- **エクスポートされない**: API Key（セキュリティのため）

### データを完全に削除するには？

設定ページの「ストレージをクリア」ボタンで以下を削除：
- API Key
- 全設定
- カスタムプリセット
- ダッシュボード状態
- IndexedDB の動画ファイル

または手動で：
1. DevTools (F12) → Application
2. LocalStorage → 全削除
3. IndexedDB → `DocumentEncoderDB` → 削除

## 機能

### スクリーンショットは必須ですか？

いいえ、オプションです：
- **有効**: 動画の視覚情報も解析（より詳細）
- **無効**: 音声・字幕のみ解析（より高速）

YouTube 動画では常に無効（API制限のため）。

### スクリーンショット頻度の違いは？

- **Minimal（少なめ）**: 5-10枚程度、重要なシーンのみ
- **Moderate（普通）**: 20-30枚程度、バランス重視
- **Detailed（多め）**: 50枚以上、細かく記録

頻度が高いほど：
- 詳細な解析が可能
- 処理時間が増加
- Gemini の使用量が増加

### プロンプトプリセットとは？

よく使うプロンプトをテンプレートとして保存する機能です。

**組み込みプリセット**（編集不可）:
- 動画要約
- 技術文書化
- 会議議事録
- 字幕抽出

**カスタムプリセット**:
- 独自のプロンプトを作成・保存可能
- 編集・削除可能
- LocalStorage に保存

### YouTube動画とローカルファイルの違いは？

| 機能 | YouTube | ローカルファイル |
|------|---------|------------------|
| アップロード | 不要（URLのみ） | 必要 |
| スクリーンショット | 不可 | 可 |
| 処理速度 | 高速 | やや遅い |
| ファイルサイズ制限 | なし | 1-2GB |
| 対応形式 | YouTube対応形式 | MP4, MOV, AVI等 |

### 出力形式は？

**Markdown** + **画像** を **ZIP** で圧縮:
```
document.zip
├── document.md          # 生成されたMarkdown
└── screenshots/         # 抽出したスクリーンショット
    ├── screenshot_001.png
    ├── screenshot_002.png
    └── ...
```

Markdown は画像を相対パスで参照するため、ZIPを展開すればそのまま閲覧可能。

### 日本語と英語を切り替えるには？

2つの言語設定があります：

1. **UI表示言語**（設定ページ）:
   - アプリのメニューやボタンの言語
   - 日本語 / English

2. **出力言語**（ダッシュボード）:
   - 生成されるドキュメントの言語
   - Gemini に指示される

### 生成されたドキュメントを編集できますか？

はい、Markdown 形式なので任意のエディタで編集可能：
- **テキストエディタ**: VSCode, Obsidian, Typora等
- **Markdown プレビュー**: ほとんどのエディタで対応
- **Git連携**: バージョン管理可能

## 技術的な質問

### どんな技術が使われていますか？

- **Frontend**: React 19.2 + TypeScript
- **UI**: Chakra UI v3
- **Build**: Vite 7.2
- **Video Processing**: ffmpeg.wasm（WebAssembly）
- **Storage**: LocalStorage + IndexedDB
- **AI**: Google Gemini API

詳細は [Developer Manual](Developer-Manual) を参照。

### なぜ SharedArrayBuffer が必要ですか？

ffmpeg.wasm が高速に動作するために必要です。
- **有効**: 動画処理が高速（マルチスレッド）
- **無効**: 処理が非常に遅い、またはクラッシュ

有効化には COOP/COEP ヘッダーが必要（セキュリティ要件）。

### どのブラウザが推奨ですか？

**推奨順**:
1. **Chrome / Edge** (Chromium系): 最速、最安定
2. **Firefox**: 良好、若干遅い
3. **Safari**: 動作するが遅い場合あり

**非推奨**:
- 古いブラウザ（SharedArrayBuffer 非対応）
- IE（完全に非対応）

### ソースコードは公開されていますか？

はい、MIT License で公開されています：
- **GitHub**: [namazuchin/document_encoder_web](https://github.com/namazuchin/document_encoder_web)
- **貢献**: Pull Request 歓迎

### 開発に参加できますか？

大歓迎です！
1. [Developer Manual](Developer-Manual) を読む
2. リポジトリをフォーク
3. 機能追加やバグ修正
4. Pull Request を作成

詳細は [貢献ガイドライン](Developer-Manual#貢献ガイドライン) を参照。

### 商用利用できますか？

はい、MIT License のため商用利用可能です。
ただし、以下に注意：
- **Gemini API**: 利用規約を確認（商用利用の制限がある場合あり）
- **アプリコード**: 自由に改変・再配布可能（ライセンス表記は必要）

## トラブル

### エラーメッセージが表示されたら？

1. エラー内容をメモ
2. [Troubleshooting](Troubleshooting) で該当する項目を確認
3. 解決しない場合、ブラウザコンソール（F12）でログを確認
4. [GitHub Issues](https://github.com/namazuchin/document_encoder_web/issues) で報告

### 処理が途中で止まったら？

1. ブラウザコンソールでエラー確認
2. ネットワーク接続を確認
3. ページをリロードして再試行
4. ファイルサイズを小さくして試す

### 生成されたドキュメントの品質が低い？

**改善方法**:
1. **プロンプトを詳細に**:
   ```
   この動画の内容を以下の形式で詳細に文書化してください:
   1. タイトルと概要
   2. 主要なトピック（箇条書き）
   3. 各トピックの詳細説明（見出し付き）
   4. まとめと次のアクションアイテム

   重要な用語は太字、コード例は ```でフォーマットしてください。
   ```
2. **スクリーンショットを有効化**: 視覚情報を追加
3. **モデルを変更**: `gemini-1.5-pro-002` を試す（高性能だが遅い）
4. **動画を分割**: 長すぎる動画は分けて処理

### サポートを受けるには？

1. **ドキュメント確認**:
   - [User Manual](User-Manual)
   - [Troubleshooting](Troubleshooting)
   - [FAQ](FAQ)（このページ）

2. **GitHub で質問**:
   - [Issues](https://github.com/namazuchin/document_encoder_web/issues): バグ報告
   - [Discussions](https://github.com/namazuchin/document_encoder_web/discussions): 質問・議論

3. **情報を提供**:
   - OS、ブラウザのバージョン
   - エラーメッセージ全文
   - 再現手順
   - コンソールログ

## その他

### 動画の著作権は大丈夫ですか？

- **自分で作成した動画**: 問題なし
- **他人の動画**: 著作権者の許可が必要
- **YouTube**: 利用規約を確認（個人的な利用は通常OK、商用は要確認）

著作権法を遵守してください。

### アプリの将来の計画は？

予定している機能（優先度順）:
1. リアルタイム文字起こし
2. 音声のみファイル（MP3等）対応
3. 複数言語の字幕生成
4. カスタムモデル対応（Claude, ChatGPT等）
5. クラウドストレージ連携

[GitHub Issues](https://github.com/namazuchin/document_encoder_web/issues) で機能リクエストを受付中！

### アップデート情報はどこで確認できますか？

- **GitHub Releases**: [リリースノート](https://github.com/namazuchin/document_encoder_web/releases)
- **Commits**: [コミット履歴](https://github.com/namazuchin/document_encoder_web/commits/main)

### フィードバックを送るには？

- **バグ報告**: [GitHub Issues](https://github.com/namazuchin/document_encoder_web/issues)
- **機能リクエスト**: [GitHub Issues](https://github.com/namazuchin/document_encoder_web/issues) (Label: enhancement)
- **質問・議論**: [GitHub Discussions](https://github.com/namazuchin/document_encoder_web/discussions)

---

**その他の質問があれば、[GitHub Discussions](https://github.com/namazuchin/document_encoder_web/discussions) でお気軽にお尋ねください！**
