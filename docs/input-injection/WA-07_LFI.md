# WA-07 LFI

## 概要
LFI(Local File Inclusion)は、外部入力によりサーバ内のローカルファイルを読み込み、実行または表示してしまう脆弱性である。

## 対象
- `page`、`template`、`include`、`view`、`lang` 等でファイル名を指定する機能
- PHP等のテンプレート切替、ヘルプ表示、多言語切替

## 手順
1. 正常なテンプレート切替やページ読込を確認する。
2. 許可リスト外のファイル名、相対パス、URLエンコード値を投入する。
3. エラー、本文差分、ローカルファイル断片の表示を確認する。

## コマンド例
```bash
curl -k -x http://127.0.0.1:8080 \
  "https://example.com/view?page=help" \
  -D evidence/WA-07_normal_headers.txt \
  -o evidence/WA-07_normal_body.html

curl -k -x http://127.0.0.1:8080 \
  "https://example.com/view?page=..%2F..%2F..%2Fetc%2Fhosts" \
  -D evidence/WA-07_test_headers.txt \
  -o evidence/WA-07_test_body.txt
```

## 判定
- OK: 許可された識別子のみ受け付け、任意ファイル読込ができない。
- NG: ローカルファイル内容、パス情報、includeエラーが取得できる。
- N/A: ファイル読込やテンプレート切替がない。

## 証跡
投入値、レスポンス本文抜粋、エラーメッセージ、再現手順を保存する。
