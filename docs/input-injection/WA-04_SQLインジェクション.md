# WA-04 SQLインジェクション（SQL Injection）

## 用語

| 略語 | 正式名 | 説明 |
|------|--------|------|
| SQL | Structured Query Language | 関係データベース操作言語 |
| SQLi | SQL Injection | SQL文に外部入力が注入されSQL構造が改変される脆弱性 |
| エラーベース | Error-based SQLi | DBエラー出力から成立を判定するパターン |
| ブラインド | Blind SQLi | エラー出力なしで真偽条件・時間遅延の差分から成立を判定するパターン |
| Union-based | Union-based SQLi | UNION演算子で別テーブルの結果を結合して情報取得するパターン |
| プレースホルダ | Prepared Statement | SQL構文と値を分離して埋め込む安全な実装方式 |

## 概要

SQLインジェクションは、ユーザー入力がSQL文の一部として不適切に扱われることで、意図しないSQL構文の実行・情報漏洩・認証回避等が発生する脆弱性である。検索条件、絞り込み、並び替え、ページング等の入力点で発生しやすい。

## 対象

- 検索、絞り込み、ソート、ページング等のクエリパラメータ
- ログイン、ID指定、フォーム送信
- API JSONキーのうちDB問い合わせに使われるもの

## 攻撃イメージ

```mermaid
sequenceDiagram
    actor Attacker as 攻撃者
    participant Server as 対象サーバ
    participant DB as データベース
    Note over Attacker: 通常入力<br/>q=apple
    Attacker->>Server: GET /search?q=apple
    Server->>DB: SELECT * FROM items WHERE name='apple'
    DB-->>Server: 結果
    Server-->>Attacker: 通常表示
    Note over Attacker: 攻撃入力<br/>q=' OR '1'='1
    Attacker->>Server: GET /search?q=' OR '1'='1
    Server->>DB: SELECT * FROM items WHERE name='' OR '1'='1'
    DB-->>Server: 全件
    Server-->>Attacker: 想定外データ漏洩
```

## 調査フロー

```mermaid
flowchart TD
    A[SQL関与しそうな入力点を抽出] --> B["クォート1文字を投入<br/>' \" )"]
    B --> C{エラー or 異常?}
    C -->|Yes| NG[NG判定: エラーベース成立]
    C -->|No| D[真偽条件を投入<br/>AND 1=1 vs AND 1=2]
    D --> E{結果差分?}
    E -->|Yes| NG2[NG判定: ブラインド成立]
    E -->|No| F[時間遅延を投入<br/>必要時のみ最小回数]
    F --> G{遅延発生?}
    G -->|Yes| NG3[NG判定: 時間ベース成立]
    G -->|No| OK[OK判定]
```

## 調査手順

1. SQLが関与しそうな入力点(検索／絞り込み／ソート／ページング)を洗い出し、ZAPで正常リクエストを記録する。
2. クォート文字(`'`、`"`、`'--`、`')`)を1パラメータずつ投入し、エラー出力・ステータス変化・画面崩れを確認する。
3. エラーが出ない場合は真偽条件(`1 AND 1=1` vs `1 AND 1=2`、`' AND '1'='1` vs `' AND '1'='2`)で結果差分を確認する。
4. 必要時のみ時間遅延(`1 AND SLEEP(3)`)を1回だけ最小確認する。**公共系案件では原則非推奨**。
5. データ破壊・更新・削除を伴う入力(`DROP`、`DELETE`、`UPDATE`)は行わない。
6. ZAP Alert検出時はRequest Editorで再送して再現性を確認する。

## コマンド例

```bash
# 正常リクエスト
curl -k -x http://127.0.0.1:8080 \
  "https://example.com/search?q=apple" \
  -D evidence/WA-04_normal_headers.txt \
  -o evidence/WA-04_normal_body.html

# クォート投入
curl -k -x http://127.0.0.1:8080 \
  "https://example.com/search?q=apple%27" \
  -D evidence/WA-04_quote_headers.txt \
  -o evidence/WA-04_quote_body.html

# 真偽条件
curl -k -x http://127.0.0.1:8080 \
  "https://example.com/search?q=apple%27%20AND%20%271%27%3D%271" \
  -o evidence/WA-04_true_body.html
curl -k -x http://127.0.0.1:8080 \
  "https://example.com/search?q=apple%27%20AND%20%271%27%3D%272" \
  -o evidence/WA-04_false_body.html

# 結果差分確認
diff evidence/WA-04_true_body.html evidence/WA-04_false_body.html
```

## 判定

- OK: いずれの入力でもエラーや差分が発生せず、プレースホルダ利用が推測できる挙動。
- NG: SQLエラー表示、真偽条件で結果差分、時間遅延が明確に発生する。
- N/A: 対象画面にSQLが関与する入力点が存在しない。

## 証跡

対象URL、パラメータ名、投入ペイロード、リクエスト、レスポンス(エラー・差分の抜粋)、再現手順、推定DB種別を保存する。

## 関連項目

- [WA-22 パラメータ改ざん](../auth-session/WA-22_パラメータ改ざん.md)
- [WA-26 サーバエラー情報漏えい](../info-leak/WA-26_サーバエラー情報漏えい.md)
- [WA-17 認証バイパス](../auth-session/WA-17_認証バイパス.md)（ログインSQLi）
