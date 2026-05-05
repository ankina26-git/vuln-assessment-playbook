# PF-21 SNMP調査

## 概要
SNMP調査では、SNMPサービスの公開有無、デフォルトcommunity文字列、SNMPv1/v2cでの情報取得可否、書き込みアクセス可否を確認する。

## 対象
- UDP 161(SNMP)、UDP 162(SNMP Trap)
- community文字列(public、private、その他)
- SNMPバージョン(v1、v2c、v3)

## 調査手順
1. PF-02でUDP/161の応答有無を確認する。
2. `public`、`private`等の代表的なcommunityで`snmpwalk`を試行する。
3. 応答が得られた場合、システム情報、ARP、ルーティング、プロセス等の情報露出範囲を確認する。
4. SNMPv3対応とv1/v2c無効化の可否を確認する。
5. 書き込み(SET)試行は事前合意で慎重に判断する。

## コマンド例
```bash
nmap -sU -Pn -p 161 --script snmp-info,snmp-brute <target> \
  -oA evidence/PF-21_snmp
snmpwalk -v2c -c public <target> system | tee evidence/PF-21_snmpwalk_public.txt
snmpwalk -v2c -c private <target> system | tee evidence/PF-21_snmpwalk_private.txt
onesixtyone -c communities.txt <target> | tee evidence/PF-21_onesixtyone.txt
```

## 判定
- OK: 公開不要時は閉じ、必要時はSNMPv3のみで認証・暗号化が有効。
- NG: `public`/`private`等のデフォルトcommunityで情報取得可、SNMPv1/v2cでインターネット公開、書き込みアクセス可。
- N/A: SNMPサービスが公開されていない。

## 証跡
snmpwalk結果、community確認結果、nmap出力、対象IP・確認日時を保存する。
