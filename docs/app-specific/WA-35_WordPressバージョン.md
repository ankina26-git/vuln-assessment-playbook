# WA-35 WordPressバージョン

## 概要
WordPressバージョン調査では、WordPress利用有無、バージョン露出、管理画面やプラグイン情報の公開状況を確認する。

## 対象
- WordPress本体、テーマ、プラグイン
- `/wp-admin/`、`/wp-login.php`、`/wp-content/`、`/wp-json/`
- meta generator、readme、RSS、静的アセットURL

## 調査手順
1. HTMLソース、レスポンスヘッダ、パス構造からWordPress利用有無を確認する。
2. meta generator、`readme.html`、RSS、REST APIからバージョンが露出しないか確認する。
3. `/wp-content/plugins/`、`/wp-content/themes/` のアセットURLからプラグイン・テーマ名を記録する。
4. 管理画面ログインの存在は確認に留め、認証試行は事前合意された範囲に限定する。
5. バージョンやプラグイン名が判明した場合、サポート状況と既知脆弱性を別途確認する。

## 判定
- OK: WordPressの詳細バージョンや不要な構成情報が露出していない。
- NG: 古い本体・プラグイン・テーマの利用、または詳細情報が不要に公開されている。
- N/A: WordPressを利用していない。

## 証跡
WordPress判定根拠、バージョン露出箇所、テーマ・プラグイン名、対象URLを保存する。
