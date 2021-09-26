# Callの一覧と指定方法
Mobが実行できるスキルの一覧と指定方法を説明する。

## 指定方法
`AI.Death`,`AI.Time`,`AI.Damage`,`AI.Passenger.Call`,`AI.Turn[].Skill[].Call`で指定する。  
リスト形式になっており、リストに入れたスキルから等確率で1つ選択される。10個までスキルを登録できる。
```
root #List
└ {
　 ├ Name
　 └ <追加データ>
```

#### ・`Name`
必須。スキル名を指定する。

#### ・`<追加データ>`
実行するスキルのデータを追加する。

## スキル一覧
スキル名とその内容、スキルの追加データについてまとめる。

| スキル名 | 追加データ | 子タグ | 内容説明 |
| ------- | --------- | ------ | -------- |
| "Kill" |  |  | Mobをキルする。 |
| "Spawn" | SpawnEntities |  | [SpawnEntities](https://github.com/TUSB/TheUnusualSkyBlock/wiki/MOBのsummonコマンドの作り方#MOBの召喚データ)で指定したMobを召喚する。 |
| "Step" | Direction |  | 指定方向に指定速度でMobを飛ばす。  floatのリスト型。  Direction[0]は水平方向、Direction[1]は垂直方向で、デフォルトはMobの向きの相対向きとなる。  0.01単位で指定する。 |
|  | Absolute | Horizontal | Directionの方向決定方法を指定する。1b\|trueの場合`Direction[0]`が絶対向きになる。 |
|  |  | Vertical | 1b\|trueの場合`Direction[1]`が絶対向きになる。 |
|  | DirectionRange |  | floatのリスト型。  各方向のばらつき度を指定する。0以上の指定をする。  Direction[0]が-30f、DirectionRange[0]が60の場合、-30+(0\~60)=-30\~30となる。 |
|  | Speed |  | 飛ばす速度を指定する。 0.01単位で指定する。 |
|  | Target |  | Targetを探索し、そのエンティティに視線を向ける。  [`AI.Turn[].Target`](https://github.com/TUSB/TheUnusualSkyBlock/wiki/mob%E3%81%AEAI#target)と同じ形。 |
|  |  |  |  |

## 指定例
* ダメージを受けたら深淵様を召喚する
```
{
  AI: {
    Damage: [
      {
        Name: "Spawn",
        SpawnEntities: ["Global","Ground","Blow","Sinensama"]
      }
    ]
  }
}

```