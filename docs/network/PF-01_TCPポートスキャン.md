# PF-01 TCPポートスキャン（TCP Port Scanning）

## 用語

| 略語 | 正式名 | 説明 |
|------|--------|------|
| PF | Platform Assessment | プラットフォーム診断（ネットワーク・ミドルウェア層の診断） |
| TCP | Transmission Control Protocol | コネクション型の信頼性ある通信プロトコル |
| SYN | Synchronize | TCP接続開始時に送るフラグ。SYNスキャンはこのパケットのみで応答を見る |
| RST | Reset | TCP接続を強制切断するフラグ。閉じているポートからの応答に使われる |
| FQDN | Fully Qualified Domain Name | 完全修飾ドメイン名（例: www.example.com） |
| nmap | Network Mapper | ポートスキャン・サービス検出ツール |
| `-Pn` | Ping skip option | ICMP応答無し環境でも対象を生存とみなしてスキャンするnmapオプション |

## 概要

TCPポートスキャンは、対象ホストで外部から到達可能なTCPサービス（開放ポート）を把握し、不要公開や想定外サービスの有無を確認する作業である。後続の各サービス診断（PF-06以降）の前提となる。

## 対象

- 診断範囲に含まれるグローバルIP、FQDN、内部IP
- TCP 1-65535の全ポート（必要時）、または上位1000ポート（初期確認時）

## スキャン構成

```mermaid
flowchart LR
    EP[診断端末<br/>nmap実行]
    subgraph TGT[対象ホスト]
      direction TB
      P22[TCP/22 SSH]
      P80[TCP/80 HTTP]
      P443[TCP/443 HTTPS]
      Px[TCP/その他]
    end
    EP -- "SYN" --> TGT
    TGT -- "SYN/ACK<br/>(開放) または<br/>RST(閉鎖)" --> EP
```

## 調査フロー

```mermaid
flowchart TD
    A[対象IP・レート・時間帯を<br/>合意条件と照合] --> B[上位ポートで軽量スキャン]
    B --> C{応答傾向OK?}
    C -->|応答多・フィルタ少| D[全TCPポート低レートで補強]
    C -->|フィルタ多・タイムアウト| E[再試行条件変更<br/>送信元・速度・タイミング]
    D --> F[開放ポートにサービス検出]
    E --> F
    F --> G[想定一覧と差分確認]
    G --> H[判定・証跡保存]
```

## 調査手順

1. 対象IP、時間帯、送信元IP、レート上限を事前合意内容と照合する。
2. 上位1000ポート程度の軽量スキャンで応答傾向を確認する。
3. 必要に応じて全TCPポートを低レートで確認する。
4. 開放ポートに対しサービス名・バージョン推定・バナーを取得する。
5. フィルタリングやタイムアウトが多い場合、再試行条件（送信元・速度・タイミング）を変えて差分確認する。
6. 想定外ポートは深掘りせず、所有者確認用に記録する。

## コマンド例

```bash
# 上位1000ポートで初期確認
nmap -sS -Pn --top-ports 1000 --reason --open \
  -oA evidence/PF-01_top_ports <target>

# 全TCPポートを低レートでスキャン
nmap -sS -Pn -p- --min-rate 1000 \
  -oA evidence/PF-01_all_tcp <target>

# 開放ポートに対しサービス・バージョン検出
nmap -sV -Pn -p <ports> \
  -oA evidence/PF-01_service <target>
```

## 判定

- OK: 公開ポートが事前想定と一致し、不要サービスがない。
- NG: 想定外の管理ポート、危険サービス、不要公開ポートがある。
- N/A: TCPで到達できる対象ホストが存在しない。

## 証跡

スキャン結果（nmapの`.nmap` `.gnmap` `.xml`全形式）、対象IP、実施時刻、開放ポート一覧、想定との差分を保存する。

## 関連項目

- [PF-02 UDPポートスキャン](./PF-02_UDPポートスキャン.md)
- [PF-04 OS推測](./PF-04_OS推測.md)
- [PF-23 バックドアポート調査](../misc/PF-23_バックドアポート調査.md)
