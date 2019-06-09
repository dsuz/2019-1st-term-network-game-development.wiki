# 今回のテーマ

インターネット上に、作った Web アプリケーションを配置（デプロイ、deploy）する

1. ホスティングサービスは Heroku を使う
2. 最初にデータベースを使わないアプリケーションを配置する
3. 次にデータベースを使っているアプリケーションを配置する

# Heroku にアカウントを作り、アプリケーションを deploy（配置）する

Heroku にアプリケーションを配置するには、Heroku が用意した git のリモートリポジトリにプロジェクトを PUSH する。以下のようにしてそれを実行する。

1. Git for Windows がインストールされているか確認する
   - コマンドプロンプトを起動して git コマンドを実行してみて、コマンドが実行できればインストールされている
   - インストールされていない場合は https://gitforwindows.org/ からダウンロードしてインストールする
2. [Heroku](https://jp.heroku.com/) にアカウントを作る
3. Dashboard から Create new app をクリックしてアプリケーションを作る
4. アプリケーションの Deploy の設定から Heroku CLI のダウンロードリンクを探し、ダウンロードしてインストールする
5. コマンドプロンプトから以下のコマンドを実行していく
   1. heroku login
      - ブラウザが起動するのでログインすること
   2. cd <データベースを使ってない Visual Studio プロジェクトのパス>
      - 「データベースを使ってない Visual Studio プロジェクト」がない場合は、新しく「基本の node.js express 4 プロジェクト」を作ればよい
   3. git init
      - ここで git コマンドを使う
   4. heroku git:remote -a アプリケーション名
6. ここで git にファイルを commit し、リモート（の master ブランチ）に push すればよいのだが、git に対するコマンド操作が必要なので、SourceTree を使ってローカル リポジトリを Add してコミット、プッシュするとよい
   - SourceTree がインストールされていない場合は[こちら](https://www.sourcetreeapp.com/)からダウンロード・インストールする
7. プッシュが完了したら、Heroku dashboard のアプリケーション設定画面の右上にある Open App をクリックしてアプリケーションを開く




# データベースを使ったアプリケーションを deploy する

データベースを使ったアプリケーションを配置するには、データベースを使わないアプリケーションに追加して

- Heroku 上のアプリケーションにデータベースを追加する
- Heroku 上のデータベースにテーブル追加などの準備をする

必要がある。以下のステップでそれを行う。

1. クエリを実行するため、PostgreSQL の /bin/ ディレクトリにある psql.exe にパスを通しておく

   - 環境変数 PATH に psql.exe があるパスを追加する
   - コマンドプロンプトから cd せずに psql コマンドを実行して、実行できれば OK

2. Dashboard から New > Create New App を選び、新たなアプリケーションを作る

3. アプリケーション設定の Resources から Add-ons に Heroku Postgres を選んで、Provision をクリックする

   - これでデータベースが作られる

4. 先週作った「データベースに接続するアプリケーション」を新しく作ったアプリケーションに deploy する

5. Deploy できたら、Open App をクリック

   - これはエラーになるが、エラーになるのは期待した動作である

6. 画面の指示に従って、heroku logs --tail コマンドを実行してエラーの内容を確認する

7. 以下のようなエラー（テーブルがない）が記録されていることを確認する

   - エラーの内容が違う場合はそのエラーに対するトラブルシュートを行う

   ```
   heroku[web.1]: State changed from starting to up
   app[web.1]: error: relation "messages" does not exist
   app[web.1]: at Connection.parseE (/app/node_modules/pg/lib/connection.js:602:11)
   app[web.1]: at Connection.parseMessage (/app/node_modules/pg/lib/connection.js:399:19)
   app[web.1]: at Socket.<anonymous> (/app/node_modules/pg/lib/connection.js:121:22)
   app[web.1]: at Socket.emit (events.js:198:13)
   app[web.1]: at addChunk (_stream_readable.js:288:12)
   app[web.1]: at readableAddChunk (_stream_readable.js:269:11)
   app[web.1]: at Socket.Readable.push (_stream_readable.js:224:10)
   app[web.1]: at TCP.onStreamRead [as onread] (internal/stream_base_commons.js:94:17)
   ```

8. 以下のコマンドを実行してアプリケーションのデータベースに接続する

   - heroku pg:psql

9. 接続できたようならば、接続できているか確認するために以下のコマンドを実行してみる

   - select current_timestamp;
   - 接続できていれば、現在時刻 (UTC) が出力される

10. 接続できていたら、[データベースにテーブルを作る](https://github.com/dsuz/2019-1st-term-network-game-development/wiki/5th-week#%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9%E3%81%AB%E3%83%86%E3%83%BC%E3%83%96%E3%83%AB%E3%82%92%E4%BD%9C%E3%82%8B)ためのスクリプトをコピペして実行する

11. \d コマンドを実行して、テーブルが作られたか確認する

12. テーブルが作られていたら、もう一度 Open App をクリックして、アプリケーションが動いていることを確認する

## 説明

1. process.env.PORT 及び process.env.DATABASE_URL は heroku が自動的に設定してくれている
2. 逆に、ポート番号やデータベース接続文字列は環境変数 (process.env) から読み込んでくるようにコーディングすべきで、コードに直接書いてはいけない

# おわりに

ここまでで、データベースを読み込む・書き込む（・削除する）アプリケーションの基本について学び、インターネットに配置することができた。

ここまでで基本的なアプリケーションは作れたが、現在はユーザーを識別する機能がないため、次回はそのための技術や方法を学ぶ。