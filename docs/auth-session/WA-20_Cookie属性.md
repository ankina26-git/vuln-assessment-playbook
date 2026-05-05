# WA-20 Cookie属性

## 概要
Cookie属性の不備は、盗聴、スクリプト経由の読み取り、クロスサイト送信などのリスクを高める。

## 対象
- セッションCookie
- CSRFトークンCookie
- 認証補助、Remember me、権限情報を含むCookie

## 調査手順
1. ZAPまたはブラウザ開発者ツールでログイン前後の `Set-Cookie` を記録する。
2. 各Cookieについて `Secure`、`HttpOnly`、`SameSite`、`Path`、`Domain`、`Expires/Max-Age` を確認する。
3. HTTPSサイトで `Secure` がないCookieが送信されないか確認する。
4. JavaScriptから読む必要がない認証Cookieに `HttpOnly` が付いているか確認する。
5. クロスサイト送信が不要なCookieに `SameSite=Lax` または `Strict` が付いているか確認する。
6. `Domain` が広すぎないか、不要に長い有効期限が設定されていないか確認する。

## 判定
- OK: 認証関連Cookieに適切な属性が設定され、用途に対して過剰な送信範囲がない。
- NG: セッションCookieに `Secure` や `HttpOnly` がない、`SameSite=None` かつ理由がない等。
- N/A: Cookieを使用しない認証方式である。

## 証跡
`Set-Cookie` ヘッダ、Cookie一覧画面、対象Cookie名、判定理由を保存する。
