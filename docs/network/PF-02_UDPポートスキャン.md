# PF-02 UDPポートスキャン

## 概要
UDPポートスキャンでは、DNS、NTP、SNMP等のUDPサービス公開状況を確認する。UDPは誤判定が出やすいため、結果は個別確認する。

## 対象
- 診断範囲に含まれるIP
- DNS、NTP、SNMP、IKE、TFTP等の代表的UDPポート

## 調査手順
1. 対象とレート上限を確認し、業務影響が低い時間帯で実施する。
2. 代表的UDPポートを低レートでスキャンする。
3. `open|filtered` は確定扱いせず、サービス別の問い合わせで再確認する。
4. 応答があるポートは、バナーやプロトコル応答を取得する。
5. DNSリフレクション、NTP monlist、SNMP public等は各個別項目で深掘りする。

## コマンド例
```bash
nmap -sU -Pn --top-ports 100 -oA evidence/PF-02_udp_top <target>
nmap -sU -Pn -p 53,69,123,161,500,4500 -oA evidence/PF-02_udp_common <target>
```

## 判定
- OK: UDP公開サービスが想定範囲内で、不要公開がない。
- NG: 想定外のUDPサービス、増幅攻撃に悪用され得る設定がある。
- N/A: UDP到達性のある対象ホストがない。

## 証跡
UDPスキャン結果、個別確認結果、対象IP、ポート、応答内容を保存する。
