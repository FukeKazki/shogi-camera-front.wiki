# 将棋カメラ／フロントエンド側

## 0. 目次
1. [Git関連規約](https://github.com/FukeKazki/shogi-camera-front/wiki#1-git関連規約)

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