
`setSIVisible ImageName true|false`

### オーバーロード

`setSIVisible ImageName true|false alphaOfImage`

### 引数

`ImageName` 立ち絵を表示する先。
 * `Left` 左
 * `Right` 右
 * `Center` 中央

`alphaOfImage` 立ち絵の透明度です。0~1で指定してください。

### 説明

`ImageName`で指定したImageの表示/非表示を設定します。
このコマンドだけでは立ち絵は表示されません。このコマンドの前に[[setSI]]を使用してください。

### 例

左右に立ち絵を表示します。
```text:example1.txt
begin 0
setSI Left zunda 0 false
// 左側にzundaの立ち絵を表示
setSIVisible Left true
delay 3
// 立ち絵を非表示
setSIVisible Left false
delay 3
// 立ち絵を半透明で表示
setSIVisible Left true 0.5

ENDING
```