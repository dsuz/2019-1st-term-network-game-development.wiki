# 今回のテーマ

1. HTTP プロトコルについて
2. Fiddler を活用する

# Fiddler

1. Fiddler のインストール
   1. https://www.telerik.com/fiddler から DOWNLOAD NOW をクリックして Fiddler をダウンロードする
2. Fiddler の基本的な操作
   1. キャプチャを取る（キャプチャを見る）
      - キャプチャを見ることで HTTP リクエスト・レスポンスの中身や、どのような項目・情報がやり取りされているのかわかる
   2. キャプチャをフィルタリングする
   3. HTTP リクエストを作って送信する
3. Fiddler の仕組みを説明する
4. Fiddler の高度な使い方
   1. リクエストを Break して書き変える
   2. FiddlerScript を使って通信内容を書き変える

- 参考: [HTTP通信のキャプチャをとるツールFiddlerをWindowsにインストールする](https://qiita.com/taketakekaho/items/397bc6e9afa32329edd0)
- Mac では同様のツールとして [Charles](https://www.charlesproxy.com/) がある。Charles は Mac/Windows/Linux で動作するが、無料版は Fiddler に比べて機能に制限がある

# HTTP プロトコル

Fiddler のキャプチャを見ていくことで、HTTP プロトコルにはどのような項目があるか知っていくことができるが、どの項目がどのような役割を持っているか、については別途解説を見る必要がある。

全ての仕様については [仕様書](https://triple-underscore.github.io/rfc-others/RFC2616-ja.html) に記載されており、最終的にはこれを見る必要があるが、いきなり仕様書を見ても理解することは難しいので、最初は以下のような解説を見るとよい。

- [超入門HTTPプロトコル](https://www.atmarkit.co.jp/ait/articles/1703/29/news045.html)
- [インターネット・プロトコル詳説（1）: HTTP](https://www.atmarkit.co.jp/ait/articles/0103/02/news003.html)
- 他、HTTP プロトコル 仕様 などのキーワードで検索するとよい

# 審査会について

前期の終わりの審査会についてこの授業の内容を元にしたものを審査するのはどうかと相談がありました。しかし、この授業は最終的に「ゲームサーバーとしての node.js」を作ることを目標にしていたため、審査会で想定している「Web アプリケーション」を作るためには不足している内容があります。

そこで、どのような「Web アプリケーション」を作りたいかについて意見を募集します。そのような「Web アプリケーション」を作るために必要な（しかしゲームサーバーを作るためには重要でない）知識について、授業内容を調整していきたいと考えています。