# PF-11 DNS診断

## 概要
DNS診断では、DNSサーバの公開状況、再帰問い合わせ、ゾーン転送、バージョン露出を確認する。

## 対象
- UDP/TCP 53
- 権威DNS、キャッシュDNS、社内DNS

## 調査手順
1. PF-01/PF-02でDNSポートの開放有無を確認する。
2. 対象ドメインの権威DNSか、キャッシュDNSかを確認する。
3. 外部から再帰問い合わせが可能でないか確認する。
4. ゾーン転送が許可されていないか確認する。
5. `version.bind` 等で不要なバージョン情報が取得できないか確認する。
6. DNSSECやSPF/DMARC等は必要に応じて別途記録する。

## コマンド例
```bash
dig @<dns_server> example.com A
dig @<dns_server> google.com A
dig @<dns_server> AXFR example.com
nmap -sU -sT -Pn -p 53 --script dns-recursion,dns-zone-transfer -oA evidence/PF-11_dns <target>
```

## 判定
- OK: 権威DNSと再帰DNSが適切に分離され、ゾーン転送や不要な再帰がない。
- NG: 外部から再帰問い合わせ、ゾーン転送、詳細バージョン取得が可能である。
- N/A: DNSサービスが公開されていない。

## 証跡
dig結果、nmap結果、対象DNSサーバ、確認したドメインを保存する。
