# 新しいブログ記事を作る

主な作業の流れは以下とおりです。

1. [作業ブランチを作る](#作業ブランチを作る)
2. [記事を作成する](#記事を作成する)
3. [プルリクエストを送る](#プルリクエストを送る)

## 作業ブランチを作る

`source` ブランチを最新の状態にします。

```sh
$ git checkout source
$ git pull origin source
```

ブログ記事作成用の新しいブランチを `post/<タイトル>` の名前で作成し、そのブランチに移動します。（翻訳記事の場合は `post/<リソース原>/<タイトル>`）

```sh
$ git checkout -b post/<タイトル> # 例 git checkout -b post/hello-world
```

## 記事を作成する

**参照：**[Blogging Basics - Octopress](http://octopress.org/docs/blogging/)

### 新しい記事ファイルを生成

`rake new_post` コマンドを実行して、新しい記事のタイトルを入力します。

```sh
$ rake new_post
Enter a title for your post: <タイトル> # 例 Hello World !
```

`source/_posts/` 配下に `yyyy-mm-dd-<タイトル>.markdown` ファイルが生成されます。

### Front Matter 設定（記事の属性）

生成されたファイルには以下の内容がデフォルトで入力されています。

```sh
---
layout: post
title: "<タイトル>" # 例 title: "Hello World !"
date: 2014-10-26 20:34:37 +0900
comments: true
categories:
---
```

これに作成者を表記する `author: <名前>` を追加します。

```sh
---
...
categories:
author: <名前> # 例 author: Shindeok Kang
---
```

カテゴリは以下のように複数入力ができます。該当するカテゴリを必ず入力してください。

```sh
# カテゴリが１つしか無い場合
categories: <カテゴリ> # 例 categories: sass
 
# カテゴリが複数ある場合 A
categories: [<カテゴリ>, <カテゴリ>...] # 例 categories: [CSS3, Sass, Media Queries]
 
# カテゴリが複数ある場合 B
categories:
- <カテゴリ>
- <カテゴリ>
- ...
# 例
# categories:
# - CSS3
# - Sass
# - Media Queries
```

### 本文を書く

ファイル名が `***.markdown` になっているように、本文は全てマークダウンで書けます！マークダウンパーサーに [RDiscount](https://github.com/davidfstr/rdiscount) が使われているので、基本的なマークダウンのシンタックスはこちら「[Discount Markdown Syntax](http://tedwise.com/markdown/)」を参照してください。

その他、プラグインを利用してソースコードを埋め込んだり、動画を表示する事もできます。詳細は以下のページを参照してください。
* [Sharing Code Snippets](http://octopress.org/docs/blogging/code/)
* [Blogging with Plugins](http://octopress.org/docs/blogging/plugins/)
* [Octopress Plugins - Usage & Examples](http://octopress.org/docs/plugins/)

本文中に `<!-- more -->` コメントを入れると、 `<!-- more -->` 以降はリストなどの記事サマリーでは表示されません。

```html
Hello World! 

Our blog is beginning.

<!-- more -->

It's super awesome \m/
...
```

## プルリクエストを送る

記事が完成したら、[プルリクエスト](https://github.com/front-core/front-core.github.io/pulls)を送ってください。未完成の場合でも前もってレビューが欲しい場合は、プルリクエストのタイトル先頭に「WIP: 」をつけてください。

翻訳記事の場合は WIP で先にプルリクエストを送っておいてください。他のメンバーが同じ記事の翻訳作業を進めてしまう事を防ぎます。

