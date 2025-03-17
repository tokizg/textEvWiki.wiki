##### 基本形
`textWindow characterName text`
##### オーバーロード
* `textWindow characterName text hideWindow`
* `textWindow characterName text hideWindow textSpeed`
* `textWindow characterName text hideWindow textSpeed isAuto`

### 引数
* `characterName ` 話者の名前。
* `text` テキスト本文。
###### オーバーロード用
* `hideWindow` 直後にウィンドウを隠すか？trueまたはfalse。
* `textSpeed` テキストが流れる速度の倍率。小数が使えます。
* `isAuto` プレイヤーの決定キー入力を待つか？
  * `0` はい
  * `1` いいえ

### 説明
会話ウィンドウとテキストを表示します。


### 関連項目

* [[hideWindow]]
