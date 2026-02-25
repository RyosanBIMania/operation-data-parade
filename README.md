# Operation Data Parade

Data Parade の活動紹介サイト（GitHub Pages 用静的HTML）

## セットアップ

### 1. 画像の配置

画像ファイルは Git リポジトリに含まれていません。
以下のいずれかの方法で画像を配置してください：

**方法A: ZIPから展開（推奨）**
ダウンロード済みの `operation-data-parade-images.zip` を展開し、
中の `images/` フォルダをこのディレクトリに配置してください。

**方法B: スクリプトで一括ダウンロード**
```bash
python download_images.py
```

いずれの方法でも `images/` フォルダに47枚の画像が配置されます。
（news_14, news_15 の2枚はWraptas側で削除済みのため取得不可）

### 2. GitHub Pages にデプロイ

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

リポジトリの Settings → Pages → Source を `main` ブランチに設定。

## ファイル構成

```
operation-data-parade/
├── index.html           # トップページ（Home/News/About/Portfolio）
├── ichibanhanten.html   # 一番飯店 情シスの部室
├── ovice.html           # oviceの部屋
├── css/
│   ├── style.css        # 共通スタイル（data-parade.comの配色）
│   └── subpage.css      # サブページ共通スタイル
├── images/              # 画像ファイル（49枚）
├── download_images.py   # 画像ダウンロードスクリプト
├── .gitignore
└── README.md
```

## カラースキーム

data-parade.com のメインサイトから抽出：

| 用途 | カラーコード |
|------|------------|
| プライマリ | `#004DA0` |
| プライマリライト | `#009FE8` |
| グラデーション | `135deg, #004DA0 → #009FE8` |
| テキスト | `#31345E` |
| 背景 | `#F7F9F9` |
