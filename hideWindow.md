`hideWindow`

### 引数

引数はありません。

### 説明

直前に表示された`textWindow`のウィンドウを隠します。

### 例

```text:example.txt
textWindow "キャラクター１" "ぬわ"
//ここでウィンドウが消える
hideWindow
delay 1
textWindow "キャラクター１" "ぬわ"
ENDING
```

### 関連項目

* [[textWindow]]