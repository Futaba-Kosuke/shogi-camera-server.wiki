# 将棋カメラ／バックエンド側

## 0. 目次
1. [Git関連規約](https://github.com/Futaba-Kosuke/shogi-camera-server/wiki#1-git関連規約)
2. [Firebase構造](https://github.com/Futaba-Kosuke/shogi-camera-server/wiki#2-firebase構造)

## 1. Git関連規約

### - コミット規約

#### 原則

```
1行目：{Prefix}: {要約} ({#issue番号})  
2行目：空行  
3行目：{（Option）変更した理由（内容、詳細）}  

# 例1 バグ修正など
Fix: Hello Worldできないバグを修正しました (#1)

# 例2 機能追加など
Add: データベースからのデータ取得を実装しました (#2)

# 例3 3行目の補足情報が必要な場合
Add: データの差分取得処理を実装しました (#3)

データの取得そのものの処理は未実装なのでモックを実装しております。
```

#### Prefix

|  Prefix  |  Description  |
| ---- | ---- |
|  Fix  |  バグ修正  |
|  Add  |  新規機能追加  |
|  Update  |  機能修正（バグではない） |
|  Clean  |  リファクタリング |
|  Remove  |  削除（ファイル、フォルダ） |

### - ブランチ名

#### 原則
```
{prefix}/#{issue番号}_{要約}

# 例1 機能追加・修正など
feature/#1_hello-world

# 例2 バグ修正など
hotfix/#2_hello-world
```

| Prefix | Description |
| -- | -- |
| feature | 機能追加・修正など |
| hotfix | バグ修正など |

## 2. Firebase構造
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

例: `7六歩(77)`, `3四歩(33)`, `同歩(23)`, `2一歩打`, `1九角成(82)`

```
database
  |-{id}
    |-{index}: string
```