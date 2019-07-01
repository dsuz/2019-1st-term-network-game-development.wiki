# 今回のテーマ

- サーバーを使ったランキングシステム

# サーバーをセットアップする

以下の要領で、「ランキングデータを取得・登録する Web API を提供するサーバー」と「ランキングデータが入っているデータベース」を作り、Fiddler を使ってアプリケーションをテストする。

1. 新しい Node.js Express 4 アプリケーションのプロジェクトを作る

2. [FilesForRankingSystem.zip](https://github.com/dsuz/network-game-dev-2019-2nd-term/raw/master/Files/FilesForRankingSystem.zip) をダウンロードして、プロジェクトのファイルに対して上書き・追加する

   - npm の Package が正常にセットアップされない場合は適宜対応する
   - pg が入っていないケースがよく起きるので、その場合はパッケージの更新などをすること

3. 以下のテーブルをデータベースに作る

   - ```sql
        CREATE TABLE public.ranking
        (
                score integer NOT NULL,
                "timestamp" timestamp with time zone NOT NULL,
                name character(20) COLLATE pg_catalog."default"
        )
        WITH (
                OIDS = FALSE
        )
        TABLESPACE pg_default;
        
        ALTER TABLE public.ranking
                OWNER to postgres;
     ```

4. Visual Studio プロジェクトのプロパティから環境変数に以下を設定する

   - ```text
     DATABASE_URL=postgres://postgres:自分で設定したパスワード@localhost:5432/postgres
     ```

5. Fiddler を使って動作確認する

   - 最初に `insert into ranking (score, name, timestamp) values(1, 'John', now());` を実行してデータを入れておくとよい
   - Composer で `http://localhost:1337/ranking` に GET リクエストを送って結果を確認する
   - Composer で `http://localhost:1337/ranking` に POSTリクエストを送って結果を確認する
     - この時ヘッダーに `Content-Type: application/x-www-form-urlencoded`  を追加し RequestBody にデータ（例: `name=Robert&score=15`）をセットして送る
   - Fiddler の Filter 機能を使い、Show only if URL contains: 1337 を設定するとやりやすいでしょう
   - POST リクエストで登録したデータを GET リクエストで参照できれば OK です

## 説明

このサーバープログラムは、/ranking という URL に GET リクエストを送ると、登録されているランキングの上位 10 名のデータを JSON で返す。

同じ /ranking に POST リクエストを送るとデータを登録する。その時、name に名前、score に点数を指定してリクエストを送り、データを登録する。

ただし、これをそのまま公開するサーバーで行うことには問題がある。なぜなら、API の URL や指定するパラメータがユーザーに知られてしまうと、不正にランキングを操作するようなデータを登録されてしまうためである。

# ゲームクライアントをセットアップする

1. Unity 2017 以上で新しいプロジェクトを作る
2. [1st_week_assets.unitypackage](https://github.com/dsuz/network-game-dev-2019-2nd-term/raw/master/UnityPackages/1st_week_assets.unitypackage) をダウンロードしてインポートする
3. /Assets/Scenes/TestRanking シーンを開いて実行し、Set Score ボタンをクリックする
   - サーバーからランキングが読み込まれれば OK です
4. ランキングが読み込まれることを確認したら、/Assets/Scenes/TestRanking/SimpleShooter シーンを開いて実行する
   - ゲーム性は「ミサイルコマンド」と同様
   - クリックでミサイルを発射する
   - ミサイルの爆発に隕石が触れると隕石は壊れてスコアが入る
   - 左上の数字がライフで、隕石が地面に接触するとライフが減る
   - ライフが 0 になったらゲームオーバー
5. ゲーム上でランキングシステムが機能していることを確認する

## 説明

ランキングシステムとゲームは独立している。ランキングシステムは /Assets/Prefabs/RankingPrefab プレハブをインスタンス化し、RankingManager.SetScoreOfCurrentPlay() を呼び出してスコアを設定することで動く。

TestRanking シーンでは、ランキングシステムを単体でテストすることができる。

ランキング表を取得するためには、UnityWebRequest クラスを使って Fiddler でやったことと同様のリクエストを行い、レスポンスを処理している。

ランキングに登録するためには、RankingManager.Entry() を呼び出す。こちらも Fiddler でやったことと同じ POST リクエストをサーバーに送っている。

# 課題

1. ランキングシステムのサーバーを localhost から heroku 上のサーバーに変更せよ
2. なんでもよいので簡単なゲーム（ゲームオーバーになる機能と、スコアのあるもの）を作り、それにランキングシステムを追加せよ
   - ランキングシステムは独立しているため、別のゲームでも使える。必要に応じてテーブルのカラムや機能を追加したり、表示を変えたりするとよいでしょう。

