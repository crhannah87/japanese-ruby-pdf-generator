# Japanese Ruby PDF Generator

日本語のテキストファイル（`.txt`）を読み込み、漢字にふりがな（ruby）を付けた PDF を生成する Windows 向けデスクトップアプリです。

## 主な機能

- UTF-8 の `.txt` ファイルを読み込み
- 漢字を含む語句に自動でふりがなを付与
- PDF 出力前のプレビュー表示
- 本文サイズ、ふりがなサイズ、行間、余白の調整
- Microsoft Edge の headless 印刷機能を利用した PDF 生成

## 動作環境

- Windows
- Microsoft Edge
- Python 3.12 以上（ソースコードから実行する場合）

PDF 生成には Microsoft Edge が必要です。Edge がインストールされていない環境では PDF を生成できません。

## ダウンロードと使い方

このリポジトリでは、用途に応じて 2 種類の zip ファイルを利用できます。

### 1. exe 版を使う場合

Python 環境を用意せずにアプリを使いたい場合は、exe 版をダウンロードしてください。

ダウンロード方法:

1. GitHub 画面右側、または上部メニューから [**Releases**](https://github.com/crhannah87/japanese-ruby-pdf-generator/releases) をクリックします。
2. 最新の Release を開きます。
3. Assets から [**JapaneseRubyPdfGenerator.zip**](https://github.com/crhannah87/japanese-ruby-pdf-generator/releases/download/v1.0/JapaneseRubyPdfGenerator.zip) をダウンロードします。

使用方法:

1. `JapaneseRubyPdfGenerator.zip` を解凍します。
2. 解凍後のフォルダを開きます。
3. `JapaneseRubyPdfGenerator.exe` を実行します。
4. 入力 TXT ファイルと出力 PDF ファイルを選択します。
5. 必要に応じて文字サイズ、行間、余白を調整します。
6. `生成 PDF` を押します。

説明:

- exe 版は通常利用者向けです。
- Python をインストールしなくても起動できます。
- `JapaneseRubyPdfGenerator.exe` だけを別の場所へ移動しないでください。`_internal` フォルダ内のライブラリや辞書データも必要です。
- PDF 生成には Microsoft Edge が必要です。

### 2. ソースコードを使う場合

プログラムを確認・修正・再ビルドしたい場合は、ソースコードをダウンロードしてください。

ダウンロード方法:

1. リポジトリ画面上部の緑色の **Code** ボタンをクリックします。
2. **Download ZIP** をクリックしてコード一式をダウンロードします。

または、Release ページの [**Source code (zip)**](https://github.com/crhannah87/japanese-ruby-pdf-generator/archive/refs/tags/v1.0.zip) からもダウンロードできます。

使用方法:

1. ダウンロードした zip ファイルを解凍します。
2. 解凍したフォルダを PowerShell で開きます。
3. 依存パッケージをインストールします。

```powershell
pip install -r requirements.txt
```

4. アプリを起動します。

```powershell
python app.py
```

説明:

- ソースコード版は開発者向けです。
- Python 3.12 以上が必要です。
- ふりがな生成には `fugashi` と `unidic-lite` を使用します。
- exe を再作成したい場合は、下記の「exe の再ビルド方法」を参照してください。

## PDF の生成について

このアプリは、内部で HTML を生成し、Microsoft Edge の headless 印刷機能で PDF に変換します。

出力 PDF にはブラウザの既定ヘッダー・フッターが入らないように設定しています。

## ふりがなの生成について

ふりがなの付与には以下のライブラリを使用しています。

- fugashi
- unidic-lite

形態素解析の結果に基づいて読みを取得するため、一般的な文章では自動変換できます。ただし、固有名詞、特殊な読み方、文脈依存の読み、熟字訓などは完全には判定できない場合があります。

## 設定項目

アプリ画面から以下を調整できます。

- 正文大小: 本文の文字サイズ
- 注音大小: ふりがなの文字サイズ
- 行距: 行間
- 页面内边距: HTML 本文側の余白
- PDF 页边距: PDF 印刷時のページ余白

設定は `config.json` に保存されます。

## exe の再ビルド方法

PyInstaller が必要です。

```powershell
pip install pyinstaller
```

以下のコマンドでビルドします。

```powershell
pyinstaller --noconfirm --clean --windowed --name JapaneseRubyPdfGenerator --collect-all unidic_lite --collect-all fugashi --collect-all webview app.py
```

ビルド後の実行ファイルは次の場所に作成されます。

```text
dist/JapaneseRubyPdfGenerator/JapaneseRubyPdfGenerator.exe
```

配布する場合は、次のフォルダ全体を zip 化してください。

```text
dist/JapaneseRubyPdfGenerator
```

## トラブルシューティング

### PDF が生成されない

Microsoft Edge がインストールされているか確認してください。

このアプリは通常、以下のどちらかの場所にある Edge を探します。

```text
C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe
C:\Program Files\Microsoft\Edge\Application\msedge.exe
```

### ふりがなが期待どおりにならない

自動解析のため、すべての読みを完全に判定できるわけではありません。特に固有名詞や特殊な読み方では誤ったふりがなが付く場合があります。

### exe を起動できない

`JapaneseRubyPdfGenerator.exe` だけを取り出して実行していないか確認してください。`_internal` フォルダを含む配布フォルダ全体が必要です。
