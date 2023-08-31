参加者
- もりきよ
  - 最近hotwireの記事をかこうかなーと思ってるが書けてない
  - 今日の話はqiitaとかに上げて宣伝してみようかな
- こみなみ
  - 自分で使ってるアプリでhotwireをやってる
  - chatgptとかが流行ってるのでudemy
- えんどー
  - hotwireの更新がいつくるのかとgithubを眺める日々
  - 
- いとー
  - 大阪ruby会議で基調講演してくる
  - 他の人の演題でhotwireが入ってた
    - LT枠かな
    - これを機にもりあがるといいな

今日やること
- flashメッセージの実装をやるよ！

モブプロ
- 現状のflashはインスタンス変数に入れた内容をturbo_streamでだしてた
- flash.now.notice は view 側で notice だけで出せる
- 共通の partial は views/application の下に置くと楽
- bootstrap の toast は javascript で show しないと表示されない
  - 表示させる位置の調整は自前でやる必要あり
    - position: absoluteとかとか
- application.turbo_stream.erb に flash の内容を書くも動かず
  - turbo_frame の中で turbo_stream を実行してる場合、layout ファイルが無効になっている
  - そのため render 時に layout で application を指定すればでてくれる
- turbo frameの場合、layouts/turbo_rails/frame.html.erb がレイアウトとして使われる
  - turbo-rails の 1.4.0 から
  - 内容としては :head っていう yield が増えており、キャッシュコントロールを書けるようになってるようだ
  - 自分のアプリ側でファイルを配置すればオーバーライドが可能
- turbo_streamの場合は上記の layout が呼ばれないため、このやり方の場合に flash を出すことはできなかった
  - ここで時間ぎれ

チェックアウト
- いとー
  - 基調講演のリハーサル聞いてもらってありがとう
  - flash なー、modal簡単にだせるのに flash がむずいのが悩ましい
  - ここがもっとすっきりしたら
- えんどー
  - flash はちょっと浮いてるせいかあたらしい仕組みを導入するときに足枷になるなーという印象
- せーちゃん
  - たまたま右上にあったのでやってきました
  - 案件では結構使ってるが最新情報をキャッチアップできてなかったので有意義だった
- こみなみ
  - 深い話が聞けてよかった
  - flashはそのままのrailsの場合便利だけど、turboにすると大変
- もりきよ
  - flashが上手く出ない所まで突き止めれなかったので自分の宿題にする
  - flash便利なのにturboになると途端に面倒になるのが微妙
  - 良い解決策が見つけられたらいいなと思ってる、何か良いのがあれば共有する