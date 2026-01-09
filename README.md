# 🎤 音声議事録ツール

システム音声（Zoom、Meet、動画など）とマイク音声を同時に録音し、OpenAI Whisper APIで文字起こし、GPT-4oで議事録を自動生成するWebアプリです。

## ✨ 機能

- **デュアル音声録音** - システム音声 + マイクを同時録音
- **Whisper文字起こし** - OpenAI Whisper APIで高精度な文字起こし
- **AI議事録生成** - GPT-4oで構造化された議事録を自動作成
- **ローカル動作** - APIキーはブラウザに保存、サーバー不要

## 🚀 使い方

### 1. APIキーを取得
[OpenAI Platform](https://platform.openai.com/api-keys) でAPIキーを取得

### 2. アプリを開く
GitHub Pagesで公開されたURLにアクセス

### 3. 録音開始
1. APIキーを入力して「保存」
2. 「録音開始」をクリック
3. 画面共有ダイアログで「タブの音声を共有」にチェック ✅
4. 会議や動画を再生
5. 「停止して文字起こし」で完了

### 4. 議事録作成
「GPTで議事録を作成」をクリック

## ⚙️ 技術仕様

- **録音**: MediaRecorder API + getDisplayMedia
- **文字起こし**: OpenAI Whisper API
- **議事録生成**: OpenAI GPT-4o
- **ホスティング**: GitHub Pages（静的HTML）

## 📝 注意事項

- Chrome推奨（Firefox/Safariはシステム音声取得に制限あり）
- 録音ファイル上限: 25MB（約1時間程度）
- APIキーはローカルストレージに保存されます

## 📄 ライセンス

MIT License
