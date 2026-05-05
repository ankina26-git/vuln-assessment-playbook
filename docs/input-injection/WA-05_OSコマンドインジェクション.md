# WA-05 OSコマンドインジェクション

## 概要
OSコマンドインジェクションは、アプリケーションが外部入力をOSコマンドへ連結し、意図しないコマンド実行が可能になる脆弱性である。

## 対象
- ping、nslookup、traceroute、圧縮、変換、バックアップ等を実行する機能
- ファイル名、ホスト名、IPアドレス、パスを入力する機能
- 管理画面、運用者向け機能、API

## 手順
1. ZAPで対象リクエストを特定する。
2. 1パラメータずつ、通常値とテスト値のレスポンス差分を確認する。
3. エラー、応答遅延、出力混入、ステータス差分を記録する。
4. 成立可能性が高い場合は、追加確認前に速報判断する。

## コマンド例
```bash
curl -k -x http://127.0.0.1:8080 \
  "https://example.com/tool?host=127.0.0.1" \
  -D evidence/WA-05_normal_headers.txt \
  -o evidence/WA-05_normal_body.txt

curl -k -x http://127.0.0.1:8080 \
  "https://example.com/tool?host=127.0.0.1%3Becho%20CMD_TEST_01" \
  -D evidence/WA-05_test_headers.txt \
  -o evidence/WA-05_test_body.txt
```

## 判定
- OK: メタ文字が無害化され、コマンド実行の兆候がない。
- NG: 入力値により追加コマンドの出力、遅延、エラー差分が発生する。
- N/A: OSコマンド実行系の入力点がない。

## 証跡
リクエスト、レスポンス、差分、投入値、対象機能、実行時刻を保存する。
