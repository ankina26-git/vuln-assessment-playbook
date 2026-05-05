# WA-10 XMLインジェクション

## 概要
XMLインジェクションは、XML入力やXML生成処理に不正な構造を混入させ、解析エラー、値改ざん、XXE等につながる脆弱性である。

## 対象
- XML API、SOAP、SAML、設定インポート、ファイルアップロード
- XML形式で保存、送信、連携する機能

## 手順
1. XMLを受け取るリクエストをZAPで取得する。
2. タグ、属性、特殊文字を最小限変更して送信する。
3. パースエラー、値の上書き、外部実体参照の可否を確認する。
4. 外部通信やファイル読込を伴う確認は許可範囲を確認する。

## コマンド例
```bash
curl -k -x http://127.0.0.1:8080 \
  -X POST https://example.com/api/xml \
  -H 'Content-Type: application/xml' \
  --data '<root><name>XML_TEST_01</name></root>' \
  -D evidence/WA-10_headers.txt \
  -o evidence/WA-10_body.xml
```

## 判定
- OK: 不正XMLが拒否され、外部実体や構造改ざんが成立しない。
- NG: XML構造の改ざん、外部参照、詳細な解析エラーが発生する。
- N/A: XML入力がない。

## 証跡
XMLリクエスト、レスポンス、エラー、サーバ挙動を保存する。
