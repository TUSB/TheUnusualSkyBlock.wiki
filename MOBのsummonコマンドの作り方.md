# MOB の Summon コマンドの作り方

1.13 環境の function 呼び出しで召喚する方法や直接その MOB の summon コマンドをコマブロで実行する方法では、召喚できないようになっている。

`Spawn`タグが付いたエンティティに記述されている MOB の召喚データを読み取って召喚させる。

## 召喚用エンティティになれるエンティティ

`ArmorItems`の NBT タグが付与できるエンティティを使うことができる。  
通常村人とアーマースタンドを使う。

## 召喚用エンティティの基本データ

※ここからはアーマースタンドを使うものとする。

```
/summon armor_stand ~ ~ ~ {NoAI:1b,Silent:1b,DeathTime:19s,Tags:[Spawn],ArmorItems:[{},{},{},{id:"minecraft:stick",Count:1b,tag:{}}]}
```

`Spawn`タグをつける。`Silent`,`DeathTime`を付与することで、静かに一瞬でアーマースタンドを消す。  
`ArmorItems[3]`には何かアイテムを持たせて、そのアイテムの`tag`の中に MOB の召喚データの`SpawnEntities`を書き込む

## MOB の召喚データ

`ArmorItems[0].tag`タグに記述していく。

```
tag
├ SpawnEntities #List
│ └ [ #List
│ 　 └ {
│ 　 　 ├ Tags
│ 　 　 └ Level
└ Count
```

#### ・`SpawnEntities`

召喚するモブのデータを記述する。  
以下子タグの説明。

#### ・`Tags`

召喚する MOB のデータが格納されているフォルダ、ファイルを選択する。  
v13 Mob の Mob 管理シートの召喚する MOB の Dimension,Group,AI,<SubFolder,>NameUS を記述する。参考 →[[MOBのフォルダ説明]]  
どれも最初とアンダーバーの後は大文字、アンダーバーは記述しない。  
`settings:entity/` を辿っていくと正確。

- 例
  `Tags:[Global,Ground,Blow,Sinensama]`

#### ・`Level`

召喚する MOB のレベルを指定する。  
[Level でのステータス変動](https://github.com/TUSB/TheUnusualSkyBlock/wiki/mobのステータス#成長ステータス)  
以上`SpawnEntities`の子タグの説明。

---

#### ・`Count`

召喚する MOB の数を指定する。

---

`SpawnEntities`はリスト型になっている。これにより Passengers の指定ができる。  
また、同じリストの中に複数体の MOB を入れていると、同じ Passengers の段に入れることができる。  
Passengers は`SpawnEntities[][0]`の MOB に重ねられる。  
システム上、MOB の読み込みは`SpawnEntities[-1][-1]`から読み込まれる。

## 召喚時の煙演出

召喚させるときに白い煙なようなものを表示させるかどうか選択できる。デフォルトでは表示されない。  
表示させるときは、`SpawnEntities[][].Tags`に`SpawnParticles`というタグを追加しておく。

## 指定例

- A,B,C の三体のモブを縦にならべて召喚する。
  > C  
  > B  
  > A

のように召喚される。

```
{
  SpawnEntities: [
    [
      {
        Tags: [Global,Ground,Blow,A],
        Level: 10
      }
    ],
    [
      {
        Tags: [Global,Ground,Blow,B],
        Level: 15
      }
    ],
    [
      {
        Tags: [Global,Ground,Blow,C],
        Level: 8
      }
    ]
  ]
}
```

- A, B1,B2, C1,C2,C3 のように同じ段に複数の MOB がいるように召喚する。
  > C1 C2 C3  
  > B1 B2  
  > A

のように召喚される。  
#C は B1 の Passengers に入っている。  
#B は A の Passengers に入っている。

```
{
  SpawnEntities: [
    [
      {
        Tags: [Global,Ground,Blow,A],
        Level: 10
      }
    ],
    [
      {
        Tags: [Global,Ground,Blow,B1],
        Level: 15
      },
      {
        Tags: [Global,Ground,Blow,B2],
        Level: 12
      }
    ],
    [
      {
        Tags: [Global,Ground,Blow,C1],
        Level: 8
      },
      {
        Tags: [Global,Ground,Blow,C2],
        Level: 18
      }
      {
        Tags: [Global,Ground,Blow,C3],
        Level: 14
      }
    ]
  ]
}
```

- 深淵様[DebugRoom,Ground,Blow,Sinensama]の summon コマンド例 Level:1000

```
/summon villager ~ ~ ~ {NoAI:1b,Silent:1b,DeathTime:19s,Tags:[Spawn],ArmorItems:[{},{},{},{id:"minecraft:stick",Count:1b,tag:{SpawnEntities:[[{Tags:[DebugRoom,Ground,Blow,Sinensama],Level:1000}]]}}]}
```
