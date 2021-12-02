## Firebase
### Firestore データ構造
```
users
  |-{id}
    |-handleName: string
    |-id: string
    |-thumbnailImagePath: string
    |-score
      |-loss: number
      |-win: number

games
  |-{id}
    |-id: string
    |-sente: ref
    |-gote: ref
    |-startTime: timestamp
    |-endTime: timestamp
    |-handicap: "平手"
    |-status: "対局中" | "先手勝ち" | "後手勝ち"

boards (バックエンド側専用)
  |-{id}
    |-
```

### Realtime Database
棋譜を以下の[BNF記法](https://ja.wikipedia.org/wiki/バッカス・ナウア記法)に従って記述する。

- <指し手> ::= <移動先座標><駒><移動元座標> | <移動先座標><駒><修飾子><移動元座標> | <移動先座標><駒><修飾子>
- <移動先座標> ::= <漢数字><アラビア数字> | "同"
- <駒> ::= "玉" | "飛" | "龍" | "角" | "馬" | "金" | "銀" | "成銀" | "桂" | "成桂" | "香" | "成香" | "歩" | "と"
- <装飾子> ::= "打" | "成"
- <移動元座標> ::= (<アラビア数字><アラビア数字>)
- <アラビア数字> ::= "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"
- <漢数字> ::= "一" | "二" | "三" | "四" | "五" | "六" | "七" | "八" | "九"

例: "7六歩(77)", "3四歩(33)", "同歩(23)", "2一歩打", "1九角成(82)"

```
database
  |-{id}
    |-{index}: string
```