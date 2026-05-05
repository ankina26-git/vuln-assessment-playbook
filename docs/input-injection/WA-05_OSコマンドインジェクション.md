# WA-05 OSコマンドインジェクション（OS Command Injection）

## 用語

| 略語 | 正式名 | 説明 |
|------|--------|------|
| OSCI | OS Command Injection | OSコマンドインジェクション |
| メタ文字 | Shell metacharacters | `;` `&` `|` `` ` `` `$()` 等、シェルが特殊解釈する文字 |
| サンドボックス | Sandbox | 危険コマンドの実行を制限する環境 |
| RCE | Remote Code Execution | リモートからの任意コード実行 |

## 概要

OSコマンドインジェクションは、アプリケーションが外部入力をOSコマンドへ連結し、シェルメタ文字経由で意図しないコマンド実行が可能になる脆弱性である。`ping`、`nslookup`、ファイル変換、バックアップ等の機能で発生する。

## 対象

- ping、nslookup、traceroute、圧縮、変換、バックアップ等の実行系機能
- ファイル名、ホスト名、IPアドレス、パスを入力する管理／運用機能
- 添付ファイル処理、画像変換、PDF生成等の外部プログラム呼び出し

## 攻撃イメージ

```mermaid
sequenceDiagram
    actor Attacker as 攻撃者
    participant App as Webアプリ
    participant Shell as OS Shell
    Note over Attacker: 通常入力<br/>host=127.0.0.1
    Attacker->>App: GET /tool?host=127.0.0.1
    App->>Shell: ping -c 1 127.0.0.1
    Shell-->>App: ping応答
    App-->>Attacker: 結果表示
    Note over Attacker: 攻撃入力<br/>host=127.0.0.1;id
    Attacker->>App: GET /tool?host=127.0.0.1;id
    App->>Shell: ping -c 1 127.0.0.1;id
    Shell-->>App: ping応答 + idコマンド出力
    App-->>Attacker: 想定外コマンド結果が混入
```

## 調査フロー

```mermaid
flowchart TD
    A[OSコマンド呼び出しが疑われる<br/>機能を抽出] --> B[正常入力で応答記録]
    B --> C[メタ文字混入<br/>; & | $() バッククォート]
    C --> D{応答差分・遅延・<br/>追加出力?}
    D -->|追加コマンド出力| NG1[NG判定: 出力混入]
    D -->|遅延発生| NG2[NG判定: 時間ベース成立]
    D -->|エラー差分のみ| E[最小限の安全コマンドで再確認]
    E --> NG3[必要時のみNG判定]
    D -->|変化なし| OK[OK判定]
```

## 調査手順

1. OSコマンド呼び出しが疑われる機能(ping、変換、バックアップ等)を洗い出し、正常リクエストを記録する。
2. シェルメタ文字(`;`、`&`、`|`、`` ` ``、`$()`)を含む安全な識別子(`;echo CMD_TEST_01`、`|id`)を1パラメータずつ投入する。
3. レスポンス本文・ステータス・応答時間の差分を確認する。
4. 追加コマンドの出力が応答に混入する場合は成立。エラー差分のみの場合は時間ベース確認(`;sleep 3`)を最小限実施する。
5. 成立可能性が高い場合、追加確認前に速報判断する。
6. 破壊的コマンド(`rm`、`shutdown`等)は絶対に投入しない。

## コマンド例

```bash
# 正常リクエスト
curl -k -x http://127.0.0.1:8080 \
  "https://example.com/tool?host=127.0.0.1" \
  -D evidence/WA-05_normal_headers.txt \
  -o evidence/WA-05_normal_body.txt

# メタ文字混入(エンコード済 ;echo CMD_TEST_01)
curl -k -x http://127.0.0.1:8080 \
  "https://example.com/tool?host=127.0.0.1%3Becho%20CMD_TEST_01" \
  -D evidence/WA-05_test_headers.txt \
  -o evidence/WA-05_test_body.txt

# 出力混入の確認
grep -n 'CMD_TEST_01' evidence/WA-05_test_body.txt
```

## 判定

- OK: メタ文字が無害化(エスケープ／許可リスト)され、コマンド実行の兆候がない。
- NG: 入力値により追加コマンドの出力混入、応答遅延、エラー差分が発生する。
- N/A: OSコマンド実行系の入力点がない。

## 証跡

正常リクエストとテストリクエスト、レスポンスの差分、投入値、対象機能、実行時刻を保存する。

## 関連項目

- [WA-13 Webコードインジェクション](./WA-13_Webコードインジェクション.md)
- [WA-26 サーバエラー情報漏えい](../info-leak/WA-26_サーバエラー情報漏えい.md)
- [WA-04 SQLインジェクション](./WA-04_SQLインジェクション.md)
