# PF-20 SMB調査

## 概要
SMB調査では、SMB/CIFSの公開有無、SMBv1有効、null session、共有列挙可否、署名要否、既知脆弱性候補(MS17-010等)を確認する。

## 対象
- TCP 139、445
- SMBプロトコルバージョン、共有一覧、署名設定、認証方式

## 調査手順
1. PF-01でSMBポートの開放有無を確認する。
2. nmapスクリプトでOS情報、プロトコル、共有、既知脆弱性候補を確認する。
3. `smbclient -L //target -N` で匿名(null session)による共有列挙が可能か確認する。
4. SMBv1有効・SMB署名未要求・ゲスト書き込み可能な共有が無いか確認する。
5. 既知脆弱性候補(MS17-010等)はnmapで判定し、追加実証は事前合意に従う。

## コマンド例
```bash
nmap -sV -Pn -p 139,445 \
  --script smb-protocols,smb-os-discovery,smb-security-mode,smb-enum-shares,smb-vuln-ms17-010 \
  -oA evidence/PF-20_smb <target>
smbclient -L //<target> -N | tee evidence/PF-20_smbclient_null.txt
```

## 判定
- OK: SMBが不要な場合は閉じ、必要時はSMBv2以上のみ・署名要求・認証必須・匿名共有なし。
- NG: SMBv1有効、null sessionで共有列挙可、ゲスト書き込み可、既知脆弱性候補が成立。
- N/A: SMBサービスが公開されていない。

## 証跡
nmap出力、smbclient結果、共有一覧、プロトコル・署名設定、対象IP・確認日時を保存する。
