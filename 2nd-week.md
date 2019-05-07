# 今回やること
node.js の実行環境をセットアップする

# node.js の実行環境をセットアップする
## インストール
1. Visual Studio インストーラーを起動し、インストール済みの Visual Studio を変更 (Modify) する
1. 一覧から Node.js development を探してチェックを入れ、インストールを開始する

## 動作確認
1. Visual Studio を起動して新しいプロジェクトを作る
    - プロジェクトの種類は、javaScript/Node.js/Blank Node.js Web Application（空の Node.js Web アプリケーション）を選ぶ
1. F5 をクリックしてデバッグ実行を開始する
2. ブラウザが起動して Hello World が表示されることを確認する
    - node.exe のコンソール出力も確認すること
    - 確認できたらデバッグ実行を停止する
1. プロジェクトから server.js を探し、7 行目の res.end の中身を書き換える
2. デバッグ実行して結果が変わることを確認する
3. 7 行目を次のように書き換える
    - res.end('port: ' + res.connection.localPort);
2. デバッグ実行して結果が変わることを確認する

※日本語を文字化けさせずに出力するには、ファイルを UTF-8 で保存する必要がある

# Glitch のアカウントを作る
1. https://glitch.com/ にブラウザでアクセスする
1. 右上の "Sign in" ボタンをクリックする
    - OpenID でサインインすることができる。サービスのアカウントがない場合は Sign in with Email をクリックしてアカウントを登録する
1. プロジェクトを作る
    - 右上の "New Project" ボタンをクリックして "hello-express" を選び、プロジェクトを作る
    - プロジェクトは勝手に名前が付けられるので注意すること
1. プロジェクトを確認する
    - 左上の "Show" をクリックして表示形式を選び、ページが表示されることを確認する

Glitch を使えば「パブリックに公開された node.js のページを作れる」。

# 解説事項
- server.js の意味
- リクエスト・レスポンス
- クライアント/サーバーでやり取りされているデータはどんなものか

# サンプルを実行する
1. [node sample bbs.zip](https://github.com/dsuz/2019-1st-term-network-game-development/raw/f3d68a1ca0dded75f25bcfc7e4ed521e5906b8ba/Files/node%20sample%20bbs.zip) をダウンロードして展開し、プロジェクトにインポートする
2. スタートアップ ファイルを bbs.zip に切り替える
3. 実行する
4. 書き込んだら結果に反映されることを確認する
    - 複数のブラウザを同時起動して確認すること

課題

1. 書き込みの内容は「書き込んだ文字列」だけだが、それが書き込まれた日時を表示する機能を追加する
    - 日時のフォーマットは何でもよい
1. サンプルプログラムを Glitch 上で動かす
    - サンプルは待受開始を localhost で行うが、それを書き換える必要がある

# ツールのインストール

今後使うツールをインストールしておく。

- Fiddler (https://www.telerik.com/fiddler)

# 参考

- [【ターゲット別】入門から始める！Node.jsが学習できるサイト10選](https://techacademy.jp/magazine/16063)

他、「node.js 入門」で検索して出てくるサイトなどを見ておくとよい。