# PF-22 NTP調査

## 概要
NTP調査では、NTPサービスの公開有無、`monlist`等のリフレクション/アンプリフィケーション攻撃に悪用可能な機能の有無、バージョン情報露出を確認する。

## 対象
- UDP 123(NTP)
- `monlist`、`version`、`peers`等のNTPコントロールクエリ
- ntpd/chronyのバージョン情報

## 調査手順
1. PF-02でUDP/123の応答有無を確認する。
2. nmapまたは`ntpq`で`monlist`応答有無を確認する。
3. `version`問い合わせでバージョン情報露出を確認する。
4. `noquery`/`limited`等の制限設定が有効か応答パターンで推定する。
5. インターネット公開の必要性を確認する。

## コマンド例
```bash
nmap -sU -Pn -p 123 --script ntp-monlist,ntp-info <target> \
  -oA evidence/PF-22_ntp
ntpq -c rv <target> | tee evidence/PF-22_ntpq_rv.txt
ntpdc -c monlist <target> | tee evidence/PF-22_monlist.txt
```

## 判定
- OK: 公開不要時は閉じ、必要時は`monlist`無効・`noquery`設定済み・最新版で運用。
- NG: `monlist`応答あり、バージョン露出、`noquery`未設定でクエリ応答が広く露出。
- N/A: NTPサービスが公開されていない。

## 証跡
nmap出力、ntpq/ntpdc結果、monlist応答有無、対象IP・確認日時を保存する。
