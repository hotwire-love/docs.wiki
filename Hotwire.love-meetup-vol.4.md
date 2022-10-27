# いとうの議事録

## 自己紹介

- いとう
- 長瀬(ながせ)
    - Rails初心者 
    - Redmineプラグイン開発者
    - RedmineのイベントでLTをやるので準備中
    - RedmineにHotwireに組み込みたい
- かわたく
    - 3回目ぐらいの参加
    - TwitterクローンをHotwireで使っている
    - Turbo streamで無限スクロールができた
- はちさん
    - Techracho方面からやってきた
    - Stimulusが大好き
    - Stimulusの地味さをなんとかしたい
- いちろー
    - こたつと椅子を組み立てて疲れた
    - Turbo streamにもレイアウトファイルがあるというのを知った
    - GraphQLとNext.jsからHotwireに移行した！
- ひーくん
    - Hotwire大好き、仕事でも趣味でも使いまくり
    - Turbo 7.2.4にアップデートします
- まつだ
- のはら（miminashi）


## 前回までのあらすじ

- 投票ツールの投票さんを作る
- UIは調整さん風に
- モデル設計
    - https://miro.com/app/board/uXjVPSNbiAc=/
- コード
    - https://github.com/hotwire-love/touhyosan
- Voteが作成できるようになった

## モブプロタイム〜

- ドライバーはまつださん
- vendor/bundleが.gitignoreにないのはなぜ？
    - Rails標準のままなので追加してOK
- VoteDetailクラスを作る
- statusの型は何にする？
    - Railsのenum、integer型で
- ○△× = yes, yes_and_no, no
    - enumはハッシュか、配列か？ → enumをenumらしく使うなら後者では？（不都合が出てきたらあとで変更しましょう）
- enumは文字列でもシンボルでも代入可能
    - でも数値はダメ
- gitの操作はCUI派？GUI派？
    - RubyMineは超便利
- fields_forを使うためにaccepts_nested_attributes_forが必要
- enumでラジオボタンを作りたい
    - https://qiita.com/sazumy/items/ee18ed0ab13dcbe50864
- copilot、やりたいことをコメントを書いておくとよい？


## チェックアウト

- いとう
    - enumの使い方がわかった
- いちろー
    - enumの使いどころ、まだわからんが使ってみよう
- ひーくん
    - モブプロ楽しい
    - エディタ見れるのも楽しい
    - 認識合わせも楽しい
- ながせ
    - フォームの入れ子が全然わかってなかった、しっかり勉強したい
    - enumも勉強できた
    - copilotも便利そう
- かわたく
    - accepts〜のformの出し方難しい
    - copilotがほぼ正確だった
- まつだ
    - 初ドライバー、楽しめた
    - 投票できるところまでいけてよかった

# いちろーの議事録

* 前回までのあらすじ
    * 投票ツールの投票さんを作る
        * UIは調整さん風に
    * モデル設計
        * https://miro.com/app/board/uXjVPSNbiAc=/
    * コード
        * https://github.com/hotwire-love/touhyosan
    * Pollに対する子供の Voteの登録まではできた
* モブプロタイム！
    * 今日の開発機能
        * 投票のステータスを登録するところを作る
    * ドライバー
        * まつださん
        * WSLで開発
    * `vendor/bundle` を .gitignore に追加
    * 先ずはvotes/new に選択肢 ( vote_detail )が表示するようにする
    * VoteDetailモデルを作成
    * status は integer で Rails の enum を使う
        * 最近 TechRacho に enum の記事が載っていた
            * https://techracho.bpsinc.jp/hachi8833/2022_02_18/115735
    * status
        * DB値 ○ = 0, ▲ = 1, X =2 
        * 今回は default = 2 （少し気持ち悪いが・・）
        * ○ = yes, ▲ = yes_and_no, X =no
        * 定義の仕方は どっち？
            * 配列方式: enum :status, { yes: 0, yes_and_no: 1, no: 2 }
            * Hash方式: enum :status, [:yes, :yes_and_no, :no]
            * Hash の方が安心感がある気がするが・・・
            * 順番を気にするなら文字列で良いのでは、ということで今回は配列方式に決定！
    * git はターミナルで使うんですね
        * エディタでしか git 使えない勢が多数・・
        * rubymine のgit 機能は強力らしい
    * accepts_nested_attributes_for を使って進める
        * 評判の悪い accepts_nested_attributes_for ですが・・
    * fields_for そらで書けない
    * controller で choice 分 vote_detail を事前に作るよ
        * 画面を表示すると・・・エラー。残念
        * accepts_nested_attributes_for が漏れていた
        * 今度は成功！
    * 選択肢として radio_buttons を配置
        * enum といい感じに連携するのかな？
        * VoteDetail.statuses で collection を返してくれる
        * enum-help を使うと VoteDetail.statuses_i18n で国際化してくれる
        * 今回はなしで
        * collection_radio_buttons を使う
            * https://railsdoc.com/page/collection_radio_buttons
            * 引数難しい
    * controller の params の permit に追加
    * enum はDB値でなく値名をパラメーターとして送る必要があるらしい
    * イベントの詳細に投票結果を表示完了！