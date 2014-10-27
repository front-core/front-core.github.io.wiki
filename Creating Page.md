# 新しいページを作る

主な作業の流れは以下とおりです。

1. [作業ブランチを作る](#作業ブランチを作る)
2. [ページを作成する](#ページを作成する)
3. [プルリクエストを送る](#プルリクエストを送る)

## 作業ブランチを作る

`source` ブランチを最新の状態にします。

```sh
$ git checkout source
$ git pull origin source
```

ブログ記事作成用の新しいブランチを `page/<タイトル>` の名前で作成し、そのブランチに移動します。

```sh
$ git checkout -b page/<タイトル> # 例 git checkout -b page/about-us
```

## ページを作成する

**参照：**[Blogging Basics - Octopress](http://octopress.org/docs/blogging/)

### 新しいページを生成

`rake new_page` コマンドを実行して、新しいページを生成します。

```sh
$ rake new_page
```

`source/new-page/index.markdown` ファイルが生成されます。`new-page` を新しいタイトルのフォルダー名に変更します。

```sh
$ mv source/new-page source/<タイトル> # 例 mv source/news-page source/about-us
```

### Front Matter 設定（ページの属性）

生成されたファイルには以下の内容がデフォルトで入力されています。

```sh
---
layout: page
title: "new-page"
date: 2011-07-03 5:59
comments: true
sharing: true
footer: true
---
```

`title: "new-page"` を新しいタイトルに変更します。

```sh
---
layout: page
title: "new-page" # 例 title: "About Us."
...
```

### 本文を書く

[ブログ記事の本文書き方](Creating-Post#%E6%9C%AC%E6%96%87%E3%82%92%E6%9B%B8%E3%81%8F)と同様です。

## プルリクエストを送る

新しいページを作成した段階で、WIP のプルリクエストを送ってください。他のメンバーが同じページを重複して作成してしまう事を防ぎます。

