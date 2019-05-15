# 今回のテーマ
1. ejs （テンプレート エンジン）を使う

# 前回の復習

# ejs（テンプレート エンジン）を使ったサンプルを実行する
1. 前回の node.js プロジェクトを Visual Studio で開くか、新しい空の node.js プロジェクトを作る
1. [ejsApp.zip](https://github.com/dsuz/2019-1st-term-network-game-development/raw/master/Files/ejsApp.zip) をダウンロードして展開し、展開したファイルをプロジェクトにインポートする
1. npm に ejs を追加する
    - "ejs" で検索してもなぜかヒットしないので、"template" などで検索して追加する
1. server.js をスタートアップ ファイルに設定する
1. 実行してブラウザで結果を確認する

## 説明
1. index.ejs の説明
    - <%=value %> を html に埋め込むことにより、そこに「変数の内容」を出力できる
2. server.js の説明

## 注意点
Visual Studio のプロジェクト ファイルのデフォルト エンコーディングは ANSI（日本語だと Shift-JIS）である。現在は大抵の日本語処理は UTF-8 で行うので、これをそのままにしておくと文字化けする。解決するには、ファイルを UTF-8 で保存し直す。

## 課題
1. 画面に現在日時を出力する
3. glitch 上で動かしてみる
    1. 新しい hello-express プロジェクトを追加する
    2. glitch 上で Add File して index.ejs に Rename し、ファイルの内容をローカルからコピペする
    3. server.js は glitch 上に最初からあるのでファイルの内容をローカルからコピペする
    4. glitch 上の package.json を開き、Add Package して ejs を追加する
2. 100 未満の素数のリストを画面に出力する

# ルーティング（URL に応じて異なる処理をする）を行う
1. [routing.zip](https://github.com/dsuz/2019-1st-term-network-game-development/raw/master/Files/routing.zip) をダウンロードして展開し、展開したファイルをプロジェクトにインポートする
1. スタートアップファイルを rounting.js に変更する
1. 実行してブラウザで結果を確認する

## 課題
1. glitch 上で実行する
    - .js ファイルは、glitch 上で New File > Upload することでプロジェクトにアップロードして追加できる
    - glitch 上でスタートアップファイルを変更するには package.json を編集する

# まとめ
- ejs を使うと html に変数を埋め込むことができる
- ルーティングすることで URL アドレスによって別の処理をすることができる
