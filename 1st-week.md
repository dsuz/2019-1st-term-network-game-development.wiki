# 授業の流れの説明
- ネットワークゲームを作る
    - クライアント (Unity)
    - サーバー (node.js, javascript)
    - 通信（プロトコル、HTTP）
- Photon を学ぶ
- node.js を作った Web アプリケーションの作り方を学ぶ

（※）第２ターム以降で [Connected Games](https://blogs.unity3d.com/jp/2018/08/02/evolving-multiplayer-games-beyond-unet/) を取り扱うかもしれません。

# 環境の確認
1. Unity と Visual Studio がインストールされ、正しくセットアップされているか確認する
1. Unity のバージョンと Unity Hub
1. バージョンの確認方法と読み方

（※）この授業では Unity 2018.2, Visual Studio 2017 を標準とします。第２タームでは Visual Studio 2019 を標準にするかもしれません。

# 今回やること
今回は Photon を使ったネットワークを学ぶ。まずは Photon のサービスに登録し、SDK とサンプルをダウンロードして実行し、どのようなことができるか知る。その後、簡単なネットワークアプリを作成する。

1.  [photon のサイト](https://www.photonengine.com/ja/photon) でユーザー登録し、サインインする
1. 新しくアプリを２つ作る。設定は次の通り
    1. Photon の種別: Photon Realtime, アプリケーション名: test realtime
    1. Photon の種別: Photon Chat, アプリケーション名: test chat
    1. 作ったアプリケーションのアプリケーション ID がどこに表示されているか確認する

# SDK をプロジェクトにインポートし、初期設定をする
1. アセット [PUN2 - Free](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922) をインポートする（API Updater は通してよい）
1. PUN Setup にさっき作った Photon Realtime のアプリケーション ID をコピペする（これは誤って Skip してしまっても問題ない）
1. Project から PhotonServerSettings を探し、インスペクタから Settings の下にある App Id Realtime と App Id Chat にそれぞれアプリケーション ID をコピペする
1. メニューの Window > Photon Unity Networking の下にあるものをチェックしておく

※「Realtime の App Id を入れないと実行できない」ことに注意すること

# SDK に含まれるサンプルを実行する
1. Build Settings を確認し、Windows アプリケーションをビルドする
1. ビルドしたアプリケーションを２つ起動し、Basics と Feature Demos を操作してみる
1. 一通り操作方法がわかったら、アプリを共有して、各自でアプリを起動して互いに接続し、操作してみる

# 簡単なネットワークアプリを作る
## 準備
1. [Standalone.unitypackage](https://github.com/dsuz/2019-1st-term-network-game-development/raw/master/UnityPackages/Standalone.unitypackage) をダウンロードしてプロジェクトにインポートし、GameScene を実行して動作を確認する

## 接続処理を作る
1. 新しいスクリプト [NetworkManager](https://github.com/dsuz/2019-1st-term-network-game-development/blob/d0e5402799e948dde83cd6735835c85a039ca6f7/Assets/NetworkManager.cs) を作る
3. シーンに Empty Object を配置し、名前を Manager に変えて NetworkManager コンポーネントを追加する
1. 実行して Console の出力を確認する
2. ビルドして、ビルドした実行ファイルと Unity Editor を両方実行し、Console の出力を確認する

## キャラクターの位置情報を同期する
1. PlayerPrefab オブジェクトに対して以下の設定をする
    1. Player Controller (Script) を無効にする
    2. Photon View コンポーネントを追加する
    3. Photon Transform View コンポーネントを追加する
    4. Photon View の Observed Components に同じオブジェクトの Photon Transform View コンポーネントをドラッグ＆ドロップして追加する
    5. Prefab 設定の Apply ボタンをクリックしてシーン上での設定変更をプレハブに反映させる
    6. プレハブ /Assets/Resources/PlayerPrefab に設定が反映されていることを確認する
1. シーン上の PlayerPrefab を無効にするか削除する
2. スクリプト NetworkManager の OnJoinedRoom() 内の SpawnPlayer の呼び出しをコメントインする
3. 実行して、部屋に参加した後にプレイヤーが生成されることを確認する
4. ビルドして、複数のアプリを起動したり Unity Editor からも実行して位置情報が同期されることを確認する

## キャラクターのアニメーション情報を同期する
1. プレハブ /Assets/Resources/PlayerPrefab に対して次の設定を変更する
    1. Photon Animator View コンポーネントを追加する
    1. Photon Animator View の Synchronize Parameters をすべて Discrete にする
    1. Photon View の Observed Components に Photon Animator View を追加する
1. ビルドして、複数のアプリを起動したり Unity Editor からも実行してアニメーションが同期されることを確認する

## 解説
1. Network Manager では以下のことをやっている。
    1. サーバーに接続する (Connect)
    1. マスターサーバーへ接続する
    1. ロビーに入る (Join Lobby)
    1. ランダムな部屋に入る (Join Random Room)
    1. 部屋に入れたらゲーム開始/部屋に入れなかったら、新しい部屋を作って (Create Room) 入室し、ゲーム開始
1. Photon View コンポーネントでは何をクライアント間で同期させるのか設定する
    1. Photon Transform View コンポーネントで Transform を同期させられる
    1. Photon Animator View コンポーネントで Animator（のパラメーター）を同期させられる
    1. Photon View コンポーネントの Observed Component 追加することで、どのオブジェクトのどのコンポーネントを同期するのかを

参考

- [MonoBehaviourPunCallbacks Class Reference](https://doc-api.photonengine.com/en/pun/v2/class_photon_1_1_pun_1_1_mono_behaviour_pun_callbacks.html)

# 学習リソース
- [Software Design 2018.8 特集 スマホゲームはなぜ動く？](https://gihyo.jp/magazine/SD/archive/2018/201808)
- [Photon Unity Networking チュートリアル](https://doc.photonengine.com/ja-jp/pun/current/demos-and-tutorials/pun-basics-tutorial/intro)
