# Calcファンクションの使い方
名前空間`calc:`には、各種計算を行うファンクションがたくさん入っている。  
ここでは、それぞれできることと使い方についてまとめる。

## 目次
* [乱数生成](#random)  
* [投てき物速度方向指定](#throw_projectile)
* [幾何学計算](#geometry)  
  * [距離取得](#geometry_distance)  
  * [前方探索](#geometry_search_forward)
  * [UUIDエンティティのtp・返却](#geometry_uuid_entity)
* [総和・総積計算](#list)
* [累乗計算](#power)
* [bit演算](#bit)
* [テキスト表示](#show_text)
* [各種取得](#get)  
  * [特定方向角取得](#angle)
* [各種セット](#set)
  * [視点ランダム](#random_rotation)  
* [ターゲット特定](#target)  
  * [遠距離ターゲット特定](#caster)


## 乱数生成
<a id="random"></a>
* 使用用途  
0~65535の乱数を取得する。  
functionからはstore resultで取得、チャット・コマンドブロックからは `$RndMWC Random`を参照する(**変更禁止**)。  
* 使用方法  
`function calc:random`  
`execute store result score _ _ run function calc:random`

## 投てき物速度方向指定
<a id="random"></a>
* 使用用途
このfunctionを実行したエンティティの`Pos`を`Motion`に代入する。  
NoGravityを付与していると2tick後に解除されるが、`NoGravity`をTagsに入れておくとその後再付与される。  
* 使用方法  
##### 投てき物を近くのプレイヤーに向かって飛ばす。
`execute as <projectile> facing entity @a[limit=1,sort=nearest] positioned 0.0 0.0 0.0 positioned ^ ^ ^1.15 run function calc:throw_projectile/`

## 幾何学計算
<a id="geometry"></a>
### 距離取得
<a id="geometry_distance"></a>
* 使用用途  
エンティティ間の距離を取得する。  
store resultや`_ Ret`の参照で取得することができる。
* 使用方法  
基準となるエンティティをasに、距離を取りたいエンティティをatに指定してfunctionを実行する。  
##### モブを基準に、プレイヤーとの距離を計算する。
`execute as @e[type=Mob,limit=1] at @a[limit=1,sort=nearest] store result score _ _ run function calc:geometry/distance/`

### 前方探索
<a id="geometry_search_forward"></a>
* 使用用途  
エンティティの視点方向前方に(Blockがある|モブがいる)かを確認する。  
探索を終了した地点には`0-0-0-0-0`が存在する。  
* 使用方法  
`calc:`ストレージにデータを指定する。
```
SearchForward:{
  Loop: double 探索距離(m)
  Stop: [Block,Mob] 探索を終了する条件
  Align: byte 1bのときalign xyz
}
```  
・`Loop`  
探索する距離を0.01単位で指定する。  

・`Stop`  
探索を終了する条件を指定する。`[]`,`[Block]`,`[Mob]`,`[Block,Mob]`が有効。  

・`Align`  
`1b`のとき`0-0-0-0-0`の位置が`align xyz positioned ~0.5 ~ ~0.5`と同じように調整される。

##### 目線の高さから5mのうちブロックに当たるまで探索する。
```
data modify storage calc: SearchForward set value {Loop:5,Stop:[Block]}
execute anchored eyes positioned ^ ^ ^ anchored feet run function calc:geometry/search_forward/
```

### UUIDエンティティのtp・返却
<a id="geometry_uuid_entity"></a>
`funciton calc:geometry/tp_00000`、`function calc:geometry/tp_00001`を実行すると、実行位置にUUIDエンティティがtpする。  
`execute as <UUIDエンティティ> run funciton calc:geometry/return_marker`を実行すると、UUIDエンティティが`area:control_area 5 5 5`にtpする。

## 総和・総積計算
<a id="list"></a>
* 使用用途  
与えられた数値の総和・総積を計算する。  
store resultや`_ Ret`の参照で取得することができる。  
* 使用方法  
`calc:`ストレージにデータを指定する。  
```
List: List 計算するための数字群
```
##### 基本コマンド
`function calc:list/%1%/%2%`  
・ `%1%`  
計算方法を指定する。`sum`(総和)、`product`(総積)を指定できる。  
・ `%2%`  
返り値の精度を指定する。`x1`(1倍)、`x100`(100倍)を指定できる。  
##### 以下の数列の総和を100倍で取得する。
```
data modify storage calc: List set value [2,7,1,9,5,6]
execute store result score _ _ run function calc:list/sum/x100
```

## 累乗計算
<a id="power"></a>
* 使用用途  
底と指数を指定することで、累乗計算をする。  
store resultや`_ Calc`の参照で取得することができる。  
* 使用方法  
`calc:`ストレージにデータを指定する。  
```
Power: {
  Base: int 底
  value: int 指数
}
```
##### 2の10乗を計算する
```
data modify storage calc: Power set value {Base:2,value:10}
function calc:power/
```

## bit演算
<a id="bit"></a>
* 使用用途  
特定桁のフラグを立てたり落としたり、上からN番目に出てくるBitの桁を計算したりする。  
store resultや`_ Ret`の参照で取得することができる。  
* 使用方法  
`calc:`ストレージにデータを指定する。  
```
Bit: {
  Flags : Int 対象のデータを入力
  Digit : Int フラグを立てたり落としたり確認をするときの指定桁を入力
  Number : Int 上から何番目に出てくるBitの桁を探すか入力
  Operation : Int 以下で説明する数値を入力
}
```
・ `Operation`の説明
| Operation | 内容 | 必須入力 | 出力 |
| --------- | --- | -------- | --- |
| 1 | FlagsのDigit桁にフラグを立てる | Flags,Digit | フラグを立てた後のFlags |
| 2 | FlagsのDigit桁のフラグを落とす | Flags,Digit | フラグを落とした後のFlags |
| 3 | Flagsの上からNumber番目に出てくるBitの桁を返す | Flags,Number | Number番目に出てきたBitの桁 |

##### Flags`110001001`の3桁目にフラグを立てる。
```
data modify storage Bit set value {Flags:393,Digit:3,Operation:1}
function calc:bit/
```
##### Flags`110011101`の上から5番目に出てくるBitの桁を取得する。
```
data modify storage Bit set value {Flags:413,Number:5,Operation:3}
function calc:bit/
```

## テキスト表示
<a id="show_text"></a>
* 使用用途  
サブタイトル・アクションバーに指定文字列を表示する。  
プレイヤーが設定できる"テキスト現在位置"の設定位置に表示する。  
* 使用方法  
`calc:`ストレージにデータを指定する。  
```
TextLength : int 指定文字列の長さを指定
Text : String 表示させる文字列を指定  JSONテキストでもよい
```
##### 基本コマンド
`function calc:show_text/%1%`  
・ `%1%`  
表示する場所を指定する。`subtitle`、`actionbar`を指定できる。

##### subtitleに"TEST"と表示させる。
```
data modify storage calc: Text set value '{"translate":"TEST"}'
data modify storage calc: TextLength set value 4
function calc:show_text/subtitle
```

## 各種取得
<a id="get"></a>
### 特定方向角取得
<a id="angle"></a>
* 使用用途  
asで指定したエンティティが別のエンティティや座標に視線を向けているときのRotationを取得する。  
取得したデータはストレージの`calc: Rotaion`に記録される。  
* 使用方法  
```
execute as <SourceEntity> at <Destination> run function calc:get/angle
execute as <SourceEntity> positioned xyz run function calc:get/angle
```

## 各種セット
<a id="set"></a>
### 視点ランダム
<a id="random_rotation"></a>
* 使用用途  
asで指定したエンティティのRotationをランダムに指定する。  
* 使用方法  
`execute as <entity> run function calc:set/random_rotation`

## ターゲット特定
<a id="target"></a>
### 遠距離ターゲット特定
<a id="caster"></a>
* 使用用途  
10mずつ視線上にいる一番近いMobを特定する。  
特定された敵には`CasterTarget`タグが付与される。
* 使用方法
`calc:`ストレージにデータを指定する。  
```
Depth : int 探索する最長距離を指定する。Depth*10mまで探索する。
```
```
data modify storage calc: Depth set value 10
function calc:target/caster/catch
```
