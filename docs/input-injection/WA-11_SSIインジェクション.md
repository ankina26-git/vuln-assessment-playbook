# WA-11 SSIインジェクション

## 概要
SSIインジェクションは、入力値がServer Side Includesとして解釈され、サーバ側で意図しない命令が実行される脆弱性である。

## 対象
- `.shtml`、古いCMS、テンプレート出力、コメント表示
- 入力値がHTMLとして保存・表示される機能

## 手順
1. 入力値がHTMLに反映される箇所を確認する。
2. SSI構文が文字列として表示されるか、解釈されるか確認する。
3. 実行系SSIの確認は避け、日付表示等の低影響な構文に限定する。

## コマンド例
```bash
curl -k -x http://127.0.0.1:8080 \
  -X POST https://example.com/comment \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data 'body=%3C%21--%23echo%20var%3D%22DATE_LOCAL%22%20--%3E' \
  -D evidence/WA-11_headers.txt \
  -o evidence/WA-11_body.html
```

## 判定
- OK: SSI構文が無害化または拒否される。
- NG: SSI構文がサーバ側で評価される。
- N/A: SSIが使われていない、または入力値がSSI処理対象に入らない。

## 証跡
投入値、表示結果、対象URL、再現手順を保存する。
