# PF-13 Webスキャン

## 概要
Webスキャンでは、自動スキャナで既知の設定ミス、古いコンポーネント、既知CVE候補をWebアプリケーション層で網羅的に検出する。検出結果は手動確認の起点として扱う。

## 対象
- 公開Webサービス全般
- HTTPおよびHTTPS入口

## 調査手順
1. スコープ・許可範囲・実施可能時間帯を再確認する。
2. アクティブスキャンや認証試行は事前合意に従う。
3. 軽負荷モードからスキャンを開始し、応答悪化時は中断する。
4. `nikto`、`nuclei`、`zap-baseline` 等で網羅的に検出する。
5. 検出結果はそのまま指摘とせず、各WA項目の手順で再現確認する。

## コマンド例
```bash
nikto -h https://<target>/ -o evidence/PF-13_nikto.txt
nuclei -u https://<target>/ -severity medium,high,critical -o evidence/PF-13_nuclei.txt
zap-baseline.py -t https://<target>/ -r evidence/PF-13_zap_baseline.html
```

## 判定
- OK: スキャナで既知の中以上の問題候補が検出されない。
- NG: 既知CVE、古いコンポーネント、デフォルト設定露出等の検出があり、再現確認で成立する。
- N/A: Webサービスが対象範囲にない。

## 証跡
スキャナ生ログ、レポート、対象URL、実行時刻、使用辞書・テンプレートを保存する。
