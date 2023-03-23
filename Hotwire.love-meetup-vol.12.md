## 自己紹介

* ひーくん
  * Hotwire 好き、趣味でも仕事でもつかってる
  * 実装でハマったとこが解決するので助かってる
* はちさん
  * 平日1日1回ブログ書いてます
* もりきよ
  * 最近 turbo_frame を使う機会がふえてきました
  * bootstrap の popover / tooltiip がうまく動かないケースがあったりとハマってます
* Ryuさん
  * Railsのエンジニアやってます
  * 仕事で Hotwire を使わざるを得なくなった
* まつださん
  * 最近コードが書けていないけど、ついていけたらいいなーと思ってます
* にゃたりさん
  * 仕事でも Hotwire を使えるようにがんばってます
  * turbo_stream のカスタムアクションが作れるらしく、面白いそうだなーと思ってます
* たかちーさん
  * 初参加です
  * 最近は Stimulus を使ってます、Turbo はまだあんまり
* こみなみさん
  * 仕事では Rails はあまり触れていない
  * Hotwire はポテンシャルはあると思うけど、かんたんにやるというのはまだ難しそうだなーというところ


## 前回モブプロで作ったモーダル機能で不具合があった話

* turboのイベントの時間差で起きたり起きなかったりした不具合
* 今回は不要な turbo_frame が turbo_stream のレスポンスに含まれていいて、frame load イベントが発火してモーダルが開いてしまう不具合があった
* 単に turbo_frame のイベントだけで制御するのではなく、モーダルのステートを判断するようなしくみが必要になることもあるかもしれない

## モブプロのブランチ運用のお話

* 今後は develop (デフォルトブランチ) をベースに進めていきます
* ある程度まとまったタイミングで develop -> main にマージしてリリースします

## Hotwireについて語る回

* Hotwire (turbo) のリリースノートを見てみる
  * 7.1, 7.2 での更新がとても多い、7.3 は比較すると控えめ
  * わりと rename の修正が多い
  * ドキュメントのインクリメンタルサーチができると嬉しい
  * （脱線）静的サイトの生成ツール何使ってますか？
    * middleman
    * 11ty
  * devise も対応してくれた
    * data-turbo-confirm の書き方もちょっと変わったような
    * status unprocessable_entity も忘れてしまいがち
  * 7.2 で Turbo.visit に turbo_frame を指定できるように
* Stimulus Controller の connect で addEventListner することの是非
  * イベントリスナーの削除もやらなきゃいけないような
  * 基本は action を使うのがベター
    * https://techracho.bpsinc.jp/hachi8833/2022_06_03/118465
  * turbo-drive のキャッシュは DOM を複製しているので、ページ遷移の際に DOM ごとイベントリスナーも消えてくれそう
    * https://turbo.hotwired.dev/handbook/building#understanding-caching
  * どうしても connect で addEventListner する必要があったときは、disconnect で removeEventListner しておくようにすればよさそう
* Stimulus Controller の名前は名詞？動詞？どっちがいい？
  * 名詞が多いかも
  * 動詞を使いたいときは --er や --able にすることもある
  * サードパーティが用意してるものも参考になりそう
    * https://www.stimulus-components.com/docs/
* Stimulus はいいやつ！

## チェックアウト

* もりきよ
  * 最近よく Stimulus を触っていて、よい仕組みだなーって思ってたとこで Stimulus 愛が聞けてよかったです
* はちさん
  * 自分の他にも Stimulus 愛を語ってくれる人がいて感激です
* にゃたり
  * Hotwire の話をするとき Stimulus 側による傾向があるけど、それだけよいライブラリですよね
* Ryuさん
  * 初めて参加させてもらいました
  * またがっつり勉強させてもらいたいなと思いました
* ひーくん
  * みんなが困ってることや愛を聞けるのはいいですね
* こみなみさん
  * いろいろ Stimulus の話が聞けてよかったです
* まつださん
  * 久しぶりでついていけないところもあったけど、話を聞けてよかったです
  * また勉強しておきたいと思います
* たかちーさん
  * 愛を語る人の話を聞いて自分の進んでる道は間違ってないのかなーと
