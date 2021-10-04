# 定義済みUUID
UUIDの重複はバグの温床になるので、このページもしくはこのページからリンクされている先のページで使用されていないことを確認してから追加すること。  

## AttributeModifier
### アイテムのAttributeModifier
[AttributeModifiersのUUID指定](AttributeModifiersのUUID指定)

### プレイヤーの最大体力
[職業のレベルアップに伴う最大体力強化](職業のレベルアップに伴う最大体力強化#使用するuuid)

### ペイルデバフ
[特殊デバフ](特殊デバフ#ペイル)

### スキル
サモンペット系の`generic.attack_damage`調整用のModifier `[I;0,0,0,1]`

## Entity

#### 0-0-0-0-0
`area:control_area 5 5 5`に存在する。幾何学計算用エンティティ。コマンドの実行点としても使える。
#### 0-0-0-0-1
`area:control_area 5 5 5`に存在する。幾何学計算用エンティティ。コマンドの実行点としても使える。
#### 0-0-0-0-2
`area:control_area 5 5 5`に存在する。MobAIのTarget専用エンティティ。**Target以外には使用禁止**

## PlayerHead
`{Id:[I;a,b,c,d]}`  
**a**: 職業頭は0、Mobヘッドは1、装飾用は2  
**b**: 未使用  
**c**: Mobヘッドはモブごとに数字を割り振る。それ以外は0  
**d**: 同じモブの中に複数の頭が必要な場合数字を割り振る。職業頭は職業の数にする。装飾用も順番に数字を割り振る  
[[既存のMOB、アイテムのSkinHead]]