# WA-14 HTTPヘッダインジェクション（HTTP Header Injection）

## 用語

| 略語 | 正式名 | 説明 |
|------|--------|------|
| CR | Carriage Return | 復帰文字 (`\r` / `%0d`) |
| LF | Line Feed | 改行文字 (`\n` / `%0a`) |
| CRLF | Carriage Return + Line Feed | HTTP仕様の行区切り (`\r\n` / `%0d%0a`) |
| Response Splitting | レスポンス分割 | CRLFを2回挿入してHTTP応答を分割する攻撃 |
| Set-Cookie 注入 | Cookie injection | 任意Cookieをレスポンスに混入させる攻撃 |

## 概要

HTTPヘッダインジェクションは、入力値によりレスポンスヘッダへ任意の値や改行(CRLF)が混入する脆弱性である。Set-Cookie注入、レスポンス分割によるキャッシュ汚染、リダイレクト先改ざん等につながる。

## 対象

- リダイレクト、ファイルダウンロード、Cookie設定、言語切替
- `next`、`url`、`filename`、`lang` 等のパラメータ
- 入力値が`Location`、`Set-Cookie`、`Content-Disposition`等のレスポンスヘッダに反映される箇所

## 攻撃イメージ

```mermaid
sequenceDiagram
    actor Attacker as 攻撃者
    participant App as Webアプリ
    Note over Attacker: 通常入力<br/>filename=test.txt
    Attacker->>App: GET /download?filename=test.txt
    App-->>Attacker: Content-Disposition: attachment; filename="test.txt"
    Note over Attacker: 攻撃入力(CRLF混入)<br/>filename=test.txt%0d%0aX-Inject:%20HEADER
    Attacker->>App: GET /download?filename=test.txt\r\nX-Inject: HEADER
    App-->>Attacker: Content-Disposition: attachment; filename="test.txt"<br/>X-Inject: HEADER<br/>...<br/>(任意ヘッダ追加)
```

## 調査フロー

```mermaid
flowchart TD
    A[入力値がレスポンスヘッダに<br/>反映される箇所を抽出] --> B[CRLFエンコード値投入<br/>%0d%0a]
    B --> C{追加ヘッダ混入?}
    C -->|Yes| NG1[NG判定: ヘッダ追加成立]
    C -->|No| D[CR/LF単独試行<br/>%0d %0a]
    D --> E{反映?}
    E -->|Yes| NG2[NG判定]
    E -->|No| OK[OK判定]
```

## 調査手順

1. 入力値がレスポンスヘッダ(`Location`、`Set-Cookie`、`Content-Disposition`等)に反映される箇所を確認する。
2. CRLFエンコード値(`%0d%0a`)を含むリクエストを送信する。
3. レスポンスヘッダ全文を取得し、追加ヘッダ混入・レスポンス分割・Cookie追加を確認する。
4. 単独のCR(`%0d`)、LF(`%0a`)、Unicode変種(`%e5%98%8a`)も試す。
5. ヘッダ反映先がリダイレクト先(`Location`)の場合、外部URL改ざんも併せて確認する(WA-24と関連)。

## コマンド例

```bash
# CRLF混入(filename後にX-Test-Headerを追加試行)
curl -k -i -x http://127.0.0.1:8080 \
  "https://example.com/download?filename=test.txt%0D%0AX-Test-Header%3A%20HEADER_TEST_01" \
  -o evidence/WA-14_response.txt

# レスポンス全体に注入ヘッダが混入したか確認
grep -i 'X-Test-Header' evidence/WA-14_response.txt

# Set-Cookie注入試行
curl -k -i -x http://127.0.0.1:8080 \
  "https://example.com/setlang?lang=ja%0D%0ASet-Cookie%3A%20injected%3D1" \
  -o evidence/WA-14_setcookie.txt
```

## 判定

- OK: 改行文字が拒否または無害化(エンコード／除去)される。
- NG: 任意ヘッダ追加、Set-Cookie注入、レスポンス分割が成立する。
- N/A: 入力値がレスポンスヘッダに入らない。

## 証跡

リクエスト、レスポンスヘッダ全文、混入ヘッダの有無、入力値、対象機能を保存する。

## 関連項目

- [WA-15 CRLFインジェクション](./WA-15_CRLFインジェクション.md)（同種の改行注入）
- [WA-24 オープンリダイレクト](../ui-control/WA-24_オープンリダイレクト.md)
- [WA-20 Cookie属性](../auth-session/WA-20_Cookie属性.md)
