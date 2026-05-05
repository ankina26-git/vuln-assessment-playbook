# WA-07 LFI（Local File Inclusion／ローカルファイルインクルージョン）

## 用語

| 略語 | 正式名 | 説明 |
|------|--------|------|
| LFI | Local File Inclusion | サーバ内のローカルファイルを意図せず読み込ませる脆弱性 |
| RFI | Remote File Inclusion | 外部URLのファイルを意図せず読み込ませる脆弱性(WA-08) |
| include系 | Include functions | PHPの`include`/`require`等、指定ファイルを評価・実行する関数 |
| ラッパー | PHP Stream Wrapper | `php://`、`zip://`等、特殊スキームでファイルアクセスする仕組み |

## 概要

LFIは、外部入力によりサーバ内のローカルファイルを読み込み、表示または実行してしまう脆弱性である。ディレクトリトラバーサル(WA-06)が「ファイル参照」なのに対し、LFIは`include`/`require`等で**ファイル内容がコードとして評価される**点が異なる。

## 対象

- `page`、`template`、`include`、`view`、`lang` 等でファイル名を指定する機能
- PHP等のテンプレート切替、ヘルプ表示、多言語切替
- 設定ファイルのインポート、テーマ切替

## 攻撃イメージ

```mermaid
sequenceDiagram
    actor Attacker as 攻撃者
    participant App as Webアプリ<br/>(PHP等)
    participant FS as ファイルシステム
    Note over Attacker: 通常: page=help
    Attacker->>App: GET /view?page=help
    App->>FS: include('pages/help.php')
    FS-->>App: helpコンテンツ
    App-->>Attacker: 通常表示
    Note over Attacker: 攻撃: page=../../../etc/passwd
    Attacker->>App: GET /view?page=../../../etc/passwd
    App->>FS: include('pages/../../../etc/passwd')
    FS-->>App: passwd内容
    App-->>Attacker: 想定外ファイル表示<br/>(コードとして評価されればRCE)
```

## 調査フロー

```mermaid
flowchart TD
    A[ファイル名指定パラメータ抽出] --> B[正常な識別子で応答記録]
    B --> C[許可リスト外の識別子<br/>../ 投入]
    C --> D{応答差分?}
    D -->|ローカルファイル断片表示| NG1[NG判定: LFI成立]
    D -->|includeエラー出力| NG2[NG判定: 評価試行確認]
    D -->|エラー差分のみ| E[エンコード変形<br/>NULLバイト・拡張子付与]
    E --> F{回避成立?}
    F -->|Yes| NG3[NG判定]
    F -->|No| OK[OK判定]
```

## 調査手順

1. テンプレート切替やページ読込で正常な識別子のレスポンスを記録する。
2. 許可リスト外のファイル名(`../../../etc/hosts`、`../config`)、相対パス、URLエンコード値を投入する。
3. エラー、本文差分、ローカルファイル断片の表示を確認する。
4. 拡張子強制付与の場合、NULLバイト(`%00`)、二重エンコード、`.php`等の追加で迂回試行する(処理系依存)。
5. PHPの場合、`php://filter`、`php://input` 等のラッパー利用可否を確認する(許可されていれば実施)。

## コマンド例

```bash
# 正常リクエスト
curl -k -x http://127.0.0.1:8080 \
  "https://example.com/view?page=help" \
  -D evidence/WA-07_normal_headers.txt \
  -o evidence/WA-07_normal_body.html

# 許可外ファイル読込試行
curl -k -x http://127.0.0.1:8080 \
  "https://example.com/view?page=..%2F..%2F..%2Fetc%2Fhosts" \
  -D evidence/WA-07_test_headers.txt \
  -o evidence/WA-07_test_body.txt

# PHPラッパー試行(PHPバックエンドの場合)
curl -k -x http://127.0.0.1:8080 \
  "https://example.com/view?page=php%3A%2F%2Ffilter%2Fconvert.base64-encode%2Fresource%3Dindex" \
  -o evidence/WA-07_wrapper_body.txt
```

## 判定

- OK: 許可された識別子のみ受け付け、任意ファイル読込ができない。
- NG: ローカルファイル内容、パス情報、includeエラーが取得できる。
- N/A: ファイル読込やテンプレート切替がない。

## 証跡

投入値、レスポンス本文抜粋、エラーメッセージ、ラッパー試行結果、再現手順を保存する。

## 関連項目

- [WA-06 ディレクトリトラバーサル](./WA-06_ディレクトリトラバーサル.md)
- [WA-08 RFI](./WA-08_RFI.md)
- [WA-13 Webコードインジェクション](./WA-13_Webコードインジェクション.md)
