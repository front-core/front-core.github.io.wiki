# 開発環境

開発環境の構築手順や使い方について記載します。

## 実行環境・ツールの準備

サイトの基盤フレームワークとして [Octopress](http://octopress.org/) を使っています。
Octopress を動かすためには、まず [Ruby](https://www.ruby-lang.org/) および [Bundler](http://bundler.io/) がインストールされている必要があります。

また、フロント周りのタスク自動化ツールに [Grunt](http://gruntjs.com/) を使っているので [Node.js](http://nodejs.org/) もインストールされている必要があります。

### Ruby

インストールされている Ruby が `.ruby-version` に記載されているバージョン以上であれば問題ありません。

これから Ruby をインストールする場合は [rbenv](https://github.com/sstephenson/rbenv) でインストールすることを推奨します。

1. rbenv をインストール (手順：https://github.com/sstephenson/rbenv#installation)
2. rbenv で使われる ruby-build プラグインをインストール (手順：https://github.com/sstephenson/ruby-build#readme)
3. rbenv で Ruby をインストール！

```sh
$ rbenv install # `.ruby-version` に記載されたバージョンの Ruby がインストールされる
$ rbenv version # インストールされた Ruby バージョンを確認
$ rbenv rehash # Ruby 関連のインストール後は必ずリハッシュ！
```

### Bundler

Bundler は Gem のバージョン管理ツールです。後の手順で Octopress で必要な Gem モジュールを一括で自動インストールできます。

```sh
$ gem install bundler
$ rbenv rehash # Ruby 関連のインストールなのでハッシュ！
```

### Node.js

インストールされている Node.js が `.node-version` に記載されているバージョン以上であれば問題ありません。

これから Node.js をインストールする場合は [ndenv](https://github.com/riywo/ndenv) でインストールすることを推奨します。

1. ndenv をインストール (手順：https://github.com/riywo/ndenv#install)
2. ndenv で使われる node-build プラグインをインストール (手順：https://github.com/riywo/node-build#install)
3. ndenv で Node.js をインストール！

```sh
$ ndenv install # `.node-version` に記載されたバージョンの Node.js がインストールされる
$ ndenv version # インストールされた Node.js バージョンを確認
$ ndenv rehash # Node.js 関連のインストール後は必ずリハッシュ！
```

## ローカル開発環境の構築

まずは本リポジトリをクローンします。

```sh
$ git clone git@github.com:front-core/front-core.github.io.git
$ cd front-core.github.io.git
```

Bundler より 必要な Gem モジュールをインストールします。

```sh
$ bundle install
$ rbenv rehash # Rehash
```

Grunt プラグインなどの Node モジュールをインストールします。

```sh
$ npm install
$ ndenv rehash # Rehash
```

Bower で必要な JS 系のライブラリーをインストールします。

```sh
$ bower install
```

最後に、デプロイ用の設定を行います。下記コマンドを実行した後、プロンプトに `Repository url:` が表示されたら  `git@github.com:front-core/front-core.github.io.git` を入力して Enter キーを押してください。

```sh
$ rake setup_github_pages
```

## ローカル開発環境の使い方

記事の作成からデプロイまで、すべて以下の Grunt コマンドで行います。

```sh
$ grunt serve        # Watch と同時にローカル WEB サーバーを立ち上げる (ポート番号デフォルト `9001`)
$ grunt build        # 本番デプロイ用の静的ページ ＋ その他リソース生成（`public-dist` に出力）
$ grunt serve:dist   # ビルドした物をプレビューするローカル WEB サーバーを立ち上げる (ポート番号デフォルト `9001`)
$ grunt deploy       # 実際に本番（GitHub Page）にデプロイ配布！
$ grunt deploy:force # grunt deploy で rejected エラーが発生した場合に使う
```

新しいブログ記事やページを書いたり、その他サイトの機能開発を行う際には `grunt serve` でローカル WEB サーバーを立ててからソースコードを編集してください。
