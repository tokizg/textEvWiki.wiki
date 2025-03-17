
`setSI ImageName SpriteName`

### 引数

`ImageName` 立ち絵を表示する先。
 * `Left` 左
 * `Right` 右
 * `Center` 中央

`SpriteName` 表示する立ち絵。記法については[[立ち絵のIDについて]]を参照のこと.

### 説明

`ImageName`で指定したImageに`SpriteName`で指定した立ち絵をセットします。
このコマンドだけでは立ち絵は表示されません。立ち絵を表示するには、このコマンドの後に[[setSIVisible]]を使用してください。

### 例

左右に立ち絵を表示します。
```text:example1.txt
begin 0
setSI Left zunda 0 false
// 左側にzundaの立ち絵を表示
setSI Right zunda 0 false
// 右側にzundaの立ち絵を表示
setSIVisible Left true
setSIVisible Right true
delay 3
// 立ち絵を非表示
setSIVisible Left false
setSIVisible Right false
ENDING
```