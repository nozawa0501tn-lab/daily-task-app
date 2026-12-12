# daily-task-app

個人用のタスク管理 + 筋トレ管理Webアプリ。PC・iPhone・ノートPCで同じデータを共有する。

## 構成
- `index.html` / `style.css` / `app.js` … 画面とロジック(ビルド不要の素のHTML/CSS/JS)
- `training-data.js` … 筋トレメニュー(火・水・木・土)。メニュー変更はここ
- `firebase-config.js` … Firebase接続設定(公開前提の値。パスワードやAPIキーの秘密情報ではない)
- `firestore.rules` … 本人のみ読み書き可能なルール
- 公開URL: https://nozawa0501tn-lab.github.io/daily-task-app/ (GitHub Pages)
- データ保存先: Firebase Firestore(プロジェクト `daily-task-3ee10`)、ログインはメール/パスワード

## 主な仕様
- タブ: 今日 / タスク管理 / 筋トレ / 履歴
- タスク種類: 曜日・当日・いつかやる・数日/数週間ごとの繰り返し
- 単体タスクは未完了なら翌日に持ち越し、習慣タスクは日が変わるとリセット
- 完了タスクは表から隠し「完了済み (n)」に折りたたむ
- ラベルは優先順(‹ ›ボタン)で並ぶ
- 筋トレ: 全種目3セット×10回、重量は前回値を引き継ぎ、変更可能

## 作業ルール
- 返答は日本語、プログラム未経験者向けに平易に
- パスワード・個人データ(`migrate-data.json` 等)はリポジトリに入れない
- 修正後は main-0vvgem ブランチにコミット。公開は main への反映(GitHub Pages)
- ユーザーが頼むまで PR は作らない
