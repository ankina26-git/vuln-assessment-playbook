# WA-08 RFI

## 概要
RFI(Remote File Inclusion)は、外部URLを指定してリモートファイルを読み込ませる脆弱性である。

## 対象
- `url`、`template`、`include`、`feed`、`callback` 等でURLを指定する機能
- 外部コンテンツ取得、RSS取得、URLプレビュー機能

## 手順
1. URL入力を受ける機能を洗い出す。
2. 許可ドメイン外URLを指定したときの挙動を確認する。
3. サーバ側から外部へアクセスする兆候、エラー、本文反映を確認する。
4. 外部受信サーバを使う確認は許可されている場合のみ実施する。

## コマンド例
```bash
curl -k -x http://127.0.0.1:8080 \
  "https://example.com/import?url=https%3A%2F%2Fexample.net%2Ftest.txt" \
  -D evidence/WA-08_test_headers.txt \
  -o evidence/WA-08_test_body.txt
```

## 判定
- OK: 許可済みURLまたは固定IDのみ受け付ける。
- NG: 任意外部URLの内容を取得、実行、表示できる。
- N/A: 外部URL読込機能がない。

## 証跡
指定URL、レスポンス、サーバ側アクセス確認結果、エラー内容を保存する。
