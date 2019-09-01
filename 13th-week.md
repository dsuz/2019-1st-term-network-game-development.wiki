# 今回のテーマ

- 審査会の準備
- NCMB を使う
- 後期の希望を聞く

# ヒアリングすること（その１）

- 審査会に向けてどのジャンル（ランキング・ターンベース・リアルタイム）で制作しようとしているか
- 制作中だが詰まっていることはないか

# Nifty Cloud Mobile Backend (NCMB) を使ってランキング機能を実装する

## NCMB のアカウントを作る

1. https://console.mbaas.nifcloud.com/login から「新規登録」をクリックし、アカウントを作ってログインする
2. アプリの新規作成画面に移動するので、ranking と名前を付ける
3. アプリケーションキーとクライアントキーが表示されるので、この画面は開いたままにしておく

## ゲームをインポートする

1. 新しくプロジェクトを作り、[1st_week_assets.unitypackage](https://github.com/dsuz/network-game-dev-2019-2nd-term/raw/master/UnityPackages/1st_week_assets.unitypackage) をインポートする
2. [NCMB の github リポジトリ](https://github.com/NIFCloud-mbaas/ncmb_unity/releases)から NCMB 4.0.1.zip をダウンロードする
3. ダウンロードした zip ファイルを展開し、得られた unitypackage ファイルをプロジェクトにインポートする
4. SimpleShooter シーンに新しく NCMBSettings という名前のオブジェクトを作る（※）
5. NCMBSettings に NCMB Settings コンポーネントを追加し、Application Key と Client Key を設定する
6. [RankingWithNCMB.unitypackage](https://github.com/dsuz/network-game-dev-2019-2nd-term/raw/master/UnityPackages/RankingWithNCMB.unitypackage) をインポートしてスクリプトを更新する
7. ゲームをプレイしてランクインする
8. NCMB にログインして「データストア」から HighScore を見て、データが登録されていることを確認すること
9. 今回パッケージで更新したのは RankingManager であるが、[以前と](https://github.com/dsuz/network-game-dev-2019-2nd-term/blob/master/Assets/Scripts/Ranking/RankingManager.cs)比較してどこが変わったのか確認すること

（※）名前に依存しているので、必ず "NCMBSettings" という名前のオブジェクトに NCMB Settings コンポーネントを追加すること

## 参考

- [NCMB クイックスタート](https://mbaas.nifcloud.com/doc/current/introduction/quickstart_unity.html)
- [ランキングを作る](https://mbaas.nifcloud.com/doc/current/datastore/ranking_unity.html)
- [NCMB サンプル&チュートリアル](https://mbaas.nifcloud.com/doc/current/tutorial/tutorial_unity.html)

# ミドルウェアについて

製品として提供されている主なミドルウェアは以下のものがある。それぞれ提供している機能が異なるので、組み合わせて使うことになる。

- [Photon](https://www.photonengine.com/ja/photon)
  - 主な提供している機能
    - リアルタイム同期・呼び出し
    - チャット
    - ボイスチャット
  - 最も先行していてメジャーなミドルウェア
- [Nifty Cloud Mobile Backend (NCMB)]([https://mbaas.nifcloud.com](https://mbaas.nifcloud.com/))
  - 主な提供している機能
    - プッシュ通知
    - 認証
    - データ管理
    - 位置情報検索
  - 日本の会社が作っているので日本語マニュアルが充実している
- [モノビットエンジンクラウド](https://web.cloud.monobitengine.com/top)
  - 主な提供している機能
    - リアルタイム同期・呼び出し
    - チャット
  - 日本の会社が作っているので日本語マニュアルが充実している
- [Playfab](https://azure.microsoft.com/ja-jp/services/playfab/)
  - 主な提供している機能
    - 認証
    - ランキング
    - データ管理
    - プッシュ通知
    - 課金
  - Microsoft が推している
  - 日本語マニュアルがほとんどない
- [Unity Networking (uNet)](https://unity3d.com/jp/learn/tutorials/topics/multiplayer-networking/networking-player-movement)
  - 廃止予定なので今から学ぶのはどうかと思います
- [Connected Games](https://unity3d.com/jp/partners/google/connectedgames)
  - Unity Technologies と Google が共同開発している Unity 2019 から追加された新しいネットワークゲームを作るライブラリ
  - まだ私も使ったことがない

## ヒアリングすること（その２）

- どのような「ネットワークゲーム」を作りたいか
- サーバー開発がしたいのか・ゲームが作りたいのか