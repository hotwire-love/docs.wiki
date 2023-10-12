## チェックイン・自己紹介

- いとうさん
  - まだ業務では Hotwire あまりつかってない
  - Rails7.1がリリースされたので、Hotwire に関する変化はないのか気になってる
- やす
  - 技術書店にむけて Hotwire の本を書いている
  - Stimulus のドキュメントをちゃんと読んでみると
    - 新しい HTML を作成するよりはすでにある HTML を操作すると書いてある
    - もしも今後コミットメントするなら、新しい HTML を作成する処理かも
- ニャタリさん
  - Hotwire 仕事でも使ってます
  - Rails World で Turbo 8 でモーフィングというものを紹介していて、個人的に熱いなと思いました
    - https://github.com/hotwired/turbo/pull/1006
  - 以前話題になったエラーハンドリングの件でTurboにだしたPRに修正がはいろうとしていてやりとりをしているところ
    - https://github.com/hotwired/turbo/pull/1006
- もりきよ
  - Hotwire 仕事でも使ってます
  - Strada の動きが大きくありそうなので気になってます

## フリートーク

### Turbo8の "morphing" について

- 動画の説明は DHH が keynote でやっているので後で見てもらえるとよい
- Turbo Stream で部分的に DOM を指定して置換するのではなく、ページ全体の差分を抽出して部分的な要素の置き換えをするような動作を実現する
- Turbo Stream は実装が複雑になるが、morphing はサーバーサイドではページ全体のrender をすればよいので、画面の部分的な変更をあまり気にしなくて良くなる
- 仮想DOMのような動きを実現してくれる
- morphdom という概念／ライブラリは以前からあるみたい
  - hotwire との相性はとてもよさそう
- turbo-frameやturbo-streamとモーフィングの関係性はどうなってますか？
  - morphing は同じページをリフレッシュするというもので、turbo-frame/turbo-stream は部分的な置き換えをサポートするものだと思います
- 例えば、入力値にあわせた動的なフォームの変更処理も morphing を使うとやりやすくなるかもしれないですね
- 参考
  - https://github.com/hotwired/turbo/pull/1019
  - https://dev.37signals.com/a-happier-happy-path-in-turbo-with-morphing/
  - https://github.com/bigskysoftware/idiomorph


### Rails7.1におけるHotwireの立ち位置は何か変わった？

- リリースノート
  - https://railsguides.jp/7_1_release_notes.html
- Rails とは別ライブラリなので特に Rails での hotwire がらみの変化はなさそう
- turbo は現在 7.3、次は 8 になりそう
  - 機能変更としては turbo のリリース待ちになるかも
- `sassc-rails` が依存からはずれている
- 結論、変化はなさそう


### Stradaのキャッチアップはどうしたらいい？

- Strada は iOS が簡単に作れるわけではなく、そのへんは Turbo Native がやっているはず
- Strada はガワアプリをネイティブっぽく動作させることができるようになる
- サーバサイドの処理を変えれば app store を通さずに更新することができる
- 先に Turbo Native を知っておかないといけない
- joemasilotti　さんのブログをキャッチアップするとよい
- 参考
  - https://github.com/hotwired/turbo-ios/blob/main/README.md
  - https://twitter.com/joemasilotti
  - https://masilotti.com/turbo-native-workshop/


### Stimulusの CSS Classes は何が嬉しいの？

- 使ったことある人いる？
  - 今回の会にはいない
- value ではダメなのか？
- tailwind などのユーティリティクラスを意識してるのでは？
- スペース区切りの文字列を指定して、stimulus controller で扱いやすくする
- 参考
  - https://github.com/hotwired/stimulus/issues/341


### 最近のHotwireでのJavaScriptの好ましい使い方の話題

- stimulus が基本になる？
  - そうだと思う
- Hotwire.loveで開発している「投票さん」のソースが参考になるかも
  - https://github.com/hotwire-love/touhyosan


### 実践導入の温度感について

- Q.
  - 実践導入できていないのはまだ新し過ぎるからですか？
  - 合うプロジェクトがあれば実践導入したい？
  - もうちょっと枯れるの待ちたい？
- Rails 7 なら使わない理由がない
- Rails 6.1 でもいれることができる
  - Stimulus からいれるのもオススメ
  - 最初は Turbo Drive を切っておいて、部分的に turbo を有効にしていく手順がよい


## チェックアウト・感想

- いとうさん
  - 前半は玄人向けの話が多いかなと思ってたんだけど
  - 後半は初心者向けの話もあったのでよかった
- ニャタリさん
  - 今回も全体幅広い話題でよかった
  - Stimulus の CSS Classes の部分もスッキリしてよかった
- もりきよ
  - morphing がとてもワクワクする変更
  - Turbo 8 や Rails World のキャッチアップができてないので、いろいろ記事をあさってみたい
- やす
  - morphing という新しい機能が、一番の収穫だった
  - Stimulus の CSS Classes の利点がわかってよかった、tailwind を使ってどれだけうれしいか確かめてみたい
- ひーくん
  - 遅れてきたけど morphing の話が聞けてよかた
  - この後ニヤニヤしながら動画見ようと思う