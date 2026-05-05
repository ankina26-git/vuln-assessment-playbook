# Webアプリケーション診断項目一覧（WA: Web Application Assessment）

本書は、Webアプリケーション診断（WA）の項目一覧である。各IDの詳細手順は、対応する個別ドキュメントに記載する。診断対象や前提条件は [脆弱性診断の実運用方法](./脆弱性診断の実運用方法.md) を参照すること。

## 用語

| 略語 | 正式名 | 説明 |
|------|--------|------|
| WA | Web Application Assessment | Webアプリケーション診断 |
| XSS | Cross-Site Scripting | スクリプトを被害者ブラウザで実行させる脆弱性 |
| SQL | Structured Query Language | 関係データベース操作言語。SQLインジェクションで悪用される |
| LFI | Local File Inclusion | サーバ内ファイルを意図せず読み込ませる脆弱性 |
| RFI | Remote File Inclusion | 外部URLのファイルを意図せず読み込み実行させる脆弱性 |
| SSI | Server Side Includes | サーバ側で命令を埋め込み実行する仕組み |
| SSTI | Server-Side Template Injection | テンプレートエンジンへの注入によりサーバ側コードを実行させる |
| CRLF | Carriage Return Line Feed | 改行文字。HTTPヘッダ分割攻撃に使われる |
| CSRF | Cross-Site Request Forgery | 別サイトから状態変更リクエストを送らせる攻撃 |
| DOM | Document Object Model | JavaScriptから操作するHTMLツリー構造表現 |
| TLS | Transport Layer Security | 通信暗号化プロトコル（SSLの後継） |
| HSTS | HTTP Strict Transport Security | HTTPS強制を指示するレスポンスヘッダ |
| CSP | Content Security Policy | リソース読み込み元を制限するレスポンスヘッダ |
| ZAP | Zed Attack Proxy | OWASP提供の中間プロキシ型診断ツール |
| WAF | Web Application Firewall | Webアプリケーション層のファイアウォール |

## 全体俯瞰

```mermaid
mindmap
  root((Webアプリケーション診断))
    入力値とインジェクション
      WA-01 反射型XSS
      WA-02 格納型XSS
      WA-03 DOMベースXSS
      WA-04 SQLインジェクション
      WA-05 OSコマンドインジェクション
      WA-06 ディレクトリトラバーサル
      WA-07 LFI
      WA-08 RFI
      WA-09 テンプレートインジェクション
      WA-10 XMLインジェクション
      WA-11 SSIインジェクション
      WA-12 フォーマット文字列攻撃
      WA-13 Webコードインジェクション
      WA-14 HTTPヘッダインジェクション
      WA-15 CRLFインジェクション
      WA-16 安全でないデシリアライゼーション
    認証とセッション
      WA-17 認証バイパス
      WA-18 セッションハイジャック
      WA-19 セッション固定化
      WA-20 Cookie属性
      WA-21 CSRF
      WA-22 パラメータ改ざん
    UI遷移とブラウザ制御
      WA-23 クリックジャッキング
      WA-24 オープンリダイレクト
      WA-25 HTTPメソッド制御
    エラーと情報漏洩
      WA-26 サーバエラー情報漏えい
      WA-27 サーバ情報開示
      WA-28 アプリ構成情報露出
    HTTPS通信とヘッダ
      WA-29 HTTP通信有無
      WA-30 TLSバージョン
      WA-31 TLS暗号強度
      WA-32 TLS証明書
      WA-33 セキュリティヘッダ
    アプリケーション種別依存
      WA-34 PHPバージョン
      WA-35 WordPressバージョン
```

## 入力値・インジェクション

| ID | 調査項目 | 対象 | 主手法 | 備考 |
|----|----------|------|--------|------|
| [WA-01](./input-injection/WA-01_反射型XSS.md) | 反射型XSS | Web | ZAP＋手動 | 入力値即時反映 |
| [WA-02](./input-injection/WA-02_格納型XSS.md) | 格納型XSS | Web | 手動 | DB／セッション保存型 |
| [WA-03](./input-injection/WA-03_DOMベースXSS.md) | DOMベースXSS | Web | 手動 | JavaScript処理確認 |
| [WA-04](./input-injection/WA-04_SQLインジェクション.md) | SQLインジェクション | Web | ZAP＋手動 | エラー／ブラインド |
| [WA-05](./input-injection/WA-05_OSコマンドインジェクション.md) | OSコマンドインジェクション | Web | ZAP＋手動 | 実行系入力 |
| [WA-06](./input-injection/WA-06_ディレクトリトラバーサル.md) | ディレクトリトラバーサル | Web | ZAP＋手動 | パス操作 |
| [WA-07](./input-injection/WA-07_LFI.md) | LFI（Local File Inclusion） | Web | 手動 | include系 |
| [WA-08](./input-injection/WA-08_RFI.md) | RFI（Remote File Inclusion） | Web | 手動 | 外部URL指定 |
| [WA-09](./input-injection/WA-09_テンプレートインジェクション.md) | テンプレートインジェクション | Web | 手動 | SSTI確認 |
| [WA-10](./input-injection/WA-10_XMLインジェクション.md) | XMLインジェクション | Web | 手動 | XML入力 |
| [WA-11](./input-injection/WA-11_SSIインジェクション.md) | SSIインジェクション | Web | 手動 | SSI有無 |
| [WA-12](./input-injection/WA-12_フォーマット文字列攻撃.md) | フォーマット文字列攻撃 | Web | 手動 | printf系 |
| [WA-13](./input-injection/WA-13_Webコードインジェクション.md) | Webコードインジェクション | Web | 手動 | eval等 |
| [WA-14](./input-injection/WA-14_HTTPヘッダインジェクション.md) | HTTPヘッダインジェクション | Web | ZAP | レスポンス分割 |
| [WA-15](./input-injection/WA-15_CRLFインジェクション.md) | CRLFインジェクション | Web | ZAP | 改行注入 |
| [WA-16](./input-injection/WA-16_安全でないデシリアライゼーション.md) | 安全でないデシリアライゼーション | Web | 手動 | オブジェクト入力 |

## 認証・セッション・状態管理

| ID | 調査項目 | 対象 | 主手法 | 備考 |
|----|----------|------|--------|------|
| [WA-17](./auth-session/WA-17_認証バイパス.md) | 認証バイパス | Web | 手動 | URL直叩き |
| [WA-18](./auth-session/WA-18_セッションハイジャック.md) | セッションハイジャック | Web | 手動 | Cookie管理 |
| [WA-19](./auth-session/WA-19_セッション固定化.md) | セッション固定化 | Web | 手動 | ログイン前後 |
| [WA-20](./auth-session/WA-20_Cookie属性.md) | Cookie属性 | Web | ZAP | Secure／HttpOnly |
| [WA-21](./auth-session/WA-21_CSRF.md) | CSRF（Cross-Site Request Forgery） | Web | 手動 | トークン検証 |
| [WA-22](./auth-session/WA-22_パラメータ改ざん.md) | パラメータ改ざん | Web | 手動 | 権限／状態 |

## UI・遷移・ブラウザ制御

| ID | 調査項目 | 対象 | 主手法 | 備考 |
|----|----------|------|--------|------|
| [WA-23](./ui-control/WA-23_クリックジャッキング.md) | クリックジャッキング | Web | ZAP | X-Frame-Options |
| [WA-24](./ui-control/WA-24_オープンリダイレクト.md) | オープンリダイレクト | Web | 手動 | 外部遷移 |
| [WA-25](./ui-control/WA-25_HTTPメソッド制御.md) | HTTPメソッド制御 | Web | ZAP | PUT／DELETE等 |

## エラー・情報漏洩

| ID | 調査項目 | 対象 | 主手法 | 備考 |
|----|----------|------|--------|------|
| [WA-26](./info-leak/WA-26_サーバエラー情報漏えい.md) | サーバエラー情報漏えい | Web | ZAP | 500系応答 |
| [WA-27](./info-leak/WA-27_サーバ情報開示.md) | サーバ情報開示 | Web | ZAP | ヘッダ／バナー |
| [WA-28](./info-leak/WA-28_アプリ構成情報露出.md) | アプリ構成情報露出 | Web | 手動 | パス／設定 |

## HTTPS／通信／ヘッダ

| ID | 調査項目 | 対象 | 主手法 | 備考 |
|----|----------|------|--------|------|
| [WA-29](./https-header/WA-29_HTTP通信有無.md) | HTTP通信有無 | Web | ZAP | 強制HTTPS |
| [WA-30](./https-header/WA-30_TLSバージョン.md) | TLSバージョン | Web | ZAP | 古いバージョン |
| [WA-31](./https-header/WA-31_TLS暗号強度.md) | TLS暗号強度 | Web | ZAP | 弱暗号 |
| [WA-32](./https-header/WA-32_TLS証明書.md) | TLS証明書 | Web | ZAP | 有効期限・チェーン |
| [WA-33](./https-header/WA-33_セキュリティヘッダ.md) | セキュリティヘッダ | Web | ZAP | CSP／HSTS等 |

## アプリケーション種別依存

| ID | 調査項目 | 対象 | 主手法 | 備考 |
|----|----------|------|--------|------|
| [WA-34](./app-specific/WA-34_PHPバージョン.md) | PHPバージョン | Web | 手動 | 非該当可 |
| [WA-35](./app-specific/WA-35_WordPressバージョン.md) | WordPressバージョン | Web | 手動 | 非該当可 |
