# 脆弱性診断の実運用方法

## 0. 目的
このドキュメントは、Webアプリケーション診断およびプラットフォーム診断を実案件で実施する際の運用手順をまとめたものである。  
個別の診断観点は以下の一覧および項目別手順を参照する。

- Webアプリケーション診断: [WA_diagnostic_items.md](./WA_diagnostic_items.md)
- プラットフォーム診断: [PF_diagnostic_items.md](./PF_diagnostic_items.md)
- 接続方式: [base_settings.md](../Connection_method/base_settings.md)

---

## 1. 全体フロー

```mermaid
flowchart TD
  A["脆弱性診断運用"] --> B["1. 事前確認"]
  B --> B1["スコープ確認"]
  B --> B2["連絡体制確認"]
  B --> B3["作業時間・停止条件確認"]

  A --> C["2. 環境準備"]
  C --> C1["診断端末・作業ディレクトリ準備"]
  C --> C2["VPN / SSH / WireGuard 接続確認"]
  C --> C3["ZAP・ブラウザ・nmap等の設定"]

  A --> D["3. 初期調査"]
  D --> D1["Web: 画面・入力点・認証状態の整理"]
  D --> D2["PF: 到達性・公開ポート・サービス確認"]
  D --> D3["対象項目の選定"]

  A --> E["4. 診断実施"]
  E --> E1["Webアプリケーション診断"]
  E1 --> E1a["ZAPで通常操作を記録"]
  E1 --> E1b["入力点ごとに手動確認"]
  E1 --> E1c["Alertの再現性確認"]
  E --> E2["プラットフォーム診断"]
  E2 --> E2a["TCP / UDPスキャン"]
  E2 --> E2b["サービス別設定確認"]
  E2 --> E2c["WebサービスをWA対象へ連携"]

  A --> F["5. 判定整理"]
  F --> F1["OK / NG / N/A / 保留を整理"]
  F --> F2["影響・発生条件・再現性を確認"]
  F --> F3["重複指摘を統合"]

  A --> G["6. 報告"]
  G --> G1["再現手順・証跡を整理"]
  G --> G2["影響と推奨対策を記載"]
  G --> G3["重要事項は速報"]

  A --> H["7. 再診断"]
  H --> H1["初回と同条件で確認"]
  H --> H2["修正済み / 未修正 / 一部修正を判定"]
  H --> H3["残存リスクを整理"]
```

| フェーズ | 実施内容 | 主な成果物 |
|----------|----------|------------|
| 1. 事前確認 | スコープ、許可、連絡先、作業時間、接続方式を確定する | 診断計画、対象一覧、連絡体制 |
| 2. 環境準備 | 診断端末、ツール、プロキシ、VPN/SSH、記録先を準備する | 接続確認結果、ツール設定 |
| 3. 初期調査 | 対象の到達性、画面遷移、認証、サービス公開状況を把握する | サイトマップ、ポート一覧 |
| 4. 診断実施 | 診断項目ごとにツール確認と手動確認を行う | 証跡、再現手順、判定メモ |
| 5. 判定整理 | 検出事項の再現性、影響、発生条件、重複を整理する | 指摘候補一覧 |
| 6. 報告 | リスク、再現手順、影響、推奨対策を報告する | 診断報告書、証跡一式 |
| 7. 再診断 | 修正内容を確認し、残存リスクを整理する | 再診断結果 |

---

## 2. 事前確認

### 2.1 スコープ確認
診断開始前に、少なくとも以下を明文化する。

- 対象システム名
- 対象URL、IPアドレス、FQDN、サブドメイン
- 診断対象外の画面、機能、時間帯
- Webアプリケーション診断、プラットフォーム診断の実施有無
- 認証要否と利用するテストアカウント
- 本番環境、ステージング環境、検証環境の区別
- 診断元IPアドレス
- 負荷をかける診断、認証試行、ディレクトリ探索、ポートスキャンの許可範囲

対象外が曖昧な場合は診断を開始しない。特に、他社クラウド、CDN、外部SaaS、決済、メール送信、SMS送信、実データ更新を伴う機能は事前合意を必須とする。

### 2.2 連絡体制
診断中に障害、アラート、重要脆弱性を検知した場合に備え、以下を確定する。

- 診断開始、終了、日次報告の連絡先
- 緊急連絡先
- 作業停止を判断できる責任者
- 障害発生時の切り分け担当
- 重要脆弱性を速報する条件

### 2.3 作業時間と停止条件
以下の条件に該当した場合は、診断を一時停止して関係者へ連絡する。

- 対象サービスの応答が著しく悪化した
- 認証ロック、アカウント停止、WAFブロックが発生した
- 予期しないデータ登録、更新、削除が発生した
- 管理者権限、個人情報、機密情報など重大な影響につながる可能性を確認した
- 合意していない対象にリクエストが送信される可能性がある

---

## 3. 環境準備

### 3.1 診断端末
診断端末では、案件ごとに作業ディレクトリを分離する。

推奨ディレクトリ構成:

```text
案件名/
  00_scope/
  01_connection/
  02_recon/
  03_zap/
  04_evidence/
  05_findings/
  06_report/
```

保存するファイルには、日付、対象、診断項目ID、連番を含める。

例:

```text
2026-05-04_example.com_WA-01_001_request.txt
2026-05-04_example.com_WA-01_001_response.txt
2026-05-04_example.com_WA-01_001_screenshot.png
```

### 3.2 接続確認
接続方式に応じて、以下を確認する。

- VPN、WireGuard、SSH踏み台などの接続可否
- 診断元IPが合意済みのIPと一致していること
- DNS解決結果
- HTTP/HTTPSの到達性
- 対象外セグメントへ到達していないこと

接続手順は `Connection_method/` 配下を参照する。

### 3.3 ツール準備
案件ごとにツール設定と出力先を分ける。

- OWASP ZAP
  - セッションファイルを案件別に保存する
  - ブラウザをZAPプロキシ経由にする
  - スコープに対象URLのみ登録する
  - 自動スキャンやアクティブスキャンは許可範囲を確認してから実行する
- ブラウザ
  - 診断専用プロファイルを使う
  - 拡張機能、キャッシュ、Cookieの混在を避ける
- nmap等のネットワークツール
  - 実行対象、ポート範囲、速度、UDP有無を事前合意に合わせる
  - 実行ログを保存する

---

## 4. 初期調査

### 4.1 Webアプリケーション
通常操作で対象を巡回し、診断対象の画面と入力点を整理する。

- ログイン前画面
- ログイン後画面
- 権限別画面
- 検索、登録、更新、削除、アップロード、ダウンロード機能
- API呼び出し
- リダイレクト、外部リンク、メール送信など外部影響がある機能

記録項目:

| 項目 | 記録内容 |
|------|----------|
| 画面ID | 報告書で参照するための連番 |
| URL | クエリを含む対象URL |
| メソッド | GET / POST / PUT / DELETE 等 |
| 認証 | 不要 / 一般ユーザー / 管理者 等 |
| 入力点 | パラメータ、フォーム、JSONキー、ヘッダ |
| 状態変更 | あり / なし |
| 備考 | 実施上の注意、対象外条件 |

### 4.2 プラットフォーム
合意済み範囲で到達性と公開サービスを確認する。

- ICMP応答
- TCP/UDPポート
- サービスバナー
- TLS設定
- DNS、SMTP、SSH、FTP、SMBなどの公開有無

公開サービスの確認後、[PF_diagnostic_items.md](./PF_diagnostic_items.md) に沿って対象項目を決める。

---

## 5. 診断実施

### 5.1 実施方針
診断は「ツール検出」と「手動確認」を分けて扱う。

- ツール検出
  - 網羅性を補助する
  - アラートはそのまま確定指摘にしない
  - Evidence、Attack、リクエスト、レスポンスを確認する
- 手動確認
  - 再現性、影響、発生条件を確認する
  - 本番影響がある操作は必要最小限にする
  - 危険な実行確認より、成立条件の確認を優先する

### 5.2 Webアプリケーション診断
Webアプリケーション診断は、以下の順序で進める。

1. ZAPで通常操作を記録し、サイトマップを作成する
2. 対象URLと入力点を台帳化する
3. [WA_diagnostic_items.md](./WA_diagnostic_items.md) から対象項目を選定する
4. 項目別手順に沿って、1入力点ずつ確認する
5. ZAP Alertが出た場合は、Request Editor等で再送して再現性を確認する
6. 影響が大きい可能性がある場合は、追加確認前に関係者へ連絡する

手動確認時の原則:

- 1回の確認で変更する条件は1つにする
- ペイロードは最小限にする
- 登録、更新、削除、メール送信、外部連携を伴う機能ではテストデータのみを使う
- 管理者権限取得、データ抽出、永続的な改ざんにつながる確認は、速報後に実施可否を判断する

### 5.3 プラットフォーム診断
プラットフォーム診断は、以下の順序で進める。

1. 対象IP、FQDN、ポート範囲を確認する
2. ICMPやDNSで到達性を確認する
3. TCPスキャンを実施する
4. 許可されている場合のみUDPスキャンを実施する
5. 公開サービスごとにバナー、設定、認証方式、既知の危険設定を確認する
6. Webサービスがある場合は、Webアプリケーション診断の対象に追加する

スキャン時の原則:

- 対象リストをファイル化し、実行前に再確認する
- オプション、開始時刻、終了時刻、標準出力を保存する
- 速度やリトライを過度に上げない
- UDP、大量ポート、認証試行、ディレクトリ探索は事前合意に従う

### 5.4 実際の手順とコマンド例
以下は、合意済みの対象に対して診断員が実行するコマンド例である。  
`example.com`、`192.0.2.10`、ポート番号、保存先は案件ごとに置き換える。

#### 5.4.1 作業ディレクトリと対象リストを準備する

```bash
PROJECT=example-assessment
DATE=$(date +%F)

mkdir -p "$PROJECT"/{00_scope,01_connection,02_recon,03_zap,04_evidence,05_findings,06_report}
printf '%s\n' example.com > "$PROJECT/00_scope/targets_fqdn.txt"
printf '%s\n' 192.0.2.10 > "$PROJECT/00_scope/targets_ip.txt"
```

対象リストには、合意済みのFQDN、IPアドレスのみを記載する。ワイルドカード、推測したサブドメイン、隣接IPレンジは、明示的に許可されている場合のみ追加する。

#### 5.4.2 診断元と接続状態を確認する

```bash
curl -s https://ifconfig.me | tee "$PROJECT/01_connection/${DATE}_source_ip.txt"
dig +short A example.com | tee "$PROJECT/01_connection/${DATE}_dns_a_example.com.txt"
dig +short AAAA example.com | tee "$PROJECT/01_connection/${DATE}_dns_aaaa_example.com.txt"
```

HTTP/HTTPSの到達性は、まずヘッダ取得で確認する。

```bash
curl -k -I --max-time 10 https://example.com/ \
  | tee "$PROJECT/01_connection/${DATE}_https_head_example.com.txt"
```

TLS証明書の概要を確認する。

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null \
  | tee "$PROJECT/02_recon/${DATE}_tls_s_client_example.com_443.txt"
```

#### 5.4.3 プラットフォーム診断の初期確認
TCPの公開ポート確認例。`-Pn` はICMP応答がない環境でも確認するために使う。速度やポート範囲は合意条件に合わせる。

```bash
nmap -Pn --top-ports 1000 --open --reason \
  -oA "$PROJECT/02_recon/${DATE}_nmap_tcp_top1000" \
  -iL "$PROJECT/00_scope/targets_ip.txt"
```

公開ポートが判明した後、対象ポートを絞ってサービス情報を確認する。

```bash
nmap -Pn -sV -sC -p 22,80,443 \
  -oA "$PROJECT/02_recon/${DATE}_nmap_service_22_80_443" \
  -iL "$PROJECT/00_scope/targets_ip.txt"
```

UDPスキャンは負荷や検知影響が出やすいため、許可されている場合のみ低速・限定ポートで実施する。

```bash
nmap -Pn -sU -p 53,123,161 --max-retries 2 --host-timeout 10m \
  -oA "$PROJECT/02_recon/${DATE}_nmap_udp_limited" \
  -iL "$PROJECT/00_scope/targets_ip.txt"
```

#### 5.4.4 Webアプリケーション診断の初期確認
ZAPを `127.0.0.1:8080` で起動し、curlもZAP経由にしてリクエストを残す。

```bash
curl -k -x http://127.0.0.1:8080 -I https://example.com/ \
  | tee "$PROJECT/03_zap/${DATE}_zap_proxy_head_example.com.txt"
```

画面やAPIのレスポンスを、ヘッダと本文に分けて保存する。

```bash
curl -k -x http://127.0.0.1:8080 \
  -D "$PROJECT/04_evidence/${DATE}_WA-recon_example.com_headers.txt" \
  -o "$PROJECT/04_evidence/${DATE}_WA-recon_example.com_body.html" \
  https://example.com/
```

ログインが必要な画面では、ブラウザでログインしてZAPに履歴を残す。curlで再現する場合は、診断用Cookieのみを使い、保存ファイルを案件内に限定する。

```bash
curl -k -x http://127.0.0.1:8080 \
  -b "$PROJECT/03_zap/cookies.txt" \
  -c "$PROJECT/03_zap/cookies.txt" \
  -D "$PROJECT/04_evidence/${DATE}_WA-auth_headers.txt" \
  -o "$PROJECT/04_evidence/${DATE}_WA-auth_body.html" \
  https://example.com/member/
```

#### 5.4.5 入力点ごとの再現確認
ZAP Alertや手動確認で気になる入力点が見つかった場合は、1パラメータずつ条件を変えて再送する。

GETパラメータの確認例:

```bash
curl -k -x http://127.0.0.1:8080 \
  -D "$PROJECT/04_evidence/${DATE}_WA-01_search_headers.txt" \
  -o "$PROJECT/04_evidence/${DATE}_WA-01_search_body.html" \
  "https://example.com/search?q=XSS_TEST_01"
```

POSTフォームの確認例:

```bash
curl -k -x http://127.0.0.1:8080 \
  -X POST https://example.com/search \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data 'q=XSS_TEST_01&category=all' \
  -D "$PROJECT/04_evidence/${DATE}_WA-01_post_headers.txt" \
  -o "$PROJECT/04_evidence/${DATE}_WA-01_post_body.html"
```

JSON APIの確認例:

```bash
curl -k -x http://127.0.0.1:8080 \
  -X POST https://example.com/api/search \
  -H 'Content-Type: application/json' \
  --data '{"q":"XSS_TEST_01","category":"all"}' \
  -D "$PROJECT/04_evidence/${DATE}_WA-api_headers.txt" \
  -o "$PROJECT/04_evidence/${DATE}_WA-api_body.json"
```

レスポンス内に投入値が反映されたか確認する。

```bash
grep -n 'XSS_TEST_01' "$PROJECT/04_evidence/${DATE}_WA-01_search_body.html" \
  | tee "$PROJECT/04_evidence/${DATE}_WA-01_search_reflection.txt"
```

#### 5.4.6 HTTPヘッダ・TLSの確認
HTTPレスポンスヘッダを保存し、セキュリティヘッダやサーバ情報を確認する。

```bash
curl -k -I https://example.com/ \
  | tee "$PROJECT/04_evidence/${DATE}_WA-33_security_headers.txt"
```

TLSバージョンや証明書の確認は、`openssl s_client` の結果を証跡として保存する。

```bash
openssl s_client -tls1_2 -connect example.com:443 -servername example.com </dev/null \
  | tee "$PROJECT/04_evidence/${DATE}_WA-30_tls12_example.com.txt"
```

古いTLSバージョンの確認は、対象側への影響は小さいが、誤解を避けるため報告書には「接続可否」「証跡」「確認コマンド」をセットで記載する。

```bash
openssl s_client -tls1 -connect example.com:443 -servername example.com </dev/null \
  | tee "$PROJECT/04_evidence/${DATE}_WA-30_tls10_example.com.txt"
```

#### 5.4.7 証跡を整理する
診断項目IDごとに証跡を一覧化する。

```bash
find "$PROJECT/04_evidence" -type f | sort \
  | tee "$PROJECT/05_findings/${DATE}_evidence_index.txt"
```

指摘候補ごとに、対象、条件、判定、証跡ファイルをメモする。

```text
ID: WA-01
対象: https://example.com/search?q=
判定: OK / NG / N/A / 保留
条件: q に XSS_TEST_01 を投入
根拠: レスポンス本文に反射あり、HTMLエスケープあり
証跡:
  - 04_evidence/2026-05-04_WA-01_search_headers.txt
  - 04_evidence/2026-05-04_WA-01_search_body.html
  - 04_evidence/2026-05-04_WA-01_search_reflection.txt
```

---

## 6. 証跡管理

### 6.1 保存する証跡
検出事項の有無にかかわらず、判定根拠を残す。

- 対象URL、IP、ポート
- 実施日時
- 実施者
- 診断項目ID
- リクエスト
- レスポンス
- ツール出力
- スクリーンショット
- 再現手順
- 判定理由

### 6.2 証跡の扱い
証跡にはCookie、認証情報、個人情報、機密情報が含まれる場合がある。保存、共有、報告書転記時は以下を徹底する。

- Cookie、トークン、パスワードは必要に応じてマスクする
- 個人情報や機密情報は、脆弱性の説明に必要な最小範囲のみ記載する
- 証跡ファイルは案件指定の保存先に集約する
- チャットやメールに生データを貼り付けない
- 報告書に載せない詳細証跡も、再現確認できるよう整理して保管する

---

## 7. 判定と優先度

### 7.1 判定区分

| 判定 | 意味 |
|------|------|
| OK | 対象条件では脆弱性を確認しなかった |
| NG | 脆弱性または危険な設定を確認した |
| N/A | 対象機能、対象サービス、前提条件が存在しない |
| 保留 | 追加情報、権限、作業許可が必要 |

### 7.2 重要度判断
重要度は、発生条件だけでなく、影響範囲と悪用容易性を合わせて判断する。

- 影響
  - 認証回避、権限昇格、任意コード実行、情報漏洩、改ざん、サービス停止
- 範囲
  - 全ユーザー、特定権限、特定画面、特定ネットワークのみ
- 悪用容易性
  - 未認証で可能、低権限で可能、特別な前提が必要、内部到達が必要
- 再現性
  - 常に再現、条件付きで再現、ツールのみ検出、再現不可

同一原因による複数画面の指摘は、重複を整理したうえで影響範囲としてまとめる。

---

## 8. 速報運用

以下を確認した場合は、通常報告を待たずに速報する。

- 認証不要での管理機能アクセス
- 他ユーザー情報、個人情報、認証情報、秘密鍵、設定ファイルの閲覧
- 任意コマンド実行、任意ファイル読み取り、任意ファイルアップロード
- SQLインジェクション等によるデータ取得可能性
- 本番データの変更、削除、送信が発生した可能性
- 診断によりサービス影響が発生した可能性

速報時に伝える内容:

- 何が起きたか
- 対象URL、IP、機能
- 発生条件
- 影響の見立て
- 追加確認を止めているか
- 暫定対処案
- 次に判断してほしいこと

---

## 9. 報告書作成

### 9.1 指摘に含める内容
NG判定の指摘には、以下を含める。

- タイトル
- 重要度
- 対象URL、IP、ポート、機能
- 概要
- 影響
- 再現手順
- 証跡
- 原因の見立て
- 推奨対策
- 再診断時の確認観点

### 9.2 書き方の原則

- 事実、推測、推奨を分けて書く
- ツール名だけを根拠にしない
- 影響を過大にも過小にも書かない
- 再現手順は、第三者が同じ条件で追える粒度にする
- 対策は、特定製品に依存しすぎず、実装方針として伝わるようにする

---

## 10. 再診断

再診断では、初回診断と同じ条件で修正結果を確認する。

確認内容:

- 初回の再現手順で再現しないこと
- 別パラメータ、別権限、別画面に同じ原因が残っていないこと
- 修正により新しい不具合や情報露出が発生していないこと
- 暫定対策の場合、残存リスクが説明できること

再診断結果は、以下のいずれかで記録する。

- 修正済み
- 未修正
- 一部修正
- 再現不可
- 確認不能

---

## 11. 運用チェックリスト

### 診断開始前
- [ ] 対象URL、IP、FQDNを確認した
- [ ] 対象外範囲を確認した
- [ ] 診断元IPを確認した
- [ ] 作業時間を確認した
- [ ] 緊急連絡先を確認した
- [ ] テストアカウントを確認した
- [ ] 負荷を伴う診断の許可範囲を確認した
- [ ] 証跡保存先を作成した

### 診断中
- [ ] 対象外へリクエストしていない
- [ ] 状態変更を伴う操作はテストデータで実施している
- [ ] ツール検出を手動で再確認している
- [ ] 重要脆弱性候補は追加確認前に速報判断している
- [ ] 証跡に日時、対象、診断項目IDを付けている

### 診断終了時
- [ ] 実施した項目と未実施項目を整理した
- [ ] NG、OK、N/A、保留の判定理由を記録した
- [ ] 証跡から不要な秘密情報をマスクした
- [ ] 指摘の重複を整理した
- [ ] 報告書に再現手順と推奨対策を記載した
- [ ] 再診断で確認すべき観点を記録した
