# 今回のテーマ

データベースに接続するアプリケーションをセットアップ（ローカルの環境で動くように）する。そのために以下を行う。

- データベースサーバー アプリケーション/データベースサーバー 管理ツールをインストールする
- データベースサーバーに接続して動作するプロジェクトをセットアップし、実行する

# PostgreSQL をインストールする

以下のページを参考に、PostgreSQL をダウンロード・インストールする。

- [PostgreSQLのダウンロード及びインストール](https://www.dbonline.jp/postgresql/install/index1.html)

## 注意

1. インストール中に管理者（スーパーユーザー）のパスワードを設定するが、そのパスワードは忘れないこと
2. インストール完了後に Stack Builder を起動するか聞かれるが、起動しないこと

# pgAdmin を起動してデータベースに接続する

1. スタート メニューから pgAdmin 4 を起動する
2. 以下のようにツリーを展開して "postgres" という名前のデータベースが作られていることを確認する
   - ![image](https://user-images.githubusercontent.com/4126881/58475518-20a99c80-8189-11e9-8a63-f2c095f1afc5.png)

# データベースにテーブルを作る

以下のようにして、アプリケーションから使う「メッセージを入れておく」テーブルを作る。

1. pgAdmin から以下のようにして Query Tool を起動する

   - ![image](https://user-images.githubusercontent.com/4126881/58487766-2318f000-81a3-11e9-9d91-f32d4d9d8de4.png)

2. Query Editor に以下をコピー＆ペーストして、稲妻のアイコンをクリック（ショートカットの F5 キーでもよい）してテーブルを作る

   - ```sql
     -- Table: public.messages
     
     -- DROP TABLE public.messages;
     
     CREATE TABLE public.messages
     (
         id integer NOT NULL,
         message text COLLATE pg_catalog."default",
         "timestamp" timestamp with time zone,
         CONSTRAINT messages_pkey PRIMARY KEY (id)
     )
     WITH (
         OIDS = FALSE
     )
     TABLESPACE pg_default;
     
     ALTER TABLE public.messages
         OWNER to postgres;
     ```

3. 以下のようにツリーを展開して "messages" というテーブルが作られていることを確認する

   - ![images](https://user-images.githubusercontent.com/4126881/58488239-fdd8b180-81a3-11e9-8b9c-f8af50c5ebb3.png)

     

# プロジェクトを作り、設定してファイルをインポートする

データベースに接続して動作する掲示板アプリをセットアップする。

1. Visual Studio を起動して、新しい「基本的な node.js express 4 アプリケーション」を作る

2. [express_db_app_files.zip](https://github.com/dsuz/2019-1st-term-network-game-development/raw/master/Files/express_db_app_files.zip) をダウンロードして展開する

3. zip ファイルを展開して得られたファイルをプロジェクトにインポートする
   
    - 重複したファイル・フォルダは全て上書き・マージすること
    
4. ソリューション エクスプローラーの npm を見ると不足しているモジュールがあるはずなので、それをインストールする

5. pg というモジュールをインストールするが、Visual Studio の npm からインストールできないので以下の要領でインストールする

   1. コマンドプロンプトを起動する
   2. CD コマンドでプロジェクト フォルダへ移動する
      - プロジェクト フォルダはプロジェクトのプロパティからコピペできる
   3. 次のコマンドを実行する
      - install npm pg
   
6. プロジェクトのプロパティを開き、環境変数に DATABASE_URL を指定する
   - DATABASE_URL=postgres://postgres:`パスワード`@localhost:5432/postgres と設定する
   - 上記の `パスワード` の部分は、PostgreSQL をインストールした時に自分で設定したパスワードに置換すること
   - 以下の画像のように設定すること
   - ![image](https://user-images.githubusercontent.com/4126881/58486759-6d00d680-81a1-11e9-9fc5-1edfb52112fe.png)
7. デバッグ実行して、掲示板のページが表示されることを確認する

8. テキストエリアに文字列を入力し、送信ボタンを押したらメッセージが書き込まれることを確認する

9. 「削除」と書かれたリンクをクリックし、メッセージが削除されることを確認する

    ## 説明

    1. データベースのテーブルを見て、メッセージが入ったり消えたりすることを確認する
    2. 他の人のサーバーにアクセスしてアプリを使ってみる
    3. プロジェクトの内容を確認する

    ## その他

    - このアプリケーションをどのように変えてみたいか
    - 案は見た目・機能などなんでもよい
    - いくつか案を出し、実現可能な改造を施してみる