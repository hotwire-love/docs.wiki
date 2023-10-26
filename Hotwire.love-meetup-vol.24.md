## 自己紹介
- いとう
    - ソニックガーデンのプログラマ
- にゃたり
    - Hotwireは業務で使ってる
    - RailsWorldでHotwireネタがいろいろあったので動画を見ている
    - ActiveStorage関連でちょっとハマった
- ひーくん
    - Hotwireは昔から大好き
    - 最近は脱coffee scriptしてた
- こみなみ
    - 愛知県のフリープログラマ
    - Railsは1年半ぐらい
    - Hotwireのメルマガがある https://buttondown.email/hotwireweekly
        - 以前からあったのはこっち https://buttondown.email/hotwire

## Turbo 8のモーフィング機能で遊ぼう

モーフ機能だけなら比較的簡単に導入できたが、更新時に勝手に画面がスクロールしてしまう問題が解決できなかった。同様のissueがいくつか上がっているので、正式リリース時には直るかもしれない。

今回みんなでいじったコード（未完成）

- https://github.com/JunichiIto/osrb03-hotwire-sandbox/compare/hotwire-love-24?expand=1

参考にしたリンクのあれこれ

- 大元のネタ
  - [37signals Dev — A happier happy path in Turbo with morphing](https://dev.37signals.com/a-happier-happy-path-in-turbo-with-morphing/)
  - [Page refreshes by afcapel · Pull Request \#1019 · hotwired/turbo](https://github.com/hotwired/turbo/pull/1019)
  - [Support for page refreshes and broadcasting by afcapel · Pull Request \#499 · hotwired/turbo\-rails](https://github.com/hotwired/turbo-rails/pull/499)
- モーフ機能をがっつり応用したwebアプリの実装例
    - https://evilmartians.com/chronicles/the-future-of-full-stack-rails-turbo-morph-drive
    - https://github.com/palkan/turbo-music-drive
    - https://turbo-music-drive.fly.dev/
- 取り込んだコード
    - https://github.com/hotwired/turbo/tree/morph-refreshes
- スクロール関連
    - [Turbo \+ Bootstrap 5 Scrolls to Top on Redirect · Issue \#165 · hotwired/turbo\-rails](https://github.com/hotwired/turbo-rails/issues/165)
    - [Option to maintain current scroll position? · Issue \#37 · hotwired/turbo](https://github.com/hotwired/turbo/issues/37)
    - [Add control to preserve scroll during Drive visits by seanpdoyle · Pull Request \#1040 · hotwired/turbo](https://github.com/hotwired/turbo/pull/1040)
- その他
    - https://turbo.hotwired.dev/reference/frames#html-attributes

## チェックアウト

- いとう
    - 公式リリースされたら再チャレンジしたいですね
- にゃたり
    - 最後はもやっとしたが内部まで深く理解できたいい回だった
- ひーくん
    - 一人でやってると闇落ちしそうだったが、みんなでワイガヤできたのはよかった
    - これからも要ウォッチ
- こみなみ
    - モーフの可能性を見た
    - スクロール直ってほしい
- もりきよ
    - 途中から参加したので付いていけないところもあるが、スクロールは謎。誰がやってるんだろう
    - モーフィングはすごく便利そう

## 次回
- 11/9(木) 18:30から