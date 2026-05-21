# チーズアカデミー（HTML/CSS模写課題）

HTML/CSS を使った Web サイト模写課題。チーズアカデミーTOKYO のランディングページを制作した。

## 課題内容（どんな作品か）

- HTML/CSS のみで構成された静的なランディングページ
- セクション構成：Header / About / Course / News / Access / Contact / Footer
- レスポンシブ対応・ナビゲーションリンクによるスムーズな遷移

## アプリのデプロイURL

GitHub Pages：https://hiro-yamazaki.github.io/html_yamazaki_15/

## アプリのログイン用IDまたはPassword

- なし（ログイン不要）

## 工夫した点・こだわった点

- セマンティックな HTML 構造（`header` / `nav` / `section` / `footer` を適切に使用）
- 各セクションごとに id を付与し、ナビゲーションからのアンカーリンク遷移を実装
- CSS のレイアウト技法（Flexbox 等）を使ったセクションごとの構成
- 画像のalt属性を設定し、アクセシビリティを意識

## 難しかった点・次回トライしたいこと

- 模写元のレイアウトをCSSで正確に再現するための余白・配置の調整
- 次回トライしたいこと：JavaScript によるインタラクション、より細かなレスポンシブ対応

## フリー項目

- HTML/CSS だけでもしっかり構成された見た目になることを実感できた課題

---

## 使用技術

- HTML
- CSS（reset.css + style.css）

## ファイル構成

```
html_yamazaki_15/
├── index.html
├── css/
│   ├── reset.css
│   └── style.css
└── img/
    └── ...（ロゴ・各セクション画像）
```

## 動作確認方法

1. `index.html` をブラウザで開く（または上記デプロイURL）
2. ナビゲーションリンクから各セクションへ遷移
