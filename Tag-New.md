h1. タグ一覧

|~. *対象*|~. *タグ*|~. *子タグ*|~. *孫タグ*|~. *説明*|~. *用例*|
|/6. *全般*|. *CooldownRequired*|. **|. **|. PortalCooldownが0でないかどうかを見るタグ。
厳密な時間経過で消滅させる。
重めなので、曖昧で良いなら↓のタグを使う。|. Tags:[CooldownRequired],PortalCooldown:100|
|. *TickingRequired*|. **|. **|. PortalCooldownが更新されているかを見るタグ。
曖昧な時間経過、またはチャンク凍結で消滅させる。|. Tags:[TickingRequired],PortalCooldown:100|
|. *Vehicle*|. **|. **|. Passengersが存在するかを見るタグ。
上に乗っているエンティティが無くなると消滅する。|. Tags:[Vehicle],Passengers:[{id:"minecraft:creeper"}]|
|. *Cargo*|. **|. **|. Muleタグ(内部タグ)を持つエンティティに運ばれているかを見るタグ。
下のエンティティが無くなると消滅する。
CooldownRequired(PortalCooldown)/TickingRequiredとは併用できない。|. Passengers:[{id:creeper,Tags:[Cargo]}]|
|. *AbovePlayer*|. **|. **|. エンティティとして発生した瞬間に、近くのプレイヤーの５ｍ上にテレポートするタグ。|. Tags:[AbovePlayer]|
|. *AboveEnemy*|. **|. **|. エンティティとして発生した瞬間に、近くの敵対生物の５ｍ上にテレポートするタグ。|. Tags:[AboveEnemy]|
|/23. *モブ・生物*|. *Mob*|. **|. **|. 敵対生物以外を敵に指定するためのタグ。
スキルが当たるようになる。|. Tags:[Mob]|
|. *AbyssWarp*|. **|. **|. 奈落に落ちないようになるタグ。
奈落行きを感知すると、近くのプレイヤーの背後５ｍにテレポートする。|. Tags:[AbyssWarp]|
|. *HasSkill*|. **|. **|. スキルを指定した間隔、指定した確率で発動するようになるタグ。
どのスキルを使うかのタグとセットで指定する。(右の用例ではShinen)
Attributes[1].Modifiers[0].Amountに発動間隔の最小値を
Attributes[1].Modifiers[1].Amountに発動間隔の最大値を
Attributes[1].Modifiers[2-11].Amountに発動確率を指定する。(最大10個)
発生確率の合計が100%でないとき、発動に失敗すると何もしない系メッセージが出る。|. Tags:[HasSkill,Shinen],
Attributes:[
　　{Name:generic.knockbackResistance,
　　Modifiers:[
　　　　{Amount:5d,UUIDLeast:0l},
　　　　{Amount:10d,UUIDLeast:1l},
　　　　{Amount:50d,UUIDLeast:2l},
　　　　{Amount:10d,UUIDLeast:3l},
　　　　{Amount:10d,UUIDLeast:4l}]}]}|
|/7. *BlockPlacer*|. *Cobweb*|. **|. １秒毎に蜘蛛の巣を3x1x3で設置する。|. Tags:[BlockPlacer,Cobweb]|
|. *Fire*|. **|. １秒毎に炎を3x1x3で設置する。|. Tags:[BlockPlacer,Fire]|
|. *FlowingWater*|. **|. １秒毎に水流を設置する。|. Tags:[BlockPlacer,FlowingWater]|
|. *FlowingLava*|. **|. １秒毎に溶岩流を設置する。|. Tags:[BlockPlacer,FlowingLava]|
|. *Torch*|. **|. １秒毎に松明を設置する。|. Tags:[BlockPlacer,Torch]|
|. *Ice*|. **|. １秒毎に氷を1x2x1で設置する。|. Tags:[BlockPlacer,Ice]|
|. *Wool*|. **|. １秒毎に足元に白い羊毛を3x1x3で設置する。|. Tags:[BlockPlacer,Wool]|
|. *FollowPlayer*|. **|. **|. プレイヤーをふよふよと追尾するタグ。
１秒毎に実行される。
上下に移動する速さはAttributes[0].Modifiers[0].Amountで指定できる。
※ Attributesを指定しない場合、生物以外にも指定可(ただし上下移動は固定)|. Tags:[FollowPlayer],
Attributes:[{
　　Name:"generic.maxHealth",
　　Modifiers:[{
　　　　Amount:0.5d,
　　　　UUIDLeast:0l}]}]|
|. *TowardPlayer*|>~. **|. **|. 近くのプレイヤーの方に向き続けるタグ。
Swimと併用することで、敵対しないモブでもプレイヤーを追尾させることができる。|. Tags:[TowardPlayer]|
|/11. *Swim*|. *InWater*|. **|. 水中を泳ぐようになるタグ。
向いている方向に向かって指定した速度の補正がかかる。
Attributes[0].Modifiers[0].Amountに速度を指定する。|. Tags:[TowardPlayer,Swim,InWater],
Attributes:[{
　　Name:"generic.maxHealth",
　　Modifiers:[{
　　　　Amount:0.05d,
　　　　UUIDLeast:0l}]}]|
|. *InLava*|. **|. 溶岩中を泳ぐようになるタグ。
向いている方向に向かって、指定した速度の補正がかかる。
Attributes[0].Modifiers[0].Amountに速度を指定する。|. Tags:[TowardPlayer,Swim,InLava],
Attributes:[{
　　Name:"generic.maxHealth",
　　Modifiers:[{
　　　　Amount:0.05d,
　　　　UUIDLeast:0l}]}]|
|. *InAir*|. **|. 空中を泳ぐようになるタグ。
向いている方向に向かって、指定した速度の補正がかかる。
Attributes[0].Modifiers[0].Amountに速度を指定する。|. Tags:[TowardPlayer,Swim,InAir],
Attributes:[{
　　Name:"generic.maxHealth",
　　Modifiers:[{
　　　　Amount:0.05d,
　　　　UUIDLeast:0l}]}]|
|. *Vertical*|. **|. 泳ぎ補正を垂直方向に限定するタグ。
水平方向は通常通りの速度で移動する。
Attributes[0].Modifiers[0].Amountに速度を指定する。|. Tags:[TowardPlayer,Swim,InAir,Vertical],
Attributes:[{
　　Name:"generic.maxHealth",
　　Modifiers:[{
　　　　Amount:0.05d,
　　　　UUIDLeast:0l}]}]|
|. *Horizontal*|. **|. 泳ぎ補正を水平方向に限定するタグ。
垂直方向は通常通りの速度で移動する。
Attributes[0].Modifiers[0].Amountに速度を指定する。|. Tags:[TowardPlayer,Swim,InAir,Horizontal],
Attributes:[{
　　Name:"generic.maxHealth",
　　Modifiers:[{
　　　　Amount:0.05d,
　　　　UUIDLeast:0l}]}]|
|/6. *Step*|. *Front*|. 泳ぎ時、指定した確率・指定した速さで、前方に加速するタグ。
Attributes[0].Modifiers[1].Amountに発生確率を、
Attributes[0].Modifiers[2].Amountに発生時速度を指定する。|/6. Tags:[TowardPlayer,
　　　　Swim,InAir,
　　　　Step,Front,Behind,Left,Right,Up,Down],
Attributes:[
　　{Name:"generic.maxHealth",
　　Modifiers:[
　　　　{Amount:0.05d,
　　　　UUIDLeast:0l},
　　　　{Amount:0.6d,
　　　　UUIDLeast:1l},
　　　　{Amount:2d,
　　　　UUIDLeast:2l}]}]|
|. *Behind*|. 泳ぎ時、指定した確率・指定した速さで、後方に加速するタグ。
Attributes[0].Modifiers[1].Amountに発生確率を、
Attributes[0].Modifiers[2].Amountに発生時速度を指定する。|
|. *Left*|. 泳ぎ時、指定した確率・指定した速さで、左方に加速するタグ。
Attributes[0].Modifiers[1].Amountに発生確率を、
Attributes[0].Modifiers[2].Amountに発生時速度を指定する。|
|. *Right*|. 泳ぎ時、指定した確率・指定した速さで、右方に加速するタグ。
Attributes[0].Modifiers[1].Amountに発生確率を、
Attributes[0].Modifiers[2].Amountに発生時速度を指定する。|
|. *Up*|. 泳ぎ時、指定した確率・指定した速さで、上方に加速するタグ。
Attributes[0].Modifiers[1].Amountに発生確率を、
Attributes[0].Modifiers[2].Amountに発生時速度を指定する。|
|. *Down*|. 泳ぎ時、指定した確率・指定した速さで、下方に加速するタグ。
Attributes[0].Modifiers[1].Amountに発生確率を、
Attributes[0].Modifiers[2].Amountに発生時速度を指定する。|
|. *飛翔物*|. *AimingPlayer*|>~. **|. **|. エンティティとして発生した瞬間に、近くのプレイヤーに向かって飛ぶタグ。
矢・発光矢・銛にも使えるが、マイクラのシステム上、離散的な描画になる。|. Tags:[AimingPlayer],PortalCooldown:<10～>|
|/7. *矢・発行矢・銛*|/7. *なし*|. *Cobweb*|. **|. 接地時に蜘蛛の巣を3x1x3で設置する。|. Tags:[Cobweb]|
|. *Fire*|. **|. 接地時に炎を3x1x3で設置する。|. Tags:[Fire]|
|. *FlowingWater*|. **|. 接地時に水流を設置する。|. Tags:[FlowingWater]|
|. *FlowingLava*|. **|. 接地時に溶岩流を設置する。|. Tags:[FlowingLava]|
|. *Torch*|. **|. 接地時に松明を設置する。|. Tags:[Torch]|
|. *Ice*|. **|. 接地時に氷を1x2x1で設置する。|. Tags[Ice]|
|. *Wool*|. **|. 接地時に１ブロック下に白い羊毛を3x1x3で設置する。|. Tags[Wool]|
|. *落下ブロック*|. *NeverRemain*|. **|. **|. 地面に着いてもブロックとして設置されないようにするタグ。|. Tags:[AbovePlayer,NeverRemain]|
|. *村人*|. *LimitedTrading*|>~. **|. **|. １度取引すると消滅するようにするタグ。|. Tags:[LimitedTrading]|

