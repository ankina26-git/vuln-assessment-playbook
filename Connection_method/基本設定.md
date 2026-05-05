# base_settings.md
# ZAP + Firefox 基本設定手引書（診断前の共通セッティング）

このドキュメントは、接続方式に関しては記載していません。 
接続方式は以下を参照：
- `ssh_direct_connection.md`
- `wireguard_connection.md`

本手順のゴール：
- Firefox の通信が **ZAP を必ず通る**
- HTTPS も ZAP で観測できる（必要なら復号できる）
- 本番影響を抑えるために **レート制御／安全設定** を先に入れる

---

## 0. 前提

- 実施は **事前合意（対象／時間帯／診断元IP／手法）** の範囲内で行う
- ZAP は基本「受動＋手動中心」→ 必要に応じて小さく能動へ

---

## 1. 用意するもの

- ZAP（Desktop）
- Firefox
- （必要時）踏み台SOCKS（`ssh -N -D`）またはVPN（WireGuard/OpenVPN）

---

## 2. ZAP の初期設定（最初にやる）
- ZAPインストール
    https://www.zaproxy.org/download/
    必要なOSを選んでインストールしてください。
- その後ライセンス契約について承諾
- インストール形式に標準インストール
- セットアップ完了

### 2.1 ZAPのセッティング
- ローカル・プロキシ設定
    ツール > オプションから左メニューのネットワーク > ローカルサーバー・プロキシを選択
    (ZAPのバージョンによってはこの項目は若干変わっているかもしれない)
    メインプロキシのアドレスを"localhost"・ポートを好きなポート"57777"に変更
    セキュリティプロトコルから"TLS1.2"と"TLS1.3"にチェックが入っているか
    ALPNが有効になっているか
    モードがAPIとプロキシになっているか

- サーバー証明書
    ツール > オプション > ネットワーク > サーバー証明書
    ルートCA証明書　有効日時365 PEMから証明をインポート

### 2.2 firefoxのセッティング
- Firefoxのインストール
    https://www.firefox.com/ja/browsers/desktop/

- アドオン拡張FoxyProxy-Standardのインストール
    https://addons.mozilla.org/ja/firefox/addon/foxyproxy-standard

- firefoxの設定
    設定 > プライバシーとセキュリティ >  「セキュリティ」セッションの証明書の表示 > 証明書マネージャーの証明局証明書 > インポート
    ZAPで出した証明書をインポートする
