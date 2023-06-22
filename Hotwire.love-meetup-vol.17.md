## 自己紹介
- いとう
    - Twitter API有料化でHotwire関連のネタをサーチしづらくなった・・・
- ひーくん
    - 案件でHotwire + ActionCableでバリバリ使ってる
- もりきよ
    - turbo-frameで部品化してる
    - partialの切り方で悩んでいる
    - partialがたくさんできる
- にゃたり
    - Stradaに動きがあった
- ランディ
    - 案件でHotwire使っている
- こみなみ
    - フリーのプログラマ
    - view componentの興味あり

## フリートーク

https://touhyosan.hotwire.love/polls/11

### framesにおけるpartialの分け方	

- partial地獄になりやすいので悩んでいる
- turbo_frame_tagのidも定数化したりしている
- frameだけ外に出したいときとは？
    - 最初は表示せずframeだけ埋め込みたいとき
    - 非同期で出したい、lazyで出したい
- idは同じでもオプションは違うときもある
- 脱線：空のdo/endは必要？→不要です
- 都度リファクタリングするしかない？
- まずはpartialの中にturbo_frame_tagを含める、でいいのでは
    - それで都合が悪くなったら外していく
- idによく使う語彙は？
    - new_ なんちゃらとか
    - 検索結果とか
- turbo streamの差し込み用idはprefixも困る
- Constモジュールを作るのはどう？
    - 悪くなさそう
    - たくさん並ぶとわけわからなくなりそう
- `ACTIVE = :active` みたいなのは意味がなさそうだが
    - 安全にはなるが管理コストは増える
- turbo_frame_tagはidをtypoするとクライアントエラーが起きる

### turbo_stream のカスタムアクションについて	

- 足りないアクションがある
    - 全員を強制的に別のページに移したい
    - 1時間経ったら「はい、終了！」でチャット参加者全員を移動させるとか
    - こんなことができるっぽい 
        - https://marcoroth.dev/posts/guide-to-custom-turbo-stream-actions
        - https://gist.github.com/ruzia/6514a81521162cd167dbb8482647ed28
        - 何度も使い回したい（scriptを毎回ベタ書きするのは避けたい）
- カスタムアクション
    - お手軽に実装できる
    - やり過ぎ注意
        - 魔改造し放題になってしまう
        - 似たようなカスタムアクションが大量発生したり
        - 「これぐらいならありそうでは」というレベルにしたい
- 画面リロードのアクションが標準でほしい
    - フォームとかないなら

### Stimulus Controller単体やCucumberでのエンドツーエンド

- テストがどこでこけたのか（JSのどこでエラーが起きたのか）、をスマートに発見する方法はないか？
- Jestを併用する？Railsらしくないのでは
    - https://discuss.hotwired.dev/t/add-a-doc-about-unit-testing-stimulus-controllers/4142
- JSのコンソールにブラウザのエラーが全部表示される

```
driven_by :selenium, using: :chrome, screen_size: [1400, 1400] do |driver_options|
    driver_options.logging_prefs = {browser: 'ALL'}
  end

teardown do
    if failed?
      puts page.driver.browser.logs.get(:browser).map(&:message)
    end
  end
```

- yet-another-selenium に移行してみるとか？
    - https://speakerdeck.com/yusukeiwaki/railsfalsesystem-speckara-playwrightwoshi-u?slide=32
    - https://github.com/YusukeIwaki/capybara-playwright-driver
- 投票さんのテストを書いてみるといいのでは！？

### GA4とTurbo Drive

- GA4でPV計測できてるか？
- 誰かやってる人いる？→みんなまだ
- https://github.com/hotwired/turbo/issues/572
    - オプションをONにすると普通の画面遷移になるらしい！？（気付きにくい……）
    - 1年以上放置？一時的な問題だった？？直ってるといいけど？
- Turbo driveがOFFになるとパフォーマンス以外のデメリットはある？
    - turbo frameが動かなくなるかも？？
    - ローカルでは再現しにくそう。怖い・・・。
- 「GTM、とりあえず切ってもらえますか？」はよくあった
- Hotwire以外のフレームワークでも問題になりそう。でも問題になってない？

### turbo_frame 用の layout が作れるらしい	

- リンク求む

### 投票さんで、ニコ生風4択選択肢アンケートの実装の提案	

- https://www.nicovideo.jp/watch/sm18191324

![Screenshot 2023-06-22 at 19.12.07.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/7465/137d321b-607d-0c73-3eb5-320b1dc6ac87.png)

- 脱線：カスタムアクションと組み合わせて強制モーダルオープン・クローズとかもできそう

## チェックアウト

- こみなみ
    - 濃い話が聞けて面白かった
    - 毎回刺激を受けてます
- にゃたり
    - トピックをたくさん消化できて濃かった
- Randy
    - いつもどおりためになりました
    - がんばらなければ
- いとう
    - インプットが高まった
- ひーくん
    - 情報の掛け合わせで可能性が広がった
- もりきよ
    - いろいろ話が聞けて楽しかった
    - ブロードキャストの可能性を感じた
    - 無理矢理要件を作って実戦投入したい

## 次回
- 7/13(木) 18:00から