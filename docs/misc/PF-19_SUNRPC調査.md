# PF-19 SUNRPC調査

## 概要
SUNRPC調査では、`portmap`/`rpcbind` の公開有無、登録RPCサービス、NFSエクスポート状況を確認し、不要な公開や情報露出が無いかを確認する。

## 対象
- TCP/UDP 111(rpcbind/portmap)
- NFS関連ポート(2049 等)、登録RPCプログラム
- showmount による NFS エクスポート情報

## 調査手順
1. PF-01/PF-02 で 111 番ポートの開放有無を確認する。
2. `rpcinfo -p` で登録サービス一覧を取得する。
3. nmapの`rpcinfo`スクリプトで補完確認する。
4. NFSが登録されている場合、`showmount -e` でエクスポート対象を確認する。
5. インターネットから到達可能な場合は不要公開として記録する。

## コマンド例
```bash
nmap -sV -Pn -p 111 --script rpcinfo <target> -oA evidence/PF-19_rpc
rpcinfo -p <target> | tee evidence/PF-19_rpcinfo.txt
showmount -e <target> | tee evidence/PF-19_showmount.txt
```

## 判定
- OK: rpcbindが必要範囲にのみ公開され、不要RPCが登録されていない。NFSエクスポートは想定通り。
- NG: インターネットからrpcbindに到達可能、不要RPC登録、誰でもエクスポート閲覧・マウント可能なNFS共有がある。
- N/A: rpcbind/RPCサービスが公開されていない。

## 証跡
rpcinfo結果、nmap出力、showmount出力、対象IP・確認日時を保存する。
