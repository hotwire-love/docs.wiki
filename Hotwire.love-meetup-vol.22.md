## 自己紹介
- いとう
    - Hotwireで登壇します
    - 422エラーの件をもうちょっと議論したい
- にゃたり
    - Rails + Hotwire仕事で使ってる
    - 422エラーの件調べた
    - [issueも出したが反応ない](https://github.com/hotwired/turbo/issues/1005)
- ひーくん
    - Hotwire大好き
    - 422もStradaも気になる
- ますやま
    - SGキャンプでHotwireを初めて知った
    - 概要しか知らないが興味があったので入って見た
- こみなみ
    - フリーのプログラマ
    - Ruby歴は長いがRailsは1年半ぐらい？Hotwireもそれ関連でさわっている
    - 422エラーの件を調べてた

## フリートーク
https://touhyosan.hotwire.love/polls/17

### Hotwireの魅力的な所を見てみたい	

- https://zenn.dev/shita1112/books/cat-hotwire-turbo/viewer/abstract で勉強した
- フロントは基礎的なところしかわかってない
- 昨今はJSでゴリゴリ
- Hotwire リアルタイムに更新する
- 簡単に作れる
- ActionCableを内部的に使っている（TurboStream）
- ふつうはJSが大変になってくる
- ちょっとコードを書き足すだけでリアルタイム更新できる
- 入り口はeasyだけど、奥は深い
- Turboで補えない部分をStimulusで補う
- 投票さんのPRを見ると良さそう
    - https://github.com/hotwire-love/touhyosan/pulls?q=is%3Apr+is%3Aclosed
- 道具はシンプルだけど組み合わせるとやれることはいっぱい

### 4xxの時にエラー画面が描画されない問題	
- Turbo Driveのせい
    - ヘッダ内のスクリプトに変化があればリロードする
- https://github.com/hotwired/turbo/issues/1005
- https://github.com/hotwired/turbo/pull/1006
- ワークアラウンド

```javascript 
class ApplicationController < ActionController::Base
  rescue_from ActiveRecord::RecordInvalid do |exception|
    logger.error exception.full_message

    raise exception.message
  end
end
```

### Strada

- Turbo NativeよりさらにNativeらしいお化粧ができる
- 「さらに簡単に作れるよ」ではない
- 学習するならまずTurbo Native、それからStradaへ進む方がよい

## チェックアウト

- いとう
    - 振り幅が大きくてよかった
- にゃたり
    - Hotwireの魅力 → 投票さんの再放送やりたい
- こみなみ
    - 4xxエラーの件、Rails 6の動きがよくわかってなかったので勘違いしたことがわかった
- ますやま
    - Hotwireの魅力が存分にしれた
    - Touhyouさんのコードを見てみる
    - わからないことがあれば質問します
- ひーくん
    - 振り幅の大きさがいいよね
    - ますやまさん、また来てね

## 次回
- 10/12(木) 18:30から?