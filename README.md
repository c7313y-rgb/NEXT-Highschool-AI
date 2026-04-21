# Edutex 高校版 AI / DX講座ライブラリー

Edutexが高校へ提案するための、AI / DX講座ライブラリーの静的Webサイトです。
情報I・情報II・探究・キャリア教育・DXハイスクール活用を前提に、講座を比較しやすい形へ再編集しています。

## ファイル構成

```text
edutex_highschool_library/
├─ index.html
├─ styles.css
├─ courses.js
├─ app.js
├─ README.md
└─ .nojekyll
```

## 使い方

1. 同じフォルダにファイル一式を置く
2. `index.html` をブラウザで開く

GitHub Pagesでもそのまま公開できます。

## 高校版での主な変更点

- Embex表記をEdutexへ変更
- 顧客企業向け訴求から、高校提案向け訴求へ全面変更
- 講座体系を情報I / 情報II / 探究 / 教員研修 / AI開発に再構成
- 学校提案メモをコピーできるように文面を刷新
- コーポレートカラーをグリーン系に寄せてUIを再調整

## カスタマイズしやすい箇所

- 講座データ: `courses.js`
- 色やUI: `styles.css`
- 診断ロジックや提案メモ: `app.js`

## 公開時の注意

- `index.html` は必ずリポジトリ直下に置いてください。
- `.nojekyll` を置くとGitHub Pagesでの不要なJekyll処理を避けられます。
