# 今回のテーマ

- サーバーサイドのターンベースゲーム（〇×ゲーム）を作る
- まずはサーバーサイドのみから始める
- javascript・Fiddler でのテストについて知る

# プロジェクトをセットアップする

1. Visual Studio で javascript - Node.js - Basic Node.js Express 4 Application のテンプレートを使って新しいプロジェクトを作る
2. [turn_based_server.zip](https://github.com/dsuz/network-game-dev-2019-2nd-term/raw/master/Files/turn_based_server.zip) をダウンロードして展開し、新しく作ったプロジェクトに上書きする
3. npm で missing になっているライブラリがあったら再読み込みする
4. デバッグ時のブラウザの起動はなくてよい（プロジェクトプロパティで設定できる）
   - 今回は Fiddler をクライアントとして使う

# 仕様の概要

1. データ構造
   - Room/Rooms（部屋情報、ロビー情報）
   - State （ゲーム状態）
     - Room
     - Board（盤の情報）
2. ゲームフロー
   - ルーム作成→参加→ゲーム開始→ターン
3. グローバル変数の定義方法とその使い方
4. クラスの定義とその使い方

## 参考

- [【JavaScript入門】class構文の使い方・書き方が分かるようになる方法！](https://www.sejuku.net/blog/49551#i-3) - 基本的なコンストラクタ・メソッド・プロパティ等の実装方法
- [JavaScriptのclass](https://qiita.com/jooex/items/981824f9fb494b448a08) - 複数のクラスを一つのファイルに記述して呼び出すには
- [Node.jsでグローバル変数やグローバル関数を使用する](http://info-i.net/global)

# 使い方の説明

1. サーバーを起動する
2. Fiddler をクライアントとして使い、以下のリクエストを行う
   1. 最初に部屋を作る
      - Request のメソッドは POST を選ぶ
      - URL: http://localhost:1337/room
      - Header に以下の項目を追加する
          - Content-Type: application/x-www-form-urlencoded
      - Body に以下を設定する
          - playerId=1
   2. 部屋に join する→ゲーム開始
      - Request のメソッドは POST を選ぶ
      - URL: http://localhost:1337/room
      - Header に以下の項目を追加する
          - Content-Type: application/x-www-form-urlencoded
      - Body に以下を設定する
          - playerId=2
   3. 石を置く (playerId: 1)
      - Request のメソッドは POST を選ぶ
      - URL: http://localhost:1337/game
      - Header に以下の項目を追加する
          - Content-Type: application/x-www-form-urlencoded
      - Body に以下を設定する
          - roomId=1&playerId=1&x=1&y=1
   4. 石を置く (playerId: 2)
      - Request のメソッドは POST を選ぶ
      - URL: http://localhost:1337/game
      - Header に以下の項目を追加する
          - Content-Type: application/x-www-form-urlencoded
      - Body に以下を設定する
          - roomId=1&playerId=2&x=0&y=0
   5. ゲームの状態を確認する
      - Request のメソッドは POST を選ぶ
      - URL: http://localhost:1337/game
      - Header に以下の項目を追加する
          - Content-Type: application/x-www-form-urlencoded
      - Body に以下を設定する
          - roomId=1&playerId=1
          - または roomId=1&playerId=2
   6. 以下石を置いていく（Fiddler の History 機能をうまく使おう）
3. 上記の操作を「node.js のコンソール」や「Fiddler のトレースデータ」を見ながら行い、操作とデータを関連付けてみていくこと

# 補足説明

この仕組みでは、サーバー側でターンや盤のデータを全て管理している。

この仕組みの場合、クライアントではサーバーからデータを受け取り、その度にデータをリフレッシュすることで画面を作る。

この仕組みのメリットは以下のようなものがある。

1. サーバーでデータを管理するため、チートに強い（ただしこのアプリそのものはかなり脆弱である）
2. サーバーから受け取ったデータでクライアントを再描画するため、不整合が起きにくい
3. サーバー側ですべて管理するため、開発側でアプリの使用状況を把握しやすい

デメリットとしては以下がある。

1. 毎ターン全てを描画すると若干処理速度が落ちる（ただし、通信速度と比べればさほど問題にならない）

# 課題

現在は実装されていないが必要な機能を追加せよ。

1. 自分の番ではない時に石を置こうとしてもできないようにする
2. 指定した場所に既に石があったら置き換えられないようにする
3. 勝敗判定をする
4. 勝敗が決まったらグローバル変数から部屋情報とステートの情報を消す
5. 部屋を作る時の ID の振り方を変え、オーバーフローしないようにする
6. その他、不正な操作（例: ゲームが始まっていないのに石を置こうとする、盤の範囲外に石を置く）をした時にエラーにする

※切断時の処理はクライアント作成後に作る必要があるため、現在はできない。