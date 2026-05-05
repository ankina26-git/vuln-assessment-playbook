# WA-03 DOMベースXSS（DOM-based Cross-Site Scripting）

## 用語

| 略語 | 正式名 | 説明 |
|------|--------|------|
| WA | Web Application Assessment | Webアプリケーション診断 |
| XSS | Cross-Site Scripting | クロスサイトスクリプティング |
| DOM | Document Object Model | JavaScriptから操作するHTMLツリー構造表現 |
| Source | DOM XSS Source | URLパラメータ・ハッシュ・LocalStorage等、攻撃者が制御可能な入力点 |
| Sink | DOM XSS Sink | `innerHTML`・`document.write`・`eval`等、コードとして解釈される出力先 |
| CSP | Content Security Policy | スクリプト実行元を制限するレスポンスヘッダ |

## 概要

DOMベースXSSは、サーバではなくクライアント側JavaScriptの処理により、URLパラメータ・ハッシュ・DOM要素等(Source)が`innerHTML`・`document.write`・`eval`等(Sink)で危険に処理されてスクリプトが実行される脆弱性である。サーバログには痕跡が残らないため、ブラウザのDOM挙動を主証跡とする。

## 対象

- URLパラメータ、ハッシュ(`#...`)、QueryString
- `localStorage` / `sessionStorage` / `Cookie` から読む値
- `postMessage` 受信処理
- `innerHTML` / `outerHTML` / `document.write` / `eval` / `setTimeout(string)` 等のSink

## 攻撃イメージ

```mermaid
sequenceDiagram
    actor Attacker as 攻撃者
    actor Victim as 被害者
    participant Browser as 被害者ブラウザ<br/>(JavaScript)
    participant Server as 対象サーバ
    Attacker->>Victim: 罠URL送付<br/>(?#name=<img src=x onerror=...>)
    Victim->>Server: GET / (通常HTML)
    Server-->>Victim: HTML+JS (Sourceを参照するJS)
    Note over Browser: location.hashを読み<br/>innerHTMLに書き込み
    Browser->>Browser: DOM上で<img>生成<br/>onerror発火
    Browser->>Attacker: 窃取データ送信
```

## 調査フロー

```mermaid
flowchart TD
    A[ブラウザ開発者ツールで<br/>JSコードを確認] --> B[Sourceを探す<br/>location/storage/cookie]
    B --> C[Sinkを探す<br/>innerHTML/eval/document.write]
    C --> D[URLに識別文字列付与<br/>?param=DOM_TEST]
    D --> E{DOMに反映?}
    E -->|No| OK[OK判定]
    E -->|Yes| F[挿入方法を確認<br/>textContent vs innerHTML]
    F --> G{安全API使用?}
    G -->|Yes| OK
    G -->|No| NG[NG判定]
```

## 調査手順

1. 対象ページをブラウザで表示し、開発者ツールのSourcesタブでJavaScriptコードを確認する。
2. Sourceとなる箇所(`location.search`、`location.hash`、`document.referrer`、`localStorage`等)を洗い出す。
3. Sinkとなる箇所(`innerHTML`、`outerHTML`、`document.write`、`eval`、`setTimeout(string)`、`location.href`代入等)を洗い出す。
4. URLに識別文字列(`?domtest=DOM_TEST_01`、`#DOM_TEST_02`)を付与してアクセスし、ElementsタブでDOMに反映されるか確認する。
5. 反映あり時、挿入方法を確認する(`textContent`なら安全、`innerHTML`なら要注意)。
6. 危険文脈に入る場合のみ、最小ペイロード(`<dom_xss_test>`、`"><dom_xss_test>`)で実行可否を確認する。
7. ZAPのActive Scanでは検出困難なため、ブラウザ上のDOM挙動を主証跡とする。

## コマンド例

```bash
# URL/ハッシュに識別子を付けてアクセス（ブラウザ操作の補助）
curl -k -x http://127.0.0.1:8080 \
  "https://example.com/page?q=DOM_TEST_01" \
  -o evidence/WA-03_server_response.html

# JavaScriptソースを取得
curl -k -x http://127.0.0.1:8080 \
  https://example.com/static/app.js \
  -o evidence/WA-03_app.js

# Source/Sinkの静的検索
grep -nE 'location\.(search|hash|href)|document\.(write|referrer)|innerHTML|eval' \
  evidence/WA-03_app.js
```

## 判定

- OK: 外部入力がDOMに反映されない、または`textContent`等の安全APIで処理される。
- NG: `innerHTML`等の危険Sinkで外部入力が処理され、HTML/JSとして解釈される文脈に挿入される。
- N/A: クライアント側で外部入力を扱うJavaScriptが存在しない。

## 証跡

該当URL、入力値(URL/ハッシュ/Storage値)、関連JavaScriptコード抜粋、Elementsタブの反映箇所スクリーンショット、再現手順を保存する。

## 関連項目

- [WA-01 反射型XSS](./WA-01_反射型XSS.md)
- [WA-02 格納型XSS](./WA-02_格納型XSS.md)
- [WA-21 CSRF](../auth-session/WA-21_CSRF.md)（JS送信処理がある場合）
- [WA-33 セキュリティヘッダ](../https-header/WA-33_セキュリティヘッダ.md)（CSP）
