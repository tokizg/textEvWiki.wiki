[[setSI]]の第三引数に指定する立ち絵のIDは、`キャラクター名 表情番号 false`の様に構成されます。

# 説明

- キャラクター名
    
    キャラクターのIDです（例: zunda, itako）
    
- 表情番号
    
    表情を指定するための番号です。（例: 通常 = 0, 笑顔 = 1など）
    
    **※番号と表情の対応はキャラクターごとに異なる場合があります**
    
- false（同表情差分）
    
    **今回のプロジェクトでは使われないので、常にfalseと記入してください**。trueにすると読み込みエラーになります.

# 例

```
..
// ずんだもんの「喜び」を表示
setSI Left zunda 1 false
setSIVisible Left true
//イタコさんの「怒り」を表示
setSI Left itako 2 false
setSIVisible Left true
..
```

# 関連項目

[[setSI]]
[[ずんだもんのおつかい 立ち絵ID対応表]]