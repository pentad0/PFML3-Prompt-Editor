# PFML3 Prompt Editor

PLaMo 3 Translateシリーズをはじめとする、PFML3形式のプロンプトを利用する翻訳モデル向けの、ブラウザー上で動作する翻訳プロンプトエディターです。

PFML3形式の翻訳プロンプトを生成し、[LLM Auto Translator](https://gitlab.com/translate1674315/llm-auto-translator) に含まれる翻訳サーバーに送信して翻訳を実行できます。

翻訳モデルやモデルサイズを特定のものに限定していません。LLM Auto Translatorで利用可能なモデルのうち、PFML3形式に対応したモデルを対象としています。

HTML・CSS・JavaScriptのみで構成されており、外部ライブラリやビルド環境は必要ありません。

## 主な機能

- **PFML3プロンプト生成**  
  翻訳設定や入力内容に応じて、PFML3形式のプロンプトを自動生成します。

- **Context（文脈情報）**  
  作品の世界観、登場人物の関係、場面の状況、単語の意味など、翻訳に必要な背景情報を指定できます。

- **Glossary（用語集）**  
  原文と訳語の対応を指定し、用語の翻訳を統一できます。

- **言語選択**  
  翻訳元言語と翻訳先言語を選択できます。翻訳元言語は自動判定にも対応しています。

- **文体指定**  
  日本語への翻訳時に、文体（plain / polite）を指定できます。

- **トークン数の推定**  
  プロンプトの推定トークン数を表示し、出力用トークン数を自動調整します。

- **リクエスト・レスポンスの確認**  
  APIに送信するJSONと、APIから受信したレスポンスJSONを確認できます。

## 対象環境

本ツールは、以下の環境での利用を想定しています。

| 項目 | 対象 |
|---|---|
| プロンプト形式 | PFML3 |
| 翻訳モデル | PLaMo 3 Translateシリーズなど、PFML3形式に対応したモデル |
| 翻訳サーバー | [LLM Auto Translator](https://gitlab.com/translate1674315/llm-auto-translator) に含まれる翻訳サーバー |
| API | OpenAI互換 Completions API |

デフォルトのAPIエンドポイントは以下のとおりです。

```text
http://127.0.0.1:8190/v1/completions
```

デフォルトのモデル名は `plamo-3-translate` です。

使用するモデルや翻訳サーバーの設定に応じて、API URLやモデル名を変更できます。

## 動作に必要なもの

- Webブラウザー
- [LLM Auto Translator](https://gitlab.com/translate1674315/llm-auto-translator)
- 翻訳サーバーで利用可能な翻訳モデル

## 使い方

### 1. ダウンロード

以下のコマンドでリポジトリをクローンします。

```bash
git clone https://github.com/pentad0/PFML3-Prompt-Editor.git
```

または、GitHubからZIP形式でダウンロードしてください。

### 2. 翻訳サーバーの準備

[LLM Auto Translator](https://gitlab.com/translate1674315/llm-auto-translator) をセットアップし、翻訳サーバーを起動してください。

使用する翻訳モデルをサーバー側で設定します。

### 3. エディターの起動

`index.html` をWebブラウザーで開いてください。

デフォルトでは、以下のAPIエンドポイントに接続します。

```text
http://127.0.0.1:8190/v1/completions
```

必要に応じて、エディター上でAPI URLやモデル名を変更してください。

## 各入力欄について

### Context（文脈情報）

翻訳対象の背景情報を入力します。

作品の世界観、登場人物の関係性、場面の状況、特定の単語が通常とは異なる意味で使われていることなどを記述できます。

入力例：

```text
This is a fantasy RPG game set in a medieval world.
The story takes place in a kingdom where magic and monsters exist.
The word "bank" refers to the side of a river, not a financial institution.

キャラクター同士の関係性や立場を考慮して翻訳してください。
王族や貴族に対しては、相手との関係に応じた敬語を使ってください。
```

### Glossary（用語集）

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

## デフォルト設定

| 設定項目 | 初期値 |
|---|---|
| API URL | `http://127.0.0.1:8190/v1/completions` |
| Model | `plamo-3-translate` |
| Temperature | `0` |
| Context Length | `2048 tokens` |

## 関連ドキュメント

- [仕様書](docs/specification.md)
- [PLaMo 3 Translate 公式ドキュメント（PFML3プロンプト形式）](https://huggingface.co/pfnet/plamo-3-translate-0.8b/blob/main/README_ja.md#pfml3%E3%83%97%E3%83%AD%E3%83%B3%E3%83%97%E3%83%88%E5%BD%A2%E5%BC%8F)
- [LLM Auto Translator](https://gitlab.com/translate1674315/llm-auto-translator)

## 注意事項

- 本ツールには翻訳モデルやAPIサーバーは含まれていません。別途、翻訳サーバーをインストールして起動する必要があります。
- 本ツールはPFML3形式のプロンプトを生成します。使用するモデルがPFML3形式に対応していることを確認してください。
- APIエンドポイントはローカル環境への接続を初期設定としています。
- ブラウザーからAPIに接続するため、サーバー側でCORSの設定が必要になる場合があります。
- トークン数は文字数に基づく推定値であり、モデルのTokenizerによる正確な計測値ではありません。
- Contextは翻訳時の背景情報を補足するためのものであり、特定の翻訳結果を保証するものではありません。
- 特定の用語に指定した訳語を使用したい場合は、Glossaryを利用してください。

## リポジトリ

[https://github.com/pentad0/PFML3-Prompt-Editor](https://github.com/pentad0/PFML3-Prompt-Editor)
