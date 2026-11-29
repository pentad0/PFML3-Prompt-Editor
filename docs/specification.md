# PFML3 Prompt Editor 仕様書

## 1. 概要

PFML3 Prompt Editor は、PLaMo 3 Translate 系モデルを llama.cpp の OpenAI
互換 API
経由で利用するための、ブラウザー上で動作する翻訳用プロンプトエディターです。

翻訳対象の文章に加えて、作品や会話の背景情報（Context）や、訳語を固定する用語集（Glossary）を入力し、PFML3
形式のプロンプトを生成して API に送信します。

## 2. 基本方針

-   HTML ファイル 1 つで動作する。
-   HTML、CSS、JavaScript のみで実装する。
-   外部ライブラリやビルド工程を必要としない。
-   ブラウザーから翻訳 API に直接 HTTP リクエストを送信する。
-   API の接続先やモデル名などは画面から変更できる。
-   生成した PFML3 プロンプト、リクエスト JSON、レスポンス JSON
    を画面上で確認できる。

## 3. 動作環境

-   Web ブラウザー上で動作すること。
-   翻訳 API として llama.cpp の OpenAI 互換 API を使用する。
-   API サーバーはローカル環境での利用を標準とする。

初期設定：

  項目             初期値
  ---------------- ----------------------------------------
  API URL          `http://127.0.0.1:8190/v1/completions`
  Model            `plamo-3-translate`
  Temperature      `0`
  Context length   `2048 tokens`

## 4. 画面構成

画面は以下の項目で構成する。

### 4.1 接続設定

  項目      内容
  --------- ------------------------
  API URL   リクエスト送信先 URL
  Model     API に指定するモデル名

### 4.2 翻訳設定

  項目              内容
  ----------------- --------------------------------------------------
  Source Language   翻訳元の言語。`auto` を選択可能
  Target Language   翻訳先の言語
  Form              翻訳文の文体。`none`、`plain`、`polite` から選択

言語選択肢には `auto` と各対応言語を用意する。`auto`
は翻訳元言語の自動判定用であり、翻訳先言語には使用しない。

### 4.3 Context

翻訳対象の背景情報を入力する欄。

作品の世界観、登場人物の関係、場面の状況、特定の単語が通常とは異なる意味で使われていることなど、翻訳時の判断材料を記述する。

Context は翻訳対象本文ではなく、翻訳の参考情報としてプロンプトに含める。

例：

``` text
This is a fantasy RPG game set in a medieval world.
The story takes place in a kingdom where magic and monsters exist.
The word "bank" refers to the side of a river, not a financial institution.

キャラクター同士の関係性や立場を考慮して翻訳してください。
王族や貴族に対しては、相手との関係に応じた敬語を使ってください。
```

### 4.4 Glossary

翻訳時に使用する用語集を入力する欄。

1 行につき 1 件の用語を記述し、次の形式で指定する。

``` text
source=target
```

例：

``` text
apple=バナナ
knight=騎士
Kingdom of Light=光の王国
```

各行を `=`
で分割し、左側を原文の用語、右側を指定する訳語として扱う。空行や、区切り文字がない行は用語として扱わない。

### 4.5 Input

翻訳したい原文を入力する欄。

### 4.6 Output

API から返された翻訳結果を表示する欄。

### 4.7 Send

翻訳リクエストを送信するボタン。Output 欄の直下に配置する。

### 4.8 PFML3 Prompt

Context、Glossary、Input、翻訳設定から組み立てた PFML3
プロンプトを表示する読み取り専用欄。

### 4.9 Token Info

プロンプトの推定トークン数と、API リクエストに設定する `max_tokens`
を表示する。

### 4.10 Request JSON / Response JSON

-   Request JSON：送信するリクエスト JSON を読み取り専用で表示する。
-   Response JSON：API から受信したレスポンス JSON を表示する。

### 4.11 Status

リクエストの状態、エラーなどを表示する。

## 5. PFML3 プロンプト生成仕様

プロンプトは次の構造で生成する。

``` text
<|plamo:tag|>dataset
<|plamo:msg|>translation
```

Context が空でない場合は、続けて以下を追加する。

``` text
<|plamo:tag|>context
<|plamo:msg|>{context}
```

Glossary に有効な用語がある場合は、各用語を以下の形式で追加する。

``` text
<|plamo:tag|>glossary
<|plamo:index|>{source}
<|plamo:item|>{target}
```

その後、Input を追加する。

``` text
<|plamo:tag|>input
<|plamo:key|>lang
<|plamo:val|>{source_lang}
<|plamo:msg|>{input}
```

Source Language が空の場合は、`lang` のキーと値を省略する。

最後に Output 指定を追加する。

``` text
<|plamo:tag|>output
<|plamo:key|>lang
<|plamo:val|>{target_lang}
```

Target Language が日本語で、Form
が空でない場合は、さらに以下を追加する。

``` text
<|plamo:key|>form
<|plamo:val|>{form}
```

最後に空のメッセージ開始トークンを追加する。

``` text
<|plamo:msg|>
```

### 5.1 生成時の順序

全体の順序は次のとおり。

1.  dataset / translation
2.  Context（入力されている場合）
3.  Glossary（有効な用語がある場合）
4.  Input と翻訳元言語
5.  Output と翻訳先言語・文体
6.  空の `msg` トークン

Context や Glossary
が空の場合、それらのセクションはプロンプトに含めない。

## 6. トークン数の推定と max_tokens

### 6.1 推定トークン数

プロンプトの文字数から、次の式で推定する。

``` javascript
estimatedTokens = Math.ceil(prompt.length * 0.8)
```

これは実際の tokenizer による計測値ではなく、概算値である。

### 6.2 max_tokens

コンテキスト長を 2048 tokens、出力用の余裕を 128 tokens
とし、次の式で算出する。

``` javascript
max_tokens = 2048 - estimatedTokens - 128
```

算出値は 64 以上 1024 以下に制限する。

``` javascript
max_tokens = Math.max(64, Math.min(1024, max_tokens))
```

## 7. API 通信仕様

### 7.1 HTTP リクエスト

-   Method：`POST`
-   Content-Type：`application/json`
-   URL：画面で指定された API URL

### 7.2 リクエスト JSON

``` json
{
  "model": "plamo-3-translate",
  "prompt": "生成した PFML3 プロンプト",
  "temperature": 0,
  "max_tokens": 1024,
  "stop": [
    "<|plamo:tag|>",
    "<|plamo:bos|>"
  ]
}
```

`model`、`prompt`、`max_tokens`
は画面の設定および生成結果から設定する。`temperature` は `0` とする。

### 7.3 レスポンス処理

レスポンス JSON から次の値を取得する。

  JSON パス                   用途
  --------------------------- ----------------
  `choices[0].text`           翻訳結果
  `usage.prompt_tokens`       入力トークン数
  `usage.completion_tokens`   出力トークン数
  `usage.total_tokens`        合計トークン数

取得した翻訳結果を Output 欄に表示する。Token Info には、レスポンスに
`usage` 情報が含まれる場合に実測値を表示する。

## 8. 操作・画面更新仕様

-   Context、Glossary、Input、言語設定、Form
    の変更をプロンプトに反映する。
-   Input などの変更時に PFML3 Prompt とトークン推定値を更新する。
-   Send ボタン押下時に最新の設定からプロンプトと Request JSON
    を生成する。
-   API リクエスト中は送信中であることが分かるように Status を更新する。
-   正常終了時は Response JSON、Output、Token Info を更新する。
-   通信エラーまたは API エラー時は Status にエラー内容を表示する。

## 9. レイアウト

-   Context と Glossary は横並びで配置する。
-   Input と Output は縦に並べる。
-   Send ボタンは Output の直下に配置する。
-   PFML3 Prompt、Token Info、Request JSON、Response JSON、Status
    は翻訳欄とは別の確認用領域に配置する。
-   プロンプトや JSON は読み取り専用とする。

## 10. 制約・注意事項

-   トークン数の推定は文字数に基づく概算であり、モデルの tokenizer
    による正確な値ではない。
-   Context
    は翻訳時の背景情報として利用するものであり、任意の翻訳結果を強制する機能ではない。意味の曖昧さや作品設定の補足に適している。
-   特定の用語に必ず指定した訳語を使わせたい場合は Glossary を使用する。
-   API サーバー側で CORS
    が許可されている必要がある。ブラウザーからローカル API
    に接続できない場合は、API サーバーの CORS 設定を確認する。
-   API URL やモデル名は利用環境に合わせて変更する。

## 11. 用語

  ----------------------------------------------------------------------------------
  用語                                説明
  ----------------------------------- ----------------------------------------------
  PFML3                               PLaMo 3 Translate で使用するプロンプト形式

  Context                             翻訳対象の背景情報・文脈

  Glossary                            原文と指定訳語の対応表

  Input                               翻訳元の文章

  Output                              翻訳結果

  TDR                                 GPU
                                      の応答停止を検出し、ドライバーの復旧を試みる
                                      Windows の仕組み。本ツールの仕様とは無関係
  ----------------------------------------------------------------------------------
