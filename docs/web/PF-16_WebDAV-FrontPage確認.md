# PF-16 WebDAV/FrontPage確認

## 概要
WebDAV/FrontPage確認では、WebDAV拡張やFrontPage Server Extensionsが意図せず有効化され、ファイル書き込み・改ざんに悪用可能でないかを確認する。

## 対象
- HTTP系ポート全般
- WebDAVメソッド: `OPTIONS`、`PROPFIND`、`PUT`、`MKCOL`、`COPY`、`MOVE`、`DELETE`
- FrontPage痕跡: `/_vti_bin/`、`/_vti_inf.html`、`/_vti_pvt/`

## 調査手順
1. `OPTIONS` で許可メソッドを確認し、WebDAV系メソッドが含まれないか確認する。
2. `PROPFIND` で WebDAV 応答(207 Multi-Status)が返らないか確認する。
3. `_vti_inf.html` 等のFrontPage痕跡パスを確認する。
4. WebDAVが有効な場合、書き込み試行は事前合意で慎重に行う。
5. 認証要否と公開範囲を確認する。

## コマンド例
```bash
curl -I -X OPTIONS https://<target>/ | tee evidence/PF-16_options.txt
curl -X PROPFIND -H "Depth: 1" https://<target>/ | tee evidence/PF-16_propfind.txt
curl -sI https://<target>/_vti_inf.html
davtest -url https://<target>/ -directory dav_test
nmap -p 80,443 --script http-webdav-scan <target>
```

## 判定
- OK: WebDAV/FrontPageが無効、または必要時のみ認証付きで限定公開されている。
- NG: 不要なWebDAVが有効、`PUT`等の書き込み系メソッドが許可、FrontPage痕跡が公開されている。
- N/A: HTTP/HTTPSサービスが対象範囲にない。

## 証跡
OPTIONSレスポンス、PROPFIND応答、FrontPage痕跡確認結果、davtest出力を保存する。
