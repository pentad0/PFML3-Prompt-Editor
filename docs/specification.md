# PFML3 Prompt Editor 仕様書

## 1. 概要

PFML3 Prompt Editor は、PLaMo 3 Translate 系モデルを llama.cpp の OpenAI
互換 API 経由で利用するための、ブラウザー上で動作する翻訳用プロンプトエディターです。

翻訳対象の文章に加えて、作品や会話の背景情報（Context）や、訳語を固定する用語集（Glossary）を入力し、PFML3
形式のプロンプトを生成して API に送信します。

## 2. 基本方針

- HTML ファイル 1 つで動作する。
- HTML、CSS、JavaScript のみで実装する。
- 外部ライブラリやビルド工程を必要としない。
- ブラウザーから翻訳 API に直接 HTTP リクエストを送信する。
- API の接続先、API キー、モデル名などは画面から変更できる。
- 画面の項目名は英語で表記する。
- 生成した PFML3 プロンプト、リクエスト JSON、レスポンス JSON を画面上で確認できる。

## 3. 動作環境

- Web ブラウザー上で動作すること。
- 翻訳 API として llama.cpp の OpenAI 互換 API を使用する。
- API サーバーはローカル環境での利用を標準とする。

初期設定：

| 項目 | 初期値 |
|---|---|
| API URL | `http://127.0.0.1:8190/v1/completions` |
| API Key | 空（未入力） |
| Model | `plamo-3-translate` |
| Temperature | `0`（画面から変更できる） |
| Stop | `<|plamo:tag|>` と `<|plamo:bos|>`（1行に1件） |
| Token Budget | `2048 tokens` |
| Max Tokens Mode | `Auto` |
| Max Tokens | Auto のとき、入力プロンプトに応じて自動計算 |

PLaMo 3 Translate には API キーは不要である。標準の利用先である
LLM Auto Translator の翻訳サーバーでも API キーは不要である。
API Key 欄は、不要であることを示すために初期値を空にして表示する。

Token Budget の初期値 `2048` は、標準の利用先である
[LLM Auto Translator](https://gitlab.com/translate1674315/llm-auto-translator)
の翻訳サーバー側の制限に合わせた値である。Token Budget をエディター上で変更しても、
翻訳サーバー自体の設定や上限は変更されない。

PLaMo 3 Translate の最大長は、入力と出力の合計で `32,768 tokens` である。
ただし、実際に利用できる上限は翻訳サーバーや実行環境の制限にも従い、
32,768 tokens より小さくなる場合がある。

## 4. 画面構成

画面は以下の項目で構成する。

### 4.1 接続設定

画面上の項目名は英語とする。

| 画面上の項目名 | 内容 |
|---|---|
| Server URL | リクエスト送信先 URL |
| API Key | 任意の API キー。初期値は空 |
| Model | API に指定するモデル名 |

API Key は Server URL の右隣に配置する。Model はその右に配置する。

API Key の初期値は空である。入力欄は空のまま表示し、その凡例として入力欄の下に次の英語を表示する。

```text
PLaMo 3 Translate does not require an API key.
```

PLaMo 3 Translate には API キーは不要である。この欄は、想定しているサーバーでは API キーが不要であることを示すために、空のまま表示する。別の OpenAI 互換サーバーで API キーが必要な場合にだけ入力する。

### 4.2 翻訳設定

| 項目 | 内容 |
|---|---|
| Source Language | 翻訳元の言語。`auto` を選択可能 |
| Target Language | 翻訳先の言語 |
| Form | 翻訳文の文体。`none`、`plain`、`polite` から選択 |

言語選択肢には `auto` と各対応言語を用意する。`auto`
は翻訳元言語の自動判定用であり、翻訳先言語には使用しない。

### 4.3 Token Budget / Max Tokens / Max Tokens Mode / Temperature / Stop

翻訳設定（Source Language、Target Language、Form）の直下に配置する。

| 項目 | 初期値 | 内容 |
|---|---:|---|
| Token Budget | `2048` | 入力プロンプトと生成する訳文のトークン予算の合計値。自動計算の基準として使用する |
| Max Tokens | 自動計算 | API リクエストで指定する生成トークン数の上限 |
| Max Tokens Mode | `Auto` | Max Tokens の決め方。`Auto`、`Fixed`、`Unspecified` から選択 |
| Temperature | `0` | API リクエストの `temperature`。0 以上の数値を指定する |
| Stop | `<|plamo:tag|>` と `<|plamo:bos|>` | 生成を止める文字列。1行に1件 |

Token Budget は、このエディターで max_tokens を計算するためだけに使う。
この値を変更しても、翻訳サーバーやモデルのコンテキスト長設定は変更されない。

Token Budget の初期値 `2048` は、LLM Auto Translator の翻訳サーバー側の制限に合わせた値である。
利用するサーバーやモデルの設定に合わせて変更できるが、サーバー側の上限を超えて利用できるようになるわけではない。

PLaMo 3 Translate では、入力全体と生成する訳文の合計が最大 `32,768 tokens` となる。
この上限はモデル側の最大長であり、実際の利用上限は翻訳サーバーおよび実行環境の制限にも従う。

Max Tokens Mode は Max Tokens の決め方を選ぶ。初期値は `Auto` である。

| Max Tokens Mode | Max Tokens 欄 | リクエストの `max_tokens` |
|---|---|---|
| `Auto` | 入力不可。Token Budget、推定入力トークン数、予約分から自動計算した値を表示する | その計算値 |
| `Fixed` | 入力可能。1 以上の整数を指定する | 指定値。利用可能トークン数を超える場合は利用可能トークン数 |
| `Unspecified` | 入力不可。`-1` を表示する | `-1` |

`Unspecified` は、生成上限をこのエディターでは指定せず、llama.cpp の `n_predict = -1`（Stop、EOS、またはコンテキストの終わりまで生成）に任せる。
`Fixed` で 1 未満の値や数値でない値を指定した場合は、API リクエストを送信しない。
`Auto` と `Fixed` で利用可能トークン数が `1` 未満の場合も、API リクエストを送信しない。
`Unspecified` のときは、利用可能トークン数が不足していても `-1` を送る。

Temperature は生成時のゆらぎを指定する。初期値は `0` で、同じ入力に対して同じ訳文になりやすい。
送信値は 0 以上の数値とする。空欄、数値として解釈できない値、0 未満の値ではリクエストを送信しない。

Stop は、モデルがその文字列を出力した時点で生成を止める。1行に1件書く。空行は無視する。
初期値は `<|plamo:tag|>` と `<|plamo:bos|>` である。有効な行がない場合は `stop` を空の配列として送る。

### 4.4 Context

翻訳対象の背景情報を入力する欄。

作品の世界観、登場人物の関係、場面の状況、特定の単語が通常とは異なる意味で使われていることなど、翻訳時の判断材料を記述する。

Context は翻訳対象本文ではなく、翻訳の参考情報としてプロンプトに含める。
任意の翻訳結果や文体を必ず強制する機能ではなく、意味の曖昧さや作品設定の補足に使用する。

例：

```text
This is a fantasy RPG game set in a medieval world.
The story takes place in a kingdom where magic and monsters exist.
The word "bank" refers to the side of a river, not a financial institution.

キャラクター同士の関係性や立場を考慮して翻訳してください。
王族や貴族に対しては、相手との関係に応じた敬語を使ってください。
```

### 4.5 Glossary

翻訳時に使用する用語集を入力する欄。

1 行につき 1 件の用語を記述し、次の形式で指定する。

```text
source=target
```

例：

```text
apple=バナナ
knight=騎士
Kingdom of Light=光の王国
```

各行を `=` で分割し、左側を原文の用語、右側を指定する訳語として扱う。
空行や、区切り文字がない行は用語として扱わない。

### 4.6 Input

翻訳したい原文を入力する欄。

### 4.7 Output

API から返された翻訳結果を表示する欄。

### 4.8 Send

翻訳リクエストを送信するボタン。Output 欄の直下に配置する。

### 4.9 PFML3 Prompt

Context、Glossary、Input、翻訳設定から組み立てた PFML3 プロンプトを表示する読み取り専用欄。

### 4.10 Token Info

プロンプトの推定トークン数、Token Budget から推定入力トークン数と予約分を差し引いた利用可能トークン数、
および API リクエストに設定する `max_tokens` を表示する。

表示形式：

```text
estimated={推定入力トークン数} available={利用可能トークン数} max_tokens={リクエストに設定する値}
```

### 4.11 Request JSON / Response JSON

- Request JSON：送信するリクエスト JSON を読み取り専用で表示する。
- Response JSON：API から受信したレスポンス JSON を表示する。

### 4.12 Status

リクエストの状態、エラーなどを表示する。

## 5. PFML3 プロンプト生成仕様

プロンプトは次の構造で生成する。

```text
<|plamo:tag|>dataset
<|plamo:msg|>translation
```

Context が空でない場合は、続けて以下を追加する。

```text
<|plamo:tag|>context
<|plamo:msg|>{context}
```

Glossary に有効な用語がある場合は、各用語を以下の形式で追加する。

```text
<|plamo:tag|>glossary
<|plamo:index|>{source}
<|plamo:item|>{target}
```

その後、Input を追加する。

```text
<|plamo:tag|>input
<|plamo:key|>lang
<|plamo:val|>{source_lang}
<|plamo:msg|>{input}
```

Source Language が空の場合は、`lang` のキーと値を省略する。

最後に Output 指定を追加する。

```text
<|plamo:tag|>output
<|plamo:key|>lang
<|plamo:val|>{target_lang}
```

Target Language が日本語で、Form が空でない場合は、さらに以下を追加する。

```text
<|plamo:key|>form
<|plamo:val|>{form}
```

最後に空のメッセージ開始トークンを追加する。

```text
<|plamo:msg|>
```

### 5.1 生成時の順序

全体の順序は次のとおり。

1. dataset / translation
2. Context（入力されている場合）
3. Glossary（有効な用語がある場合）
4. Input と翻訳元言語
5. Output と翻訳先言語・文体
6. 空の `msg` トークン

Context や Glossary が空の場合、それらのセクションはプロンプトに含めない。

## 6. トークン数の推定と max_tokens

### 6.1 推定トークン数

プロンプトの文字数から、次の式で推定する。

```javascript
estimatedTokens = Math.ceil(prompt.length * 0.8)
```

これは実際の tokenizer による計測値ではなく、概算値である。

### 6.2 利用可能トークン数

Token Budget から推定入力トークン数と予約分 `128` tokens を差し引く。

```javascript
availableTokens = tokenBudget - estimatedTokens - 128
```

Token Budget が有効な正の整数でない場合は、利用可能トークン数を `0` として扱う。

### 6.3 Max Tokens の決め方

Max Tokens Mode が `Auto` の場合：

```javascript
max_tokens = availableTokens
```

Max Tokens Mode が `Fixed` の場合：

```javascript
max_tokens = Math.min(requestedMaxTokens, availableTokens)
```

Max Tokens Mode が `Unspecified` の場合：

```javascript
max_tokens = -1
```

`Auto` と `Fixed` で、次の場合は `max_tokens` を `0` とし、Send しても API リクエストを送信しない。

- 利用可能トークン数が `1` 未満の場合
- `Fixed` で、指定値が有効な 1 以上の整数でない場合

従来の固定上限 `1024` および最低値 `64` は設けない。
`Fixed` でも、利用可能トークン数を超える値はリクエストに設定しない。

`Unspecified` は利用可能トークン数に関係なく `-1` を送る。
これは llama.cpp で生成数を指定しないときの値であり、Stop、EOS、またはサーバーのコンテキストの終わりまで生成する。

### 6.4 モデルおよび実行環境の上限

PLaMo 3 Translate の最大長は、入力全体と生成する訳文の合計で `32,768 tokens` である。
会話履歴を利用する場合は履歴も入力トークン数に含まれるため、入力全体・履歴・生成する訳文の合計が
32,768 tokens および実行環境の上限に収まる必要がある。

この `32,768 tokens` は PLaMo 3 Translate のモデル側の最大長であり、
Token Budget の初期値 `2048`（LLM Auto Translator の翻訳サーバー側の制限に合わせた値）とは別の制限である。
Token Budget を変更しても、翻訳サーバーや実行環境の制限は変更されない。

## 7. API 通信仕様

### 7.1 HTTP リクエスト

- Method：`POST`
- Content-Type：`application/json`
- URL：画面で指定された API URL

API Key が空、または空白のみの場合は、API キーをリクエストに含めない。

API Key に値が入力された状態で Send した場合は、OpenAI 互換 API で一般的な方法として、次の HTTP ヘッダーを付けて送信する。

```http
Authorization: Bearer {API Key}
```

`{API Key}` は入力値の前後の空白を除いた文字列である。API キーはリクエスト JSON の本文には含めない。Request JSON 欄に表示する内容も、これまでどおり本文の JSON のみとする。

PLaMo 3 Translate には API キーは不要である。API Key を空のまま Send した場合、`Authorization` ヘッダーは付与しない。

### 7.2 リクエスト JSON

```json
{
  "model": "plamo-3-translate",
  "prompt": "生成した PFML3 プロンプト",
  "temperature": 0,
  "max_tokens": "Auto、Fixed、または -1",
  "stop": [
    "<|plamo:tag|>",
    "<|plamo:bos|>"
  ]
}
```

`model`、`prompt`、`temperature`、`max_tokens` は画面の設定および生成結果から設定する。
`max_tokens` は Max Tokens Mode に従う。`Auto` は自動計算値、`Fixed` は指定値を利用可能トークン数以下にしたもの、`Unspecified` は `-1` である。
`temperature` は Temperature 入力欄の値とする。初期値は `0` である。
`stop` は Stop 入力欄の各行とする。初期値は `<|plamo:tag|>` と `<|plamo:bos|>` である。空行は送らない。有効な行がない場合は空の配列を送る。
API キーが入力されていても、リクエスト JSON には API キーのフィールドを追加しない。認証が必要なサーバーへは `Authorization` ヘッダーで送る。

### 7.3 レスポンス処理

レスポンス JSON から次の値を取得する。

| JSON パス | 用途 |
|---|---|
| `choices[0].text` | 翻訳結果 |
| `usage.prompt_tokens` | 入力トークン数 |
| `usage.completion_tokens` | 出力トークン数 |
| `usage.total_tokens` | 合計トークン数 |

取得した翻訳結果を Output 欄に表示する。
Token Info には、レスポンスに `usage` 情報が含まれる場合に実測値を表示する。

## 8. 操作・画面更新仕様

- Context、Glossary、Input、言語設定、Form の変更をプロンプトに反映する。
- Token Budget の変更時に利用可能トークン数と Max Tokens を再計算する。
- Max Tokens の変更時にリクエスト用のトークン数と Token Info を更新する。
- Max Tokens Mode が `Auto` の間は Max Tokens を自動計算し、入力欄を無効化する。
- Max Tokens Mode が `Fixed` の間は Max Tokens を手入力できる。
- Max Tokens Mode が `Unspecified` の間は Max Tokens を `-1` で固定し、入力欄を無効化する。
- `Unspecified` から `Fixed` へ切り替えたとき、Max Tokens が 1 未満なら利用可能トークン数（1 未満のときは 1）を初期値にする。
- Temperature は Send 時のリクエスト JSON にそのまま入れる。空欄、数値でない値、0 未満の場合は API リクエストを送信しない。
- Stop は Send 時のリクエスト JSON に、空行を除いた各行の配列として入れる。有効な行がない場合は空の配列を送る。
- Input などの変更時に PFML3 Prompt とトークン推定値を更新する。
- Send ボタン押下時に最新の設定からプロンプトと Request JSON を生成する。
- API Key が空の場合、Send 時に API キーをリクエストへ含めない。
- API Key が入力されている場合、Send 時に `Authorization: Bearer {API Key}` ヘッダーを付けて送信する。
- Max Tokens Mode が `Auto` または `Fixed` で、利用可能トークン数が不足する場合は API リクエストを送信しない。
- API リクエスト中は送信中であることが分かるように Status を更新する。
- 正常終了時は Response JSON、Output、Token Info を更新する。
- 通信エラーまたは API エラー時は Status にエラー内容を表示する。

## 9. レイアウト

- Server URL、API Key、Model は横並びで配置する。API Key は Server URL の右隣とする。
- Source Language、Target Language、Form は横並びで配置する。
- Token Budget、Max Tokens、Max Tokens Mode、Temperature は翻訳設定の直下に、この順で横並びに配置する。
- Max Tokens Mode は Max Tokens の決め方を選ぶため、Temperature の左に置く。
- Token Budget、Max Tokens、Max Tokens Mode、Temperature の入力欄は上端を揃える。
- Stop は Token Budget の説明の下に、幅いっぱいで配置する。1行に1件の停止文字列を書く。
- Context と Glossary は横並びで配置する。
- Input と Output は縦に並べる。
- Send ボタンは Output の直下に配置する。
- PFML3 Prompt、Token Info、Request JSON、Response JSON、Status は翻訳欄とは別の確認用領域に配置する。
- プロンプトや JSON は読み取り専用とする。
- 画面幅が狭い場合は、設定欄や複数カラムの領域を縦並びにする。Server URL、API Key、Model は、横並びにすると各欄が読みにくくなる幅では縦並びにする。

## 10. 制約・注意事項

- トークン数の推定は文字数に基づく概算であり、モデルの tokenizer による正確な値ではない。
- PLaMo 3 Translate の最大長は入力と出力の合計で `32,768 tokens`。会話履歴を使用する場合は履歴も入力トークン数に含まれる。
- 実際に利用できるコンテキスト長は、翻訳サーバーや実行環境の制限にも従う。Token Budget の変更はサーバー側の設定変更ではない。
- Context は翻訳時の背景情報として利用するものであり、任意の翻訳結果を強制する機能ではない。意味の曖昧さや作品設定の補足に適している。
- 特定の用語に必ず指定した訳語を使わせたい場合は Glossary を使用する。
- API サーバー側で CORS が許可されている必要がある。ブラウザーからローカル API に接続できない場合は、API サーバーの CORS 設定を確認する。
- API URL やモデル名は利用環境に合わせて変更する。
- PLaMo 3 Translate には API キーは不要である。標準の翻訳サーバーでも API キーは不要なため、API Key の初期値は空とする。
- API キーを入力した場合のみ、`Authorization: Bearer {API Key}` ヘッダーを付与する。このヘッダーを付けるリクエストはブラウザーのプリフライト対象になるため、API キーを使うサーバーでは `Authorization` を許可する CORS 設定が必要になる。

## 11. 用語

| 用語 | 説明 |
|---|---|
| API Key | OpenAI 互換 API へ任意で送る認証キー。PLaMo 3 Translate では不要 |
| PFML3 | PLaMo 3 Translate で使用するプロンプト形式 |
| Context | 翻訳対象の背景情報・文脈 |
| Glossary | 原文と指定訳語の対応表 |
| Input | 翻訳元の文章 |
| Output | 翻訳結果 |
| Token Budget | 入力と出力のトークン予算を計算するためにエディターで指定する値 |
| Max Tokens | API リクエストで指定する生成トークン数の上限 |
| Temperature | API リクエストの `temperature`。初期値は `0` |
| Stop | 生成を止める文字列。初期値は `<|plamo:tag|>` と `<|plamo:bos|>` |
| TDR | GPU の応答停止を検出し、ドライバーの復旧を試みる Windows の仕組み。本ツールの仕様とは無関係 |
