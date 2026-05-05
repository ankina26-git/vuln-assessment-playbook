# WA-11 SSIインジェクション（Server Side Includes Injection）

## 用語

| 略語 | 正式名 | 説明 |
|------|--------|------|
| SSI | Server Side Includes | サーバ側で命令を埋め込み実行する仕組み |
| `.shtml` | SSI-enabled HTML | SSI処理対象の拡張子 |
| `#exec` | SSI exec command | SSIで外部コマンドを実行するディレクティブ |
| `#include` | SSI include directive | SSIで他ファイルを取り込むディレクティブ |

## 概要

SSIインジェクションは、入力値がServer Side Includesとして解釈され、サーバ側で意図しない命令(ファイルインクルード・コマンド実行)が実行される脆弱性である。古いCMS、`.shtml`を扱うWebサーバ、レガシーシステムで発生する。

## 対象

- `.shtml` ファイル、古いCMS、テンプレート出力、コメント表示
- 入力値がHTMLとして保存・表示される機能
- SSI処理が有効なWebサーバ(Apache mod_include等)

## 攻撃イメージ

```mermaid
sequenceDiagram
    actor Attacker as 攻撃者
    participant Web as Webサーバ<br/>(SSI有効)
    participant Shell as OS Shell
    Note over Attacker: SSIペイロード投入
    Attacker->>Web: POST /comment<br/>(<!--#exec cmd="id"-->)
    Web->>Web: コメント保存
    Note over Attacker: 表示時にSSI解釈
    Attacker->>Web: GET /comments.shtml
    Web->>Web: SSIディレクティブ検出
    Web->>Shell: id コマンド実行
    Shell-->>Web: uid=33(www-data)...
    Web-->>Attacker: コマンド出力混入
```

## 調査フロー

```mermaid
flowchart TD
    A[入力値がHTMLに反映される<br/>箇所を抽出] --> B[低影響SSI構文を投入<br/>echo var=DATE_LOCAL]
    B --> C{出力結果?}
    C -->|日付などSSI評価結果| NG1[NG判定: SSI解釈成立]
    C -->|文字列のまま表示| OK[OK判定]
    C -->|拒否・無害化| OK
```

## 調査手順

1. 入力値がHTMLに反映される箇所(コメント、プロフィール、メモ等)を確認する。
2. 拡張子`.shtml`の扱いやSSI有効化状況を、OPTIONS応答や応答ヘッダから推定する。
3. 低影響なSSI構文(`<!--#echo var="DATE_LOCAL" -->`)を投入し、表示時に日付として評価されるか確認する。
4. 実行系SSI(`#exec`)の確認は避け、評価成立が確認できた時点で停止する。
5. 反映箇所が`<!-- -->`内に入る挙動も合わせて確認する。

## コマンド例

```bash
# 低影響なSSI構文を投入
curl -k -x http://127.0.0.1:8080 \
  -X POST https://example.com/comment \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data 'body=%3C%21--%23echo%20var%3D%22DATE_LOCAL%22%20--%3E' \
  -D evidence/WA-11_save_headers.txt \
  -o evidence/WA-11_save_body.html

# 表示画面で評価結果を確認
curl -k -x http://127.0.0.1:8080 \
  https://example.com/comments \
  -o evidence/WA-11_view_body.html
grep -nE '[0-9]{4}.*[0-9]{2}.*[0-9]{2}' evidence/WA-11_view_body.html
```

## 判定

- OK: SSI構文が無害化または拒否される。
- NG: SSI構文がサーバ側で評価される(日付出力等)。
- N/A: SSIが使われていない、または入力値がSSI処理対象に入らない。

## 証跡

投入値、表示結果、対象URL、Webサーバ製品情報、再現手順を保存する。

## 関連項目

- [WA-05 OSコマンドインジェクション](./WA-05_OSコマンドインジェクション.md)
- [WA-09 テンプレートインジェクション](./WA-09_テンプレートインジェクション.md)
- [WA-13 Webコードインジェクション](./WA-13_Webコードインジェクション.md)
