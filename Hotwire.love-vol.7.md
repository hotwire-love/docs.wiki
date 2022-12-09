## ソニックガーデンからのお知らせ

無料だよ！

- [無料のオンラインプログラミング合宿 – 第3回 ソニックガーデンキャンプ - ソニックガーデンキャンプ](https://camp.sonicgarden.jp/events/11)


## チェックイン
- 自己紹介
    - いとうさん
        - まだまだ
    - いちろう
        - 最近 turbo_frame を使ったよ
        - p-jax って古の技術を turbo きっかけで知ったよ
    - にゃたり
        - なぞみかんさんを最近 watch してる
        - https://qiita.com/nazomikan/items/cee53c58162c51efdfae
    - もこさん
        - 最近エンジニアになったばかり
        - turbo の理解を深めたくて参加
    - かわたくさん
        - 最近 turbo の記事増えてきてる
    - こばやしさん
        - Next.js と Rails API Mode で開発している
        - turbo が盛り上がっているようなので情報収集にきた
    - 小南さん
        - 普段から rails を触ってる
        - 情報収集のため参加
## モブプロタイム
    - 今回のドライバーはmocoさん
    - 今日のお題はどうする？
        - ランキングを検索する
        - turbo_stream を実装してみる
    - sqlite3 で環境構築してるので一旦このまま commit
    - フォーム、テーブル、フラッシュメッセージを turbo_stream で更新することに
    - まずは投票作成リンクを turbo_stream に変更
        - 問題なく完了！
    - テーブルを partial 化してこちらも turbo_stream に変更
        - 失敗
        - サーバーエラーは起きてない
        - respond_to がなく常に redirect_to されていたのが原因？
        - respond_to で format.turbo_stream を追加して成功！
    - フラッシュメッセージを turbo_stream に
        - こちらも成功！
    - VotesController#update も対応する
        - create.turbo_stream.erb を result.turbo_stream.erb にリネーム
        - VotesController#create を render 'result' に
        - VotesController#update を render 'result' に
        - 成功！
        - フラッシュメッセージも表示
    - もこさんタイピング早い！VS Codeも使いこなしている。
    - turbo_stream.replace
        - 要素自体を置き換えたい場合に使う
    - turbo_stream.update
        - 要素の中身を入れ替えたい時
    - turbo_stream.after
        - 要素の後ろに置きたいとき
    - turbo_stream.before
        - 要素の前に置きたい時
    - after は表示順的に狙った位置に差し込みたい場合に使えそう
## チェックアウト
    - いとうさん
        - turbo_stream を直接動くのをみてよくわかった
        - 初心者にとても良い勉強
    - いちろうさん
        - にゃたりさんのナビ、丁寧で分かりやすかった
        - もこさんも、タイピング早くてさすが
    - もこさん
        - とても緊張したけど楽しかった
        - turbo_stream の update と create で共通化できるのを初めて知った
    - こみなみさん
        - turbo_stream は初めてみた
    - にゃたりさん
        - create/update はできればファイル分かれている方が良いかも
        - 拡張子で stream を指定しても redirect　には負ける
    - かわたくさん
        - turbo_stream の実際のコードを書いているところを見れて楽しかった
        - アクションの名前がややこしい
    - こばやしさん
        - みんなサラサラとコードを書いてすごい
        - JS書かずにここまでできてすごい