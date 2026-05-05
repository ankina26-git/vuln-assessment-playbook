# WA-03 DOMベースXSS（DOM-based XSS）

## 0. 概要
DOMベースXSSは、サーバではなく **クライアント側JavaScriptの処理**により、  
ユーザー入力（URL・パラメータ・DOM要素）がHTML/JavaScriptとして解釈・実行される脆弱性である。

本手順では、`location` / `document` / `innerHTML` / `onclick` 等を用いた  
**JavaScript主導の画面遷移・描画処理**に対し、DOM操作の安全性を確認する。

---

## 1. 目的
- クライアント側JavaScriptに起因するXSSが存在しないことを確認する
- サーバレスポンスに痕跡が残らない脆弱性についても、**診断員が挙動確認により有無判定**できるようにする

---

## 2. 対象（記入欄）
- 対象ページID（30ページ内の番号など）：  
- 対象URL：  
- 入力元（該当するものを全て記載）：
  - URLパラメータ
  - ハッシュ（`#`）
  - フォーム入力値
  - hidden項目
  - Cookie / LocalStorage / SessionStorage
- 対象JavaScript関数／処理：
  - 例：`javascript:toTifEsSch()`  
- 認証要否：要 / 不要

---

## 3. 使用ツール
- OWASP ZAP（通信観測用）
- ブラウザ（診断専用推奨：Firefox）
- ブラウザ開発者ツール（Console / Elements / Sources）

---

## 4. 前提条件・安全対策
- DOM XSS は **サーバログに残らない** 場合があるため、画面挙動・DOM変化を主証跡とする
- 本番影響を考慮し、以下を遵守する
  - ペイロードは最小限
  - 無限ループや大量DOM生成を誘発しない
  - 原則「実行確認」より「危険なDOM操作の成立」でNG判定とする

---

## 5. 手順

### 5.1 JavaScript主導の入力経路を洗い出す
1. 対象ページをブラウザで表示する
2. HTMLソースおよび開発者ツールを確認し、以下を探す
   - `onclick="..."` / `onchange="..."` 等のイベント属性
   - `javascript:` スキームによるリンク
   - `location.href` / `location.search` / `location.hash`
   - `document.write` / `innerHTML` / `outerHTML`
   - URLパラメータを参照している処理
3. 関連するJavaScript関数名・処理内容を控える

**証跡**
- 該当JSコード（抜粋）
- 関数名・呼び出し元

---

### 5.2 URL／DOM由来の入力値が使用されているか確認
1. URLに任意の識別文字列を付与してアクセスする
   - 例：  
     - `?domtest=DOM_XSS_TEST_01`  
     - `#DOM_XSS_TEST_02`
2. ページ表示後、以下を確認する
   - 画面上に識別文字列が表示されるか
   - DOM（Elements）内に文字列が出現しているか
   - JavaScriptエラーが発生していないか
3. JavaScriptがどの入力値を参照しているかを特定する

---

### 5.3 DOM反映箇所と文脈を特定する
反映が確認できた場合、DOM上の文脈を分類する。

- A：テキストノード
- B：HTML属性値
- C：HTMLとして挿入（`innerHTML` 等）
- D：イベント属性
- E：JavaScriptコード文字列

1. Elementsタブで反映箇所を確認する
2. 反映前後のDOM構造を比較し、挿入方法を判断する
3. サニタイズ処理（`textContent` 等）が使われているか確認する

---

### 5.4 最小限の危険性確認（必要な場合のみ）
> 実行確認は最終手段とし、**HTML/JSとして解釈される文脈に入った時点でNG判定**とする。

#### 推奨テスト文字列
- `<dom_xss_test>`
- `"><dom_xss_test>`
- `</script><dom_xss_test>`

#### JS文脈の場合（慎重）
- `";console.log(1);//`

1. URLや入力値を上記に置換して再アクセスする
2. 以下を確認する
   - DOMに意図しないタグが生成されていないか
   - イベント属性が生成されていないか
   - コンソールエラーや警告が出ていないか

---

### 5.5 ZAP Alert の位置づけ
- DOM XSS は ZAP の Active Scan では検出されないことが多い
- ZAPは以下の補助目的で使用する
  - URLパラメータの把握
  - JavaScript取得（JSファイルの確認）
- **判定根拠はブラウザ上のDOM挙動を優先**する

---

## 6. 確認ポイント（チェックリスト）
- [ ] JavaScriptが外部入力（URL/DOM）を参照している
- [ ] 入力値が `innerHTML` 等で直接DOMに挿入されていない
- [ ] 適切なエスケープ／サニタイズが行われている
- [ ] 危険な文脈（HTML/JS/イベント）に入らない
- [ ] 同一条件で再現性がある

---

## 7. 判定基準
- **OK**
  - 外部入力がDOMに反映されない、または安全なAPI（`textContent` 等）で処理される
- **NG**
  - 外部入力がHTML/JSとして解釈され得る文脈に挿入される
  - DOM操作によりスクリプト実行やイベント発火が成立する
- **N/A**
  - クライアント側で外部入力を扱うJavaScriptが存在しない

---

## 8. 証跡（必須）
- 該当URL（完全なURL）
- 入力値（URL/ハッシュ/DOM値）
- 関連JavaScriptコード（抜粋）
- DOM構造（Elements表示のスクリーンショット）
- 再現手順

---

## 9. 記録欄
- 実施日：  
- 実施者：  
- 結果：OK / NG / N/A  
- 根拠（簡潔に）：  
- 特記事項（JS構造など）：  
- 関連ID：
  - WA-01（反射型XSS）
  - WA-02（格納型XSS）
  - WA-21（CSRF：JS送信処理がある場合）
  - WA-33（CSP）
