# 今回のテーマ

- 位置情報の同期 ＋ RPC を組み合わせたゲームを作る
- まずは Photon を使う
- ゲームの内容は「障害物競争」です

# プロジェクトをセットアップする

1. [Photon](https://www.photonengine.com/ja/photon) にサインインして、ダッシュボードから新しく Photon Realtime のアプリケーションを作る
   - 名前はなんでもよいが、Obstacle Race（障害物競争）とするとよいでしょう
   - アプリケーション ID をコピーするため、ブラウザは開いたままにしておきましょう
2. Unity の Project に [Photon Unity Networking 2](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922) をインポートする
   - インポート完了時に AppId を設定するダイアログが表示されるので、Photon ダッシュボードから先ほど作ったアプリケーションのアプリケーション ID をコピーして貼り付ける
   - アプリケーション ID の設定をスキップしてしまった場合は、PhotonServerSettings アセットからアプリケーション ID を設定できる
3. [obstacle_race.unitypackage](https://github.com/dsuz/2019-1st-term-network-game-development/raw/master/UnityPackages/obstacle_race.unitypackage) をインポートする
7. クライアントが２つ必要なので、Build Settings でシーンを 0 番に追加して、アプリケーションをビルドして実行する

# アプリケーションのログを表示する

1. [マニュアル - ログファイル](https://docs.unity3d.com/ja/current/Manual/LogFiles.html)を参照し、「ビルドしたアプリケーションのログ ファイル」を特定し、開いて中身を確認する
2. PowerShell で以下のコマンドを使い、ログを監視する
   - ```Get-Content <ファイル名> -wait  -tail  0```
   - 参照: [Get-Content + tail](https://www.google.com/search?q=PowerShell+"Get-Content"+"tail")
   - tail は linux では標準だが、Windows ではツールをインストールしたりひと手間かかる
3. ビルドしたアプリのログを確認する方法を知っておくこと

# サンプルアプリの説明

1. サーバー接続時の流れを知る
2. クライアントは以下の通信をしている
   - PlayerPrefab は Photon View を使って Transform(Position) を同期している
   - NetworkManager は Photon View を使って RPC を使い、以下のことをしている
     1. 同時にゲームスタートする
     2. ゴールタイムをクライアント間で交換し、どちらが勝ったか判定している

# 参照

1. [Photon チュートリアル](https://doc.photonengine.com/ja-jp/pun/current/demos-and-tutorials/pun-basics-tutorial/intro)
2. [PUN チュートリアル](https://doc.photonengine.com/ja-jp/pun/current/demos-and-tutorials/photon-unity-and-networking-links)
3. [RPCs and RaiseEvent](https://doc.photonengine.com/ja-jp/pun/v2/gameplay/rpcsandraiseevent)
   - 上記のドキュメントには以下の事が書かれている。
     - 以下を行うことで、コンポーネントの関数をリモートで呼び出せる
       1. Photon View コンポーネントをオブジェクトに追加する
       2. MonoBehaviour の代わりに MonoBehaviourPunCallbacks を継承し、`PhotonView photonView = PhotonView.Get(this);` を実行する
       3. PhotonView.RPC で指定した関数をリモートで呼び出す

# 課題

３～４人でチームを組んで作業せよ。

1. 現在は２人プレイだが、３人または４人以上で同時プレイできるように修正せよ
2. シーンの障害物を工夫してゲームプレイに変化を持たせよ
3. 各プレイヤーに異なる色をつけるようにせよ
4. プレイヤー情報（Player1, Player2, etc.) を画面に表示せよ
5. タイムの情報を画面に表示せよ
6. どちらが勝ったのかを画面に表示せよ
7. スタート時にカウントダウンをするようにせよ
8. その他、改造する内容を考えて改造せよ