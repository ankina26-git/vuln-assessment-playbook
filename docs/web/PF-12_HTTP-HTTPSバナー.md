# PF-12 HTTP/HTTPSバナー

## 概要
HTTP/HTTPSバナー調査では、Webサーバ製品名、バージョン、ミドルウェア、フレームワーク等の情報がレスポンスヘッダやエラーページから過剰に露出していないか確認する。

## 対象
- TCP/80、443、8080、8443等のHTTP系ポート
- `Server`、`X-Powered-By`、`X-AspNet-Version`、`X-Generator` 等のレスポンスヘッダ
- エラーページ、ディレクトリ表示、デフォルトページのフッタ表示

## 調査手順
1. PF-01でWebポートの開放有無を確認する。
2. HTTPおよびHTTPSのトップ、404、エラーページに対しヘッダを取得する。
3. `Server`、`X-Powered-By`等の製品名・バージョン露出を記録する。
4. デフォルトページや管理画面が露出していないか確認する。
5. `whatweb`等で利用フレームワーク・CMSを推定する。

## コマンド例
```bash
curl -I https://<target>/ | tee evidence/PF-12_head_root.txt
curl -sI https://<target>/notfound-$RANDOM | tee evidence/PF-12_head_404.txt
nmap -sV -Pn -p 80,443 --script http-server-header,http-title <target>
whatweb -a 3 https://<target>/
```

## 判定
- OK: 製品名のみ、もしくは情報露出なし。バージョンは秘匿されている。
- NG: 製品名と詳細バージョンが露出する、デフォルトページや管理画面が公開されている。
- N/A: HTTP/HTTPSサービスが対象範囲にない。

## 証跡
レスポンスヘッダ、エラーページ、whatweb結果、対象URL・確認日時を保存する。
