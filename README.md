# PFML3 Prompt Editor

PLaMo 3 Translate を利用するための、ブラウザー上で動作するシンプルな翻訳プロンプトエディターです。

PFML3形式のプロンプトを生成し、llama.cpp の OpenAI互換 API に送信して翻訳を実行できます。

HTML・CSS・JavaScriptのみで構成されており、外部ライブラリやビルド環境は必要ありません。

## Features

- **PFML3 Prompt Generation**  
  翻訳設定や入力内容に応じて、PFML3形式のプロンプトを自動生成します。

- **Context**  
  作品の世界観、登場人物の関係、場面の状況、単語の意味など、翻訳に必要な背景情報を指定できます。

- **Glossary**  
  原文と訳語の対応を指定し、用語の翻訳を統一できます。

- **Language Selection**  
  翻訳元言語と翻訳先言語を選択できます。翻訳元言語は自動判定にも対応します。

- **Translation Style**  
  日本語への翻訳時に、文体（plain / polite）を指定できます。

- **Token Estimation**  
  プロンプトの推定トークン数を表示し、出力用トークン数を自動調整します。

- **Request / Response Inspection**  
  APIに送信するJSONと、APIから受信したレスポンスJSONを確認できます。

## Requirements

- Webブラウザー
- llama.cpp
- PLaMo 3 Translate モデル（GGUF）
- llama.cpp の OpenAI互換 API が利用可能な環境

## Getting Started

### 1. Download

リポジトリをクローンするか、ZIP形式でダウンロードしてください。

```bash
git clone https://github.com/pentad0/PFML3-Prompt-Editor.git
```

### 2. Start the API Server

llama.cpp で PLaMo 3 Translate モデルを読み込み、OpenAI互換 API サーバーを起動してください。

APIサーバーの起動方法やモデルの設定は、使用する llama.cpp のバージョンと環境に合わせてください。

### 3. Open the Editor

`index.html` をブラウザーで開いてください。

初期設定では、以下のAPIエンドポイントに接続します。

```text
http://127.0.0.1:8190/v1/completions
```

必要に応じて、エディター上でAPI URLやモデル名を変更してください。

## Usage

### Context

翻訳対象の背景情報を入力します。

例えば、ファンタジーRPGの翻訳であれば、世界観や登場人物の関係性、特定の単語の意味などを記述できます。

```text
This is a fantasy RPG game set in a medieval world.
The story takes place in a kingdom where magic and monsters exist.
The word "bank" refers to the side of a river, not a financial institution.

キャラクター同士の関係性や立場を考慮して翻訳してください。
王族や貴族に対しては、相手との関係に応じた敬語を使ってください。
```

### Glossary

翻訳時に使用する用語と訳語を指定します。

1行につき1つの用語を、以下の形式で入力してください。

```text
apple=りんご
knight=騎士
Kingdom of Light=光の王国
```

### Input / Output

Input欄に翻訳したい文章を入力し、Sendボタンを押すと翻訳が実行されます。

翻訳結果はOutput欄に表示されます。

## Default Settings

| Setting | Default |
|---|---|
| API URL | `http://127.0.0.1:8190/v1/completions` |
| Model | `plamo-3-translate` |
| Temperature | `0` |
| Context Length | `2048 tokens` |

## Documentation

詳しい仕様については、以下を参照してください。

- [仕様書](docs/specification.md)

## Notes

- 本ツールは翻訳APIを内蔵していません。llama.cpp の API サーバーを別途起動する必要があります。
- ブラウザーからAPIに接続するため、APIサーバー側のCORS設定が必要になる場合があります。
- トークン数は文字数に基づく推定値であり、モデルのTokenizerによる正確な計測値ではありません。
- Contextは翻訳の背景情報を補足するためのもので、任意の翻訳結果を強制するものではありません。
- 特定の用語の訳語を指定したい場合はGlossaryを使用してください。
