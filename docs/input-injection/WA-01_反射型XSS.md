# WA-01 反射型XSS（Reflected Cross-Site Scripting）

## 用語

| 略語 | 正式名 | 説明 |
|------|--------|------|
| WA | Web Application Assessment | Webアプリケーション診断 |
| XSS | Cross-Site Scripting | クロスサイトスクリプティング。攻撃者のスクリプトを被害者ブラウザで実行させる脆弱性 |
| 反射型XSS | Reflected XSS | リクエストパラメータがレスポンスに即時反映され、エスケープ不備により実行可能になるパターン |
| DOM | Document Object Model | HTML/XML文書をJavaScriptから操作するためのツリー構造表現 |
| CSP | Content Security Policy | スクリプト実行元等を制限するブラウザ向けセキュリティ機能 |
| ZAP | Zed Attack Proxy | OWASP提供の中間プロキシ型診断ツール |

## 概要

反射型XSSは、リクエスト中の値がサーバ応答にエスケープされずに反映され、被害者のブラウザ上で攻撃者のスクリプトが実行される脆弱性である。検索結果ページ、エラーメッセージ表示、リダイレクト後画面など、入力値を即時表示する箇所で発生しやすい。

## 対象

- GET/POSTのクエリパラメータ、フォームパラメータ、API JSONキー
- リクエストヘッダのうちレスポンスに反映されるもの（Referer、User-Agent等）
- ログイン前後を問わず、入力値を表示する全画面

## 攻撃イメージ

```mermaid
sequenceDiagram
    actor Attacker as 攻撃者
    actor Victim as 被害者
    participant Server as 対象サーバ
    Attacker->>Victim: 罠リンク送付<br/>(?q=<script>...</script>)
    Victim->>Server: GET /search?q=<script>...</script>
    Server-->>Victim: <html>...<script>...</script>...</html>
    Note over Victim: ブラウザで攻撃スクリプト実行<br/>(Cookie送信・なりすまし等)
    Victim->>Attacker: 窃取データ送信
```

## 調査フロー

```mermaid
flowchart TD
    Start[入力点をZAP Historyから抽出] --> Inject[安全なテスト文字列を投入]
    Inject --> Reflect{レスポンスに<br/>反映されるか?}
    Reflect -->|No| OK[OK判定: 反射なし]
    Reflect -->|Yes| Context[反映文脈を分類<br/>本文/属性/script/イベント]
    Context --> Escape{特殊文字が<br/>適切にエスケープ?}
    Escape -->|Yes| OK
    Escape -->|No| Probe[最小ペイロードで<br/>実行可否確認]
    Probe --> NG[NG判定: タグ生成/実行成立]
```

## 調査手順

1. ZAP Historyから対象URL・パラメータ・メソッドを抽出する。
2. 安全なテスト文字列（`XSS_TEST_01`、`"><XSS_TEST_02>`、`<XSS_TEST_03>`）を1パラメータずつRequest Editorで投入する。
3. レスポンス本文を検索し、反映箇所の有無を確認する。
4. 反映があれば、文脈（HTML本文／HTML属性値／script内／イベント属性／Locationヘッダ）を分類する。
5. `<` `>` `"` `'` 等が適切にエスケープされているか確認する。
6. 危険文脈に入る場合のみ、最小ペイロードで実行可否を確認する（`alert`より`console.log`推奨）。
7. ZAP Alertが出た場合はEvidence/Attackを確認し、Request Editorで再送して再現性を確認する。

## コマンド例

```bash
# ZAP経由で安全文字列を投入
curl -k -x http://127.0.0.1:8080 \
  "https://example.com/search?q=XSS_TEST_01" \
  -o evidence/WA-01_reflect_body.html \
  -D evidence/WA-01_reflect_headers.txt

# レスポンス本文に反映されたか確認
grep -n 'XSS_TEST_01' evidence/WA-01_reflect_body.html

# POSTフォームの場合
curl -k -x http://127.0.0.1:8080 \
  -X POST https://example.com/search \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data 'q=XSS_TEST_01' \
  -o evidence/WA-01_post_body.html
```

## 判定

- OK: 反射が無い、もしくは反射しても全ての特殊文字が適切にエスケープされ危険文脈に入らない。
- NG: エスケープ不備で `<` `>` `"` 等が原文で出力される、または危険文脈（属性／script／イベント）で実行が成立する。
- N/A: 対象画面に外部入力を反映する箇所が存在しない。

## 証跡

対象URL、パラメータ、投入ペイロード、リクエスト、レスポンス本文の反映箇所抜粋、ZAP Alertの該当行、再現手順、必要に応じてスクリーンショットを保存する。

## 関連項目

- [WA-02 格納型XSS](./WA-02_格納型XSS.md)
- [WA-03 DOMベースXSS](./WA-03_DOMベースXSS.md)
- [WA-33 セキュリティヘッダ](../https-header/WA-33_セキュリティヘッダ.md)（CSP）
