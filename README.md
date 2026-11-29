# PFML3 Prompt Editor

PLaMo 3 Translateシリーズをはじめとする、PFML3形式のプロンプトを利用する翻訳モデル向けの、ブラウザー上で動作する翻訳プロンプトエディターです。

PFML3形式の翻訳プロンプトを生成し、[LLM Auto Translator](https://gitlab.com/translate1674315/llm-auto-translator) に含まれる翻訳サーバーに送信して翻訳を実行できます。

翻訳モデルやモデルサイズを特定のものに限定していません。LLM Auto Translatorで利用可能なモデルのうち、PFML3形式に対応したモデルを対象としています。

HTML・CSS・JavaScriptのみで構成されており、外部ライブラリやビルド環境は必要ありません。

## 公開ページ

**https://pentad0.github.io/PFML3-Prompt-Editor/**

ブラウザーからそのまま利用できます。

## 主な機能

- PFML3プロンプト生成
- Context（文脈情報）
- Glossary（用語集）
- 言語選択、自動判定
- 日本語文体（plain / polite）
- トークン数推定
- Request / Response JSON表示

## 対象環境

| 項目 | 対象 |
|---|---|
| プロンプト形式 | PFML3 |
| 翻訳モデル | PLaMo 3 Translateシリーズなど、PFML3形式に対応したモデル |
| 翻訳サーバー | LLM Auto Translatorに含まれる翻訳サーバー |
| API | OpenAI互換 Completions API |

## 動作に必要なもの

- Webブラウザー
- LLM Auto Translator
- 翻訳サーバーで利用可能な翻訳モデル

## 使い方

### 1. エディターを開く

次のいずれかの方法で利用できます。

**ブラウザーで利用する場合**

[PFML3 Prompt Editor](https://pentad0.github.io/PFML3-Prompt-Editor/) を開きます。

**index.htmlをダウンロードして利用する場合**

[リポジトリのindex.html](https://github.com/pentad0/PFML3-Prompt-Editor/blob/main/index.html) を開き、Raw表示からファイルを保存します。

ダウンロードした `index.html` をブラウザーで開けば利用できます。

### 2. 翻訳サーバーを起動する

[LLM Auto Translator](https://gitlab.com/translate1674315/llm-auto-translator) をセットアップし、翻訳モデルを利用できる状態にします。

### 3. 翻訳する

エディターに翻訳対象の文章を入力し、必要に応じてContextやGlossaryを設定してSendボタンを押します。

## 各入力欄

### Context

翻訳対象の文章に関する背景情報や文脈を指定します。

例：

```text
This is a fantasy RPG game set in a medieval world.
The story takes place in a kingdom where magic and monsters exist.
The word "bank" refers to the side of a river, not a financial institution.

キャラクター同士の関係性や立場を考慮して翻訳してください。
王族や貴族に対しては、相手との関係に応じた敬語を使ってください。
```

### Glossary

翻訳時に使用する用語と訳語を指定します。

1行につき1組の用語を記述します。

```text
apple=りんご
knight=騎士
Kingdom of Light=光の王国
```

### Input / Output

Inputに翻訳元の文章を入力し、Outputに翻訳結果を表示します。

## デフォルト設定

| 項目 | 初期値 |
|---|---|
| API URL | `http://127.0.0.1:8190/v1/completions` |
| Model | `plamo-3-translate` |
| Temperature | `0` |
| Context Length | `2048 tokens` |

API URLとモデル名は変更できます。

## 関連ドキュメント

- [仕様書](docs/specification.md)
- [PLaMo 3 Translate 公式ドキュメント（PFML3プロンプト形式）](https://huggingface.co/pfnet/plamo-3-translate-0.8b/blob/main/README_ja.md#pfml3%E3%83%97%E3%83%AD%E3%83%B3%E3%83%97%E3%83%88%E5%BD%A2%E5%BC%8F)
- [LLM Auto Translator](https://gitlab.com/translate1674315/llm-auto-translator)

## 注意事項

- このエディターには翻訳モデルや翻訳サーバーは含まれていません。
- 使用する翻訳モデルがPFML3形式のプロンプトに対応している必要があります。
- デフォルトのAPI URLはローカル環境を想定しています。
- ブラウザーからローカルAPIに接続する際、CORSなどの設定が必要になる場合があります。
- GitHub Pagesから利用する場合、HTTPSページからローカルHTTP APIへの接続にブラウザー側の制限がかかる場合があります。
- トークン数は文字数に基づく概算であり、実際のトークナイザーによる計測値とは異なります。
- Contextは翻訳の背景情報を補助するものであり、必ずしも指定した内容が翻訳結果に反映されるとは限りません。
- Glossaryは固定したい用語の訳語を指定するために使用します。

## リポジトリ

https://github.com/pentad0/PFML3-Prompt-Editor