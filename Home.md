Welcome to the shogi wiki!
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

boards
  |-{id}
    |-
```