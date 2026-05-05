# PF-17 Proxy調査

## 概要
Proxy調査では、対象Webサーバが第三者から踏み台プロキシとして利用可能でないか確認する。オープンプロキシは外部攻撃の踏み台として悪用される。

## 対象
- HTTP/HTTPSポート
- `CONNECT`メソッド経由のトンネリング
- 絶対URI形式リクエストでの中継動作
- リバースプロキシ設定の意図しない外部中継

## 調査手順
1. `CONNECT <外部ホスト>:443` を送り、応答が `200` 系で返らないか確認する。
2. 絶対URI形式 `GET http://<外部>/ HTTP/1.1` を送り、外部応答が中継されないか確認する。
3. リバースプロキシのパスやパラメータ経由で任意外部URLに到達できないか確認する。
4. SSRF的にリクエストを内部・外部に転送する挙動が無いか確認する。
5. 中継成立時は速報判断する。

## コマンド例
```bash
curl -v -x http://<target>:80 https://example.com/ -o /dev/null \
  2>&1 | tee evidence/PF-17_absolute_uri.txt
curl -v -X CONNECT --proxy http://<target>:80 https://example.com:443/ \
  2>&1 | tee evidence/PF-17_connect.txt
nmap -p 80,8080,3128 --script http-open-proxy <target>
```

## 判定
- OK: `CONNECT`、絶対URI、リバースプロキシ転送いずれも外部中継しない。
- NG: 任意外部ホストに対し中継が成立する、または特定外部URLへ到達可能。
- N/A: HTTP/HTTPSサービスが対象範囲にない。

## 証跡
CONNECT試行ログ、絶対URIリクエスト/レスポンス、nmap出力、対象ホスト・ポートを保存する。
