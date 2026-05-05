# WA-13 Webコードインジェクション（Web Code Injection）

## 用語

| 略語 | 正式名 | 説明 |
|------|--------|------|
| Code Injection | コードインジェクション | 入力値がサーバ側コードとして評価される脆弱性 |
| `eval` | Evaluation function | 文字列をプログラムコードとして評価する関数 |
| 動的import | Dynamic import | 実行時に外部モジュールを読み込む仕組み |
| RCE | Remote Code Execution | リモートからの任意コード実行 |
| 式エンジン | Expression engine | SpEL、OGNL等の式評価ライブラリ |

## 概要

Webコードインジェクションは、入力値がサーバ側スクリプトや評価関数(`eval`、動的import、式エンジン)に渡り、任意コード実行につながる脆弱性である。管理画面のテンプレート編集、計算式入力、動的ルール設定等で発生する。

## 対象

- 管理画面のテンプレート編集、計算式、動的ルール設定、式評価機能
- `eval`、動的import、式エンジン(SpEL/OGNL等)の対象となる入力
- スクリプト保存機能、シナリオ定義、フィルタ条件式

## 攻撃イメージ

```mermaid
sequenceDiagram
    actor Attacker as 攻撃者
    participant App as Webアプリ
    participant Eval as eval/式エンジン
    Note over Attacker: 通常入力<br/>rule=1+1
    Attacker->>App: POST /rules/preview<br/>{"rule":"1+1"}
    App->>Eval: eval("1+1")
    Eval-->>App: 2
    App-->>Attacker: {"result":2}
    Note over Attacker: 攻撃入力<br/>rule=__import__('os').system('id')
    Attacker->>App: POST /rules/preview<br/>{"rule":"__import__('os').system('id')"}
    App->>Eval: eval(...)
    Eval->>Eval: OSコマンド実行
    Eval-->>App: 0 (実行結果コード)
    App-->>Attacker: 想定外コード実行
```

## 調査フロー

```mermaid
flowchart TD
    A[入力値が式・コードとして<br/>評価される機能を抽出] --> B[簡単な計算式投入<br/>1+1]
    B --> C{結果は2?}
    C -->|Yes| NG1[NG判定: 式評価成立]
    C -->|No(文字列のまま)| OK[OK判定]
    C -->|エラー| D[エンジン推定<br/>SpEL/OGNL/JS等]
    D --> E{固有構文で評価成立?}
    E -->|Yes| NG2[NG判定]
    E -->|No| OK
```

## 調査手順

1. 入力値がコード・式・テンプレートとして評価される機能を洗い出す(管理画面・計算式・ルール設定)。
2. 文字列連結や簡単な計算式(`1+1`、`'a'+'b'`)で評価有無を確認する。
3. 結果が `2` `ab` 等になれば式評価成立。文字列のまま出れば評価なし。
4. 実行が疑われる場合は、エンジン推定(JS/Python/Java SpEL/Java OGNL)で固有構文を試す。
5. 危険コード実行確認(`__import__`、`Runtime`等)は速報判断後に限定実施する。

## コマンド例

```bash
# 単純な式
curl -k -x http://127.0.0.1:8080 \
  -X POST https://example.com/rules/preview \
  -H 'Content-Type: application/json' \
  --data '{"rule":"1+1","name":"CODE_TEST_01"}' \
  -D evidence/WA-13_eval_headers.txt \
  -o evidence/WA-13_eval_body.json

# 文字列連結
curl -k -x http://127.0.0.1:8080 \
  -X POST https://example.com/rules/preview \
  -H 'Content-Type: application/json' \
  --data '{"rule":"\"a\"+\"b\""}' \
  -o evidence/WA-13_concat_body.json

# 結果確認
grep -E '"result"\s*:\s*"?2"?' evidence/WA-13_eval_body.json
```

## 判定

- OK: 入力値はデータとして扱われ、コード評価されない。
- NG: 入力値がサーバ側で式またはコードとして評価される。
- N/A: 動的コード評価機能がない。

## 証跡

対象機能、投入値、評価結果、レスポンス、推定エンジン、再現手順を保存する。

## 関連項目

- [WA-09 テンプレートインジェクション](./WA-09_テンプレートインジェクション.md)
- [WA-05 OSコマンドインジェクション](./WA-05_OSコマンドインジェクション.md)
- [WA-16 安全でないデシリアライゼーション](./WA-16_安全でないデシリアライゼーション.md)
