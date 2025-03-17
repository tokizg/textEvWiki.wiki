`delay second`

### 引数

`second` 待機する秒数。
### 説明

次のイベントを`second`秒後に実行します。

### 例

```
begin 0
textWindow "" "3秒間立ち絵を表示する"
setSI Left zunda.0.false
setSIVisible Left true
delay 3
setSIVisible Left false
textWindow "" "おしまい"
ENDING
```