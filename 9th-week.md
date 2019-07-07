# 今回のテーマ

- Photon を使ってターンベースのゲームを作る

# TicTacToe（〇×ゲーム）をローカルで動かす

1. Unity の Project に [tictactoe_local.unitypackage](https://github.com/dsuz/2019-1st-term-network-game-development/raw/master/UnityPackages/tictactoe_local.unitypackage) をインポートする
   - Package は 2018.2.21f1 で作成した
2. TicTacToe シーンを実行し、ゲームの内容を確認する

# TicTacToe をネットワーク対応する

1. [Photon](https://www.photonengine.com/ja/photon) にサインインして、ダッシュボードから新しく Photon Realtime のアプリケーションを作る
   - 名前はなんでもよいが、TicTacToe（〇×ゲーム）とするとよいでしょう
   - アプリケーション ID をコピーするため、ブラウザは開いたままにしておきましょう
2. Unity の Project に [Photon Unity Networking 2](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922) をインポートする
   - インポート完了時に AppId を設定するダイアログが表示されるので、Photon ダッシュボードから先ほど作ったアプリケーションのアプリケーション ID をコピーして貼り付ける
   - アプリケーション ID の設定をスキップしてしまった場合は、PhotonServerSettings アセットからアプリケーション ID を設定できる
3. [tictactoe_pun.unitypackage](https://github.com/dsuz/2019-1st-term-network-game-development/raw/master/UnityPackages/tictactoe_pun.unitypackage) をインポートしてスクリプトを更新する
   - [TTTManager の更新内容](https://github.com/dsuz/3rd-term-3d-game/commit/a491db8771c3433f7bc333299aba734e09912ec5#diff-607ce86fcee033a56dcaded22b889d11)
   - [CheckController の更新内容](https://github.com/dsuz/3rd-term-3d-game/commit/a491db8771c3433f7bc333299aba734e09912ec5#diff-ad4a66e4b2e655297c2b38d0551c4bad)
4. CheckPrefab に Photon View コンポーネントを追加する
5. シーン上の Manager オブジェクトに Photon View コンポーネントを追加する
6. BtnStart の OnClick の参照がはずれているので、TTTManager.OnClickStartButton に設定し直す
7. クライアントが２つ必要なので、Build Settings で TicTacToe シーンを 0 番に追加して、アプリケーションをビルドして実行する

## 参照

[RPCs and RaiseEvent](https://doc.photonengine.com/ja-jp/pun/v2/gameplay/rpcsandraiseevent)

上記のドキュメントには以下の事が書かれている。

- 以下を行うことで、コンポーネントの関数をリモートで呼び出せる
  1. Photon View コンポーネントをオブジェクトに追加する
  2. MonoBehaviour の代わりに MonoBehaviourPunCallbacks を継承し、`PhotonView photonView = PhotonView.Get(this);` を実行する
  3. PhotonView.RPC で指定した関数をリモートで呼び出す

# 課題

1. じゃんけんを行うプログラムを作り、ネットワークで対戦できるようにせよ
   - ローカルで動くじゃんけんプログラムは [rockpaperscissors_local.unitypackage](https://github.com/dsuz/2019-1st-term-network-game-development/raw/master/UnityPackages/rockpaperscissors_local.unitypackage) として用意したが、これを改造しても、自分で１から作ってもよい
2. ターンベースのゲームを作り、ネットワークで対戦できるようにせよ
   - もしこれをやりたい場合は、既存のゲームなのか、これから作るのか、どのようなゲームなのかをあらかじめ知らせておいてくれるとよいでしょう
3. 先週のランキングシステムを適当なゲームに追加せよ