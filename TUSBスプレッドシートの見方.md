# TUSBスプレッドシートの見方

**これより先は製作者へのページです。**  
一般の方はスプレッドシートにはアクセスできません。  
最低限必要な情報のみをまとめます。細かい指定についての説明は省きます。

## 目次
* [v13アイテム](#item)  
  * [作られたアイテムまとめ完成品](#item_matome)
  * [エンチャント](#item_enchant)
  * [スキル比較New](#item_skill)
* [v13Mob](#mob)
  * [Mob管理シート](#mob_kanri)
  * [スポナー管理シート](#mob_spawner)

## 各種リンク
* [v13アイテム](https://docs.google.com/spreadsheets/d/1-O_TOwbs37YKWypL-F9jslmdExLHbMqJ_5l07MgdL0c/)
* [v13Mob](https://docs.google.com/spreadsheets/d/18q90YqRiVPN9V_dRSJqOJjzSZzq0SY0qOBBTV7vCTaE/)

## v13アイテム
<a id="item"></a>
アイテム、魔石、スキルがまとめられている。  
リソースパックのCMDとの連携がされている。

### 作られたアイテムまとめ完成品
<a id="item_matome"></a>

* ステータス  
アイテムの現在の状態についてを選択する。  
完成・TUSBメモリー・記述エラー・没などの状態指定がある。

* 種別
アイテムの種類について記述する。  
武器・TUSBメモリー・ツール・防具・通貨などの指定ができる。

* C列  
アイテム名を記述する。

* CMD  
CMDを指定する際に番号を記述する。上から順に割り振っていく。

* ID  
アイテムのIDを指定する。

* 見た目の備考  
CMDでテクスチャを付ける場合、見た目指定をする。

* 担当  
テクスチャの担当者を指定する。

* give  
giveコマンドが出力される。

* US名 / ModelName  
アイテムのUS名を指定する。  
テクスチャのファイル名がここのものになる。

* グーグル翻訳  
google翻訳によるアイテムのUS名が出力される。  
L列が空白の時のみ出力される。

* Damage  
アイテムの耐久値がどれだけ減っているかを指定する。

* Custom  
直接指定するCustomNBTを指定する。

* display Name  
表示されるアイテム名を記述する。  

* display Lore  
表示される説明文を記述する。

* display color  
革防具のColorを指定する。

* TUSBM、職業スキル スキル名  
TUSBメモリーとして付与するスキル名を指定する。

* TUSBM、職業スキル 回数  
TUSBメモリーの回数を指定する。

* TUSBM、職業スキル 発動条件  
発動条件を選択する。

* 刻印 ID  
付与する刻印を選択する。

* 刻印 Tier  
刻印のTierを指定する。

* Modifiers  
AttributeModifiersを指定する。  
Slotと、各種数値を指定できる。  
BA列には2つ目以降のModifiersを記述する。

---

### エンチャント
<a id="item_enchant"></a>

* 石  
アイテムの魔石として追加するものにはチェックを入れる。

* 石の名前  
魔石の名前を「○○の」の形で記述する。  

* 石名US  
魔石のUS名

* loot  
魔石を取得するlootコマンドが出力される。  
末尾にTierの指定をする。

* エンチャント名  
表示されるエンチャント名を記述する。

* 欠片・原石・結晶・宝珠  
各Tierに反映する内部数値を指定する。

* アイテム  
付与できるアイテムを指定する。

* Weight  
謎・ランダム付与によって選ばれる確率を指定する。

---
### スキル比較New
<a id="item_skill"></a>

* スキル名  
スキル名を記述する。

* 完成  
データパックに実装されて完成したスキルにチェックする。

* Skill・スキル  
スキルの英名・レベル表記をなくした日本語名を記述する。

* Level  
スキルのレベルを記述する。

* SkillSortID  
整理用スキル番号を記述する。職業ごとに番号を振り、レベル違いの同じスキルには同じ番号を振る。

* MP  
消費するMPを指定する。

* Interval  
追加されるインターバルを指定する。

* 発動条件  
発動条件を指定する。

* 説明・説明+スニーク  
説明を記述する。

* 攻撃  
攻撃力の数値を指定する。

---
## v13Mob
<a id="mob"></a>
モブ、スポナーの管理がされている。  
こことデータパックは連携している。

### MOB管理シート
<a id="mob_kanri"></a>

* NameJP  
モブの日本語名を記述する。

* Dimension・Group・AI・SubFolder  
モブのコマンドが格納されるフォルダを指定する。  
出現するDimension、モブのグループ、モブのAI、SubFolderの指定ができる。  
[[MOBのフォルダ説明]]

* NameUS  
Mobの英名を記述する。

* ID  
モブのもととなるエンティティIDを指定する。

* べース  
モブに付与するNBTを記述する。  
CustomNameやポーションのエフェクトの指定はここ。

* PortalCooldown  
PortalCooldownの値を記述する。  
ここを書くと`CooldownRequired`タグが付与される。

* DeathLootTable  
モブの[DeathLootTable](https://github.com/TUSB/TheUnusualSkyBlock/wiki/LootTable)を指定する。

* 見た目  
モブの見た目NBTを記述する。  
ArmorItemsやHandItemsの指定はここ。  

* モブ  
チェックを入れると`Mob`タグが付与される。  
プレイヤースキルが当たるようになり、各種ステータスの設定ができるようになる。

* 演出  
チェックを入れると`SpawnParticles`タグが付与される。  
召喚時の湯気が表示されるようになる。

* Death～Time_Exit  
モブのAIを指定する。  
各項目の説明や指定方法は、[[mobのAI]]を参照。

* 最大感知範囲～魔法防御力"."成長ポイント  
モブのステータスを指定する。  
各項目の説明や指定方法は、[[mobのステータス]]を参照。

* Function  
これにチェックを入れると、後に指定する**演出**部分のみをデータファイルに書き込むようにする。

* Tags  
演出用のデータファイルを呼び出すためのTagsが出力される。  
**Function**にチェックを入れていないと出力されない。

* 演出  
こちらの演出にはモブが召喚したときに実行されるコマンドを記入する。  
主にplaysoundやparticleコマンドを記入する。  
複数行コマンドを記入する場合、コマンド同士を`\n`で繋げる。

---
### スポナー管理シート
<a id="mob_spawner"></a>

* Name  
スポナーの名前を記述する。

* SpawnEntities  
スポーンするモブの指定が出力される。  

* nbt  
召喚用エンティティに必要なnbtが出力されている。

* Summon  
スポナーから出るMobのsummonコマンドが出力される。

* egg  
スポナーから出るMobの卵のgiveコマンドが出力される。

* Spawner  
スポナー設置のコマンドが出力される。  
擬態するブロックの上にコマブロを設置し、このコマンドをコピペ実行するとスポナーが設置される。

* SpawnCount～RequiredPlayerRange  
スポナーの基本設定をする。

* P0・Lv0  
P0の部分には「MOB管理シート」のA列「NameJP」の名前を入れることでスポナーに入れられる。  
Lv0の部分にはモブのレベルを指定する。

* P1～C8  
Passengersの指定をする。  
PxとLvxはM～N列と同じ。  
Cxにチェックを入れると、そこまでのモブで1列のPassengersとする。

* HP,MP,物攻,物防,魔攻,魔防  
P0のMobの成長ステータス値が表示される。  

* LvHP,LvMP,Lv物攻,Lv物防,Lv魔攻,Lv魔防  
P0のMobの成長ステータスとLv0で指定したレベルから求められるステータスが表示される。  
この値の状態で召喚される。  

---
