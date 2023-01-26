## 自己紹介
- けだるま
    - 去年からRails初めて、ポートフォリオ作成中
    - Turboを使ってる、動いて嬉しいな
- かわたく
    - Qiita書いてるturbo_confirmの記事を書いてる
- にゃたり
    - Turbo nativeを見てた
- moco
    - 3回目
    - 年末年始に個人でアプリを作った
    - Stimulusを使ってみた
    - DeviseをTurboで出したい
- こみなみ
    - （回線が厳しそう。。）
- ひーくん
    - Hotwireと日々いちゃいちゃ
    - Rails 4時代から続いてる案件にTurbo/esbuildを入れた

## フリートーク
### Hotwireでモーダルのフォーム出したい
- モーダルの表示はJSで
- フォームはturbo-frameで
- 増減するフォームもturbo-frameでがんばる
    - changeでauto submit
    - レスポンスが返るまでformはdisable
    - フォーカス制御必要
- モーダル閉じるのは画面全体を書き替える
    - アニメーションさせるのは難しいかも
- 更新後のtoastも出せるはず
- 投票さんのフォームをモーダルにしたい

### turbo nativeを見てみる
- https://github.com/hotwired/turbo-rails/blob/main/app/controllers/turbo/native/navigation.rb
- https://github.com/hotwired/turbo-rails/blob/main/config/routes.rb
- 画面が積み重なるパターンはwebで制御できそう
- モーダル出て消えるパターン
- https://github.com/hotwired/turbo-rails/tree/main/app/controllers/turbo/native の動向を見てるとStradaの進捗がわかりそう
- https://discuss.hotwired.dev/t/strada-release-date/2607/12 
- Stradaってなんですか？
    - https://hotwired.dev/
    - Web Viewをモバイルアプリに組み込みやすくする
    - 画面遷移とかをそれっぽく
- Nativeってなんですか？
    - SwiftとかJavaで作るアプリ
    - Web開発者にはハードル高い
    - 何種類も作るのはしんどい
    - Web ViewはUXがちょっと悪い、一時期下火、最近また「やれるんじゃね？」という機運
- クロスプラットフォームの話題もある
    - iOSもAndroidも同じにしたい！ 
    - 実現方法は2パターン
        - Web View
        - Flutterは自前で全部用意して描画する（iOSやAndroidの標準コンポーネントは使わない）
- ガワアプリは一般用語か？→そうっぽい
- PWAはスマートフォンにWebアプリを登録できるようにする
    - ふつうのWebアプリにJSをちょこっと追加するだけで実現できる
    - が、最近雲行きが怪しい
    - 「言ってもwebアプリ」

### TurboStreamで画面の複数箇所を更新する時のお作法ってどうするのがいいかな？

![Screenshot 2023-01-26 at 19.07.39.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/7465/dd56766c-5554-4d27-3cf8-5ecb0cf73309.png)

- 左と右のペインで別々にupdate_allしたりするとだんだんカオスになってくる
- stateとメンタルモデルをどこまで近づけられるか
- partialの命名規則でがんばる？
- dom-idに応じて自動的に動くオレオレフレームワークを作り込む？
- JSのコードはほぼ使ってない
- Hotwireでほしいもの
    - 画面全体を書き替えてもスクロール位置や入力文字を保存してほしい
    - 複数箇所指定できるturbo frameがほしい→DHHは「streamでやれ」と言ってた、がissueの例はシンプルすぎた
    - サーバーから返ってきたレスポンスをクライアントでいい感じマージしたい
- VueやReactと比較してどう？
    - JSとサーバーでコードが散らかったり、重複したり
    - Turboならほとんど素のRailsで作れる
    - 慣れてしまえばHotwireの方が速く作れる
    - 細かいところにこだわろうとすると歯がゆい / Vueだとそういうのはない
    - どの場所に汚れ仕事が発生するか、の違い
        - Hotwire的な汚れ仕事に人類はまだ慣れていない
    - この世界観が推し進められるとフロントエンドエンジニアの仕事がなくなるかも？
    - サーバーで完結する世界と、クライアントで完結する世界に二分化していく？
        - Firebaseとかはクライアントが必須
    - Web3はクライアントサイドがメイン
        - Web3が流行るとクライアントの世界が強くなるかも？

## チェックアウト

- けだるま
    - 勉強させてもらいました
    - 温かい感じで勉強になりました
- かわたく
    - 踏み込んだ実践的な話が聞けて勉強になった
- にゃたり
    - （ひーくんに同じ）
- moco
    - 会社では聞かないような話をたくさん聞けた
    - フォームを動的に増やすのをstimulusではなくturbo frameでやってみたい
- こみなみ
    - 回線が悪かったけど参加できて良かった
- ひーくん
    - しゃべりすぎましたw
    - Hotwireの話ができる場所は貴重