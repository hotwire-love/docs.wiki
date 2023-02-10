## 自己紹介

- いとー
  - devise の Hotwire 対応にいっちょかみしてます
  - ドキュメントの日本語化とかしてる
- ひーくん
  - Stimulus をやったことない人に教えるにはどうしたらいい？で悩んでる
- moco
  - get request で turbo_stream をつかってみてる
  - テック記事も書いたよ: https://twitter.com/mocomou_/status/1622415691034034176
- もりきよ
  - 初参加ですが、今回から運営に加わります
  - 今回はがんばって議事録とらせてもらいます
- にゃたり
  - Rails で I18n.l に nil 渡して落ちるあるあるだけど、実はデフォルト値が渡せることがわかった
  - => `I18n.l some_date, default: "-"`
- けだるま
  - また来ました
  - 個人開発アプリで turbo_stream を websocket のやつだけで実装してみたらうまくいかなくて調べてる
- かわたく
  - data-turbo-confirm について記事書いたよ: https://qiita.com/kwtuku/items/4f0b4b94750bbd19c0c9
- はっしー
  - 素の Rails で画面の動きを出そうと思って Vue.js をかじろうと思ったが Hotwire 「え、これでできるん？」となって参加

## モブプロで投票ツール作り

- ドライバ: かわたく
- 前回のおさらい
  - 投票(POST)すると画面上部の一覧に反映される機能をつくった
  - 他の人が編集した内容も websocket で一覧画面を更新できるようにした
- 本日のお題
  - モーダルフォームを Hotwire でつくろう

### イメージのすりあわせ

- bs modal を利用するとよさおう
- モーダルに turbo_frame を埋め込む
  - 最初にフォーム html を埋め込んでおく方法と、turbo-frame src でフォームを取得する方法がある
- モーダルの閉じ方は2通りありそう
  - turbo_stream で modal を閉じるのをなんとかする 
  - turbo:submit イベントで modal を閉じる処理を仕込んでおく
- 参考
  - https://www.bearer.com/blog/how-to-build-modals-with-hotwire-turbo-frames-stimulusjs

### モブプロ

- リンクをクリックで bs modal を開けるように
- modal-body の中に turbo_frame を仕込む
  - turbo_frame の id はフォームのレスポンスと揃えないといけない
  - loading="lazy" をつけると、モーダルを開いたときにリクエストされる
- バリデーションエラーは表示される？
  - turbo_frame があるだけで表示される
  - 画面が見切れてるとエラーに気づきにくい
    - フラッシュメッセージを表示できるとよさそう
    - 自動的に上にスクロールしてくれるとよい
      - autoscroll, data-autoscroll-behavior="start" 属性を利用すればうまくいく
- 正常に登録できたとき
  - modal の DOM ごと消す案 => NG
    - body 要素に bootstrap のクラスが差し込まれるので、それを戻す必要がある
  - turbo_stream.update の中に javascript タグを仕込んだら発火する
  - 素の script タグであれこれやるよりは stimulus で消す処理を書くほうがスッキリしそう
  - modal を消す stimulus コントローラを仕込んだ div 要素を turbo_stream を返すとどう？
    - 開いているモーダルの JS インスタンスがとれなくて難しい
  - modal 要素に開く／閉じるを処理する stimulus controller を仕込む
    - 開くボタンクリックで modal.show()
    - turbo:submit-end の success で modal.hide()
- 再度モーダルを開くとモーダルの中がフォームでなくなる
  - 更新成功の turbo_stream で、モーダルの中の turbo_frame を新しい turbo_frame 要素で replace

## チェックアウト

- いとー
  - なんとか新規作成のモーダルが完成
  - 表示はよかったけど、閉じるのがくるしい、もっと必殺ワザみたいのがあるといいな
- ひーくん
  - みんなであーでもないこーでもない言いながらワチャワチャ作るの楽しい
- もりきよ
  - 議事録かくのめちゃ忙しいです、清書して公開するのでみんな見てね
- にゃたり
  - 頭の中では動きを考えていたけど、実際に実装することができてよかった
- moco
  - github にあがったら復習してみる
  - たのしかった
- けだるま
  - モブプロってこうやってやるんだな、勉強になった
  - 次回も参加したい
- はっしー
  - ちょっとむずかしいことやろうと思うと要素をいじれるようにならないといけないな、勉強になった
- かわたく（ドライバ）
  - なんとかみんなのおかげでうごくものができた、よかった

## 番外編

懇親会で出た参考記事
- https://www.hotrails.dev/articles/rails-modals-with-hotwire