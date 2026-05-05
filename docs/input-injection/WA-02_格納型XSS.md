# WA-02 格納型XSS（Stored Cross-Site Scripting）

## 用語

| 略語 | 正式名 | 説明 |
|------|--------|------|
| WA | Web Application Assessment | Webアプリケーション診断 |
| XSS | Cross-Site Scripting | クロスサイトスクリプティング。攻撃者のスクリプトを被害者ブラウザで実行させる脆弱性 |
| 格納型XSS | Stored XSS | 入力値がサーバ側(DB等)に保存され、後続表示時にスクリプトとして実行されるパターン |
| CSP | Content Security Policy | スクリプト実行元等を制限するブラウザ向けセキュリティ機能 |
| ZAP | Zed Attack Proxy | OWASP提供の中間プロキシ型診断ツール |

## 概要

格納型XSSは、ユーザー入力がサーバ側(データベース・セッション等)に保存され、後続の画面表示時にエスケープ不備によりスクリプトとして実行される脆弱性である。コメント、プロフィール、メモ、検索履歴、予約情報など「保存→表示」のフローを持つ機能で発生する。

## 対象

- 登録、更新、コメント、メモ、プロフィール、レビュー機能
- 名前、住所、メッセージなど自由入力フィールド
- 管理者画面で表示されるユーザー入力(攻撃面が拡大しやすい)

## 攻撃イメージ

```mermaid
sequenceDiagram
    actor Attacker as 攻撃者
    actor Victim as 被害者
    participant Server as 対象サーバ
    participant DB as データベース
    Attacker->>Server: POST /comment<br/>(<script>...</script>)
    Server->>DB: INSERT comment
    Note over DB: 攻撃ペイロード保存
    Victim->>Server: GET /comments
    Server->>DB: SELECT comments
    DB-->>Server: 攻撃ペイロード含む
    Server-->>Victim: <html>...<script>...</script>...</html>
    Note over Victim: 全閲覧者のブラウザで<br/>攻撃スクリプト実行
```

## 調査フロー

```mermaid
flowchart TD
    A[保存系入力点を特定<br/>登録・更新・コメント等] --> B[安全な識別文字列を保存]
    B --> C[保存処理が成功するか確認]
    C --> D[表示画面で文字列を検索]
    D --> E{反映あり?}
    E -->|No| OK[OK判定: 反映なし]
    E -->|Yes| F[反映文脈を分類]
    F --> G{エスケープ適切?}
    G -->|Yes| OK
    G -->|No| H[最小ペイロードで実行可否確認]
    H --> NG[NG判定]
```

## 調査手順

1. 保存系機能(コメント、プロフィール、メモ等)を洗い出し、ZAP Historyから保存リクエストを特定する。
2. 安全なテスト文字列(`STORED_XSS_TEST_01`、`<STORED_XSS_TEST_02>`、`"><STORED_XSS_TEST_03>`)を1パラメータずつ保存する。
3. 保存が成功したことを完了画面・一覧反映で確認する。
4. 表示画面(一覧／詳細／検索結果／管理画面)でテスト文字列が反映されているか確認する。
5. 反映文脈(HTML本文／属性値／script内／イベント属性／JSONレスポンス)を分類する。
6. 危険文脈に入る場合のみ最小ペイロードで実行可否を確認する。
7. テストデータは原状復帰する(削除可能な場合)。

## コマンド例

```bash
# 保存リクエスト
curl -k -x http://127.0.0.1:8080 \
  -X POST https://example.com/comment \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  --data 'body=STORED_XSS_TEST_01' \
  -D evidence/WA-02_save_headers.txt \
  -o evidence/WA-02_save_body.html

# 表示画面で反映確認
curl -k -x http://127.0.0.1:8080 \
  https://example.com/comments \
  -o evidence/WA-02_view_body.html
grep -n 'STORED_XSS_TEST_01' evidence/WA-02_view_body.html
```

## 判定

- OK: 保存・表示で常に適切にエスケープされ、危険文脈に入らない。
- NG: 保存後の表示でスクリプト実行、タグ生成、イベント発火が成立する。
- N/A: 保存系入力点が対象範囲に存在しない。

## 証跡

保存時リクエスト、表示時レスポンス、反映箇所の抜粋、投入ペイロード、再現手順、原状復帰の有無を保存する。

## 関連項目

- [WA-01 反射型XSS](./WA-01_反射型XSS.md)
- [WA-03 DOMベースXSS](./WA-03_DOMベースXSS.md)
- [WA-22 パラメータ改ざん](../auth-session/WA-22_パラメータ改ざん.md)
- [WA-33 セキュリティヘッダ](../https-header/WA-33_セキュリティヘッダ.md)（CSP）
