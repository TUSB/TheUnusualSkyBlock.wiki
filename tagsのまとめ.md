# tagsの追加・改変のまとめ

## entity:blocks
### unbreakable.json
めり込むと死んでしまうブロックがまとめられている。

### unique_floors.json
特殊床のブロックがまとめられている。

## entity:entity_types
### living.json
非アンデットのモブがまとめられている。

### projectiles.json
飛翔物のエンティティがまとめられている。

### undead.json
アンデットのモブがまとめられている。

### use_power_projectile.json
`power`NBTが存在する飛翔エンティティがまとめられている。

## item:blocks
### anvil.json
3種類の金床がまとめられている。

### containers.json
コンテナブロックがまとめられている。  
トラップチェストは除かれている。

### loottable_containars.json
ルートテーブルを持っているコンテナブロックがまとめられている。  
トラップチェストは除かれている。

### can_destroy.json
アドベンチャーモードで破壊可能ブロックがまとめられている。

### can_place_on.json
アドベンチャーモードで設置可能ブロックがまとめられている。

## item:items
### all.json
全てのアイテムがまとめられている。

### enchant.json
カスタムエンチャントテーブルに使用されているアイテムがまとめられている。

### lapidary.json
宝石細工台に使用されているアイテムがまとめられている。

### swords.json
剣がまとめられている。

### bows.json
弓とクロスボウがまとめられている。

### weapons.json
武器となるアイテムがまとめられている。

### tools.json
ツールとなるアイテムがまとめられている。

### adv_can_place.json
アドベンチャーモードで設置可能なアイテムがまとめられている。

## main:blocks
### no_collision.json
当たり判定のないブロック。  
airの代わりに使用する。

## minecraft:blocks
### beacon_base_blocks.json
ビーコン起動の土台になるブロック。
TNTとバリアブロックと洞窟の空気と岩盤を指定。

### anvil.json
金床のGUIを開けるブロック。  
何も指定しない。

### soul_speed_blocks.json
エンチャント：ソウルスピードで加速するブロック。  
ソウル系ブロック、砂、各色のコンクリートパウダーがまとめられている。

### mineable/pickaxe.json
ピッケルで採掘することのできるブロック。  
`minecraft:anvil`で削除した金床の代わりに直接追加。  

### mineable/axe.json
擬態スポナーのブロックとなるロードストーンが追加されている。  
斧でも快適に破壊できるようになる。

### mineable/shovel.json
擬態スポナーのブロックとなるロードストーンが追加されている。  
シャベルでも快適に破壊できるようになる。

### mineable/hoe.json
擬態スポナーのブロックとなるロードストーンが追加されている。  
クワでも快適に破壊できるようになる。

## minecraft:items
### wool.json
> * かまどの燃料枠に入れられ、燃焼時間100を消費するアイテムの確認に使用。
> * 「painting.json」の進捗とレシピファイルで使用。
> 
> https://minecraft.fandom.com/ja/wiki/タグ

中身を空にし、燃料に羊毛を使用できないようにしている。  
絵画の作成に羊毛が必要なくなる。

## minecraft:functions
### tick.json
毎tick実行するfuncitonが指定されている。

### load.json
ワールドが最初にロードされたときに実行するfunctionが指定されている。

## skill:items
### wild_cooking.json
ワイルドクッキングで使われているアイテム集。

## skill:blocks
### home_point/containers.json
ホームポイントの定義用コンテナブロック集。

## smart_motion:blocks
組み込みのため、説明は割愛
