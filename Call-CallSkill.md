# Call-CallSkill
CallSkillのSkillについてまとめる。

## 目次
* [スキル一覧](#skill_list)  
* [スキル指定例](#skill_specification_example)

# スキル一覧
<a id="skill_list"></a>

スキル名とその内容、スキルデータについてまとめる。

#### "Kill"
Mobをキルする。
| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
|  |  |  | - |  |

#### "Spawn"
モブを召喚する。  
<details>
  <summary>長いので圧縮</summary>

| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| SpawnEntities |  |  | ○ | [SpawnEntities](https://github.com/TUSB/TheUnusualSkyBlock/wiki/MOBのsummonコマンドの作り方#MOBの召喚データ)で指定したMobを召喚する。<br>  召喚されるMobのレベルは召喚したMobのレベルと同じになる。 |
| Direction |  |  | × | 指定方向にMobを召喚する。<br>これを指定しない場合はMobと同じ向きに召喚する。  floatのリスト型。  Direction[0]は水平方向、Direction[1]は垂直方向(-が上、+が下)で、<br>デフォルトはMobの向きの相対向き指定となる。  0.01単位で指定する。 |
| Absolute | Horizontal |  | × | Directionの方向決定方法を指定する。<br>`true`の場合`Direction[0]`(水平方向)が絶対向きになる。 |
|  | Vertical |  | × | `true`の場合`Direction[1]`(垂直方向)が絶対向きになる。 |
| DirectionRange |  |  | ×  **Direction**が必須 | floatのリスト型。  各方向のばらつき度を指定する。<br>0以上の指定をする。  Direction[0]がXf、DirectionRange[0]がYの場合、X\~(X+Y)となる。 |
| Target |  |  | × | Targetを探索し、そのエンティティへの方向にする。  [`AI.Turn[].Target`](https://github.com/TUSB/TheUnusualSkyBlock/wiki/mob%E3%81%AEAI#target)と同じ形。 |
| Speed |  |  | × | double型。召喚する位置を指定する。Directionの方向に、<br>指定した数値分進んだ位置に召喚する。 0.01単位で指定する。 |
| SpeedRange |  |  | ×  **Speed**が必須 | dounble型。召喚する位置のばらつき度を指定する。0以上の指定をする。<br>  SpeedがXd、SpeedRangeがYの場合、X\~(X+Y)となる。 |
| Count |  |  | × | int型。同時召喚数。Count、CountRange指定なしのときは1体となる。 |
| CountRange |  |  | × | int型。CountがX、CountRangeがYの場合、X\~(X+Y)体に召喚数をばらつかせる。指定する場合はCountも指定する。 |
| Rotation | Target |  | × | `"Spawn"`の向き補正をする。Targetを探索し、そのエンティティへの方向に向ける。  [`AI.Turn[].Target`](https://github.com/TUSB/TheUnusualSkyBlock/wiki/mob%E3%81%AEAI#target)と同じ形。 |
|  | Direction |  | × | 指定方向へと向ける。  floatのリスト型。  Direction[0]は水平方向、Direction[1]は垂直方向(-が上、+が下)で、<br>デフォルトはMobの向きの相対向き指定となる。  0.01単位で指定する。 |
|  | Absolute | Horizontal | × | Directionの方向決定方法を指定する。`true`の場合`Direction[0]`(水平方向)が絶対向きになる。 |
|  |  | Vertical | × | `true`の場合`Direction[1]`(垂直方向)が絶対向きになる。 |
|  | DirectionRange |  | ×  **Direction**が必須 | floatのリスト型。  各方向のばらつき度を指定する。<br>0以上の指定をする。<br>  Direction[0]がXf、DirectionRange[0]がYの場合、X\~(X+Y)となる。 |

</details>

#### "Step"
指定方向に指定速度でMobを飛ばす。
<details>
  <summary>長いので圧縮</summary>

| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Direction |  |  | × | floatのリスト型。  Direction[0]は水平方向、Direction[1]は垂直方向(-が上、+が下)で、<br>デフォルトはMobの向きの相対向き指定となる。  0.01単位で指定する。 |
| Absolute | Horizontal |  | × | Directionの方向決定方法を指定する。<br>`true`の場合`Direction[0]`(水平方向)が絶対向きになる。 |
|  | Vertical |  | × | `true`の場合`Direction[1]`(垂直方向)が絶対向きになる。 |
| DirectionRange |  |  | ×  **Direction**が必須 | floatのリスト型。  各方向のばらつき度を指定する。<br>0以上の指定をする。  Direction[0]がXf、DirectionRange[0]がYの場合、X\~(X+Y)となる。 |
| Target |  |  | × | Targetを探索し、そのエンティティへの方向にする。 [`AI.Turn[].Target`](https://github.com/TUSB/TheUnusualSkyBlock/wiki/mob%E3%81%AEAI#target)と同じ形。 |
| Speed |  |  | × | double型。飛ばす速度を指定する。 0.01単位で指定する。 |
| SpeedRange |  |  | ×  **Speed**が必須 | dounble型。飛ばす速度のばらつき度を指定する。0以上の指定をする。<br>  SpeedがXd、SpeedRangeがYの場合、X\~(X+Y)となる。 |

</details>

#### "ChangeTurn"
自身のAI行動パターン(Turn)を変更する。  
現在のTurnの処理の最後に変更される。  
※ [exit処理実行の優先順](https://github.com/TUSB/TheUnusualSkyBlock/wiki/mobのAI#exit処理実行の優先順) こちらも確認すると良い。
| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Loop |  |  | × | 自身のTurnをLoopで指定した数進める。  int型の数値で指定する。 |
| Set |  |  | × | 自身のTurnを指定したTurnに変更する。  int型の数値で指定する。 |
| Random |  |  | × | bool型。`true`の場合、自身のTurnを現在のTurn以外からランダムに変更する。<br>ランダムの上限はTurn数10まで。 |

#### "MergeNBT"
`data merge entity @s`のように実行される。
| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| NBT |  |  | ○ | MergeするNBTを指定する。 |

#### "Teleport"
Targetを探索し、そのエンティティへテレポートする。
<details>
  <summary>長いので圧縮</summary>

| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Target |  |  | ○ | [`AI.Turn[].Target`](https://github.com/TUSB/TheUnusualSkyBlock/wiki/mob%E3%81%AEAI#target)と同じ形。 |
| Speed |  |  | × | double型。テレポートする位置を指定する。これを指定しない場合はTargetのエンティティと同じ位置にテレポートする。<br>  Directionの方向に、指定した数値分もしくはブロックに当たるまで進んだ位置にテレポートする。 0.01単位で指定する。 |
| SpeedRange |  |  | ×  **Speed**が必須 | dounble型。テレポートする位置のばらつき度を指定する。0以上の指定をする。<br>  SpeedがXd、SpeedRangeがYの場合、X\~(X+Y)となる。 |
| Direction |  |  | × | 指定方向にMobをテレポートする。  floatのリスト型。  Direction[0]は水平方向、Direction[1]は垂直方向(-が上、+が下)で、<br>デフォルトはTargetのエンティティの向きの相対向き指定となる。  0.01単位で指定する。 |
| Absolute | Horizontal |  | × | Directionの方向決定方法を指定する。<br>`true`の場合`Direction[0]`(水平方向)が絶対向きになる。 |
|  | Vertical |  | × | `true`の場合`Direction[1]`(垂直方向)が絶対向きになる。 |
| DirectionRange |  |  | ×  **Direction**が必須 | floatのリスト型。  各方向のばらつき度を指定する。<br>0以上の指定をする。  Direction[0]がXf、DirectionRange[0]がYの場合、X\~(X+Y)となる。 |
| Message |  |  | × | bool型。`true`の場合、「＊ \<MOB\> はテレポートした！」のメッセージが表示される。 |
</details>

#### "Message"
tellrawで指定したJsonテキストを表示する。
| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Message |  |  | ○ | Jsonテキストを指定する。 |

#### "Function"
モブのデータファイルの演出コマンドを呼び出す。
| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Tags |  |  | ○ | Tagsには[データファイルへのパス](https://github.com/TUSB/TheUnusualSkyBlock/wiki/MOBのフォルダ説明)を使用する。<br>MOB管理シートからもコピーできる。<br>このスキルを実行時にエンティティが持っているTagsは`mob_data: Tags`に退避させているので、参照や操作をする場合にはこちらを使う。 |

#### "Casting"
スキル使用前の詠唱のような演出を表示する。
| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Tags |  |  | ○ | 実行するCastingへのパスを指定する。 |
| ExtraSettings |  |  | × | 各Castingのデータを指定する。 |

<details>
  <summary>以下、各Castingの説明</summary>

・`Tags:[Cast,Normal]`  
自身の周りに白い輪っかを3つ表示する。

・`Tags:[LaserPointer,RedDust]`  
| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| ExtraSettings | Loop |  | × | int型。  (Loop*0.5)m分、0.5mずつ赤いレーザーポインターを表示する。 |

Mobの向いている向きに指定した長さぶん、赤いレーザーを表示させる。

</details>

#### "Damage"
Mobやプレイヤーにダメージを与える。  
<details>
  <summary>長いので圧縮</summary>

プレイヤーへはChenCMD氏の[MCCMD-ScoreDamage](https://github.com/ChenCMD/MCCMD-ScoreDamage)を使用する。  
`Player`の中のデータについては[こちら](https://github.com/ChenCMD/MCCMD-ScoreDamage#細かく条件を決めてダメージを与えたい)も参照。

| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Mob | Physical |  | × | Mobへダメージを与える。  int型。物理ダメージ値を指定する。 |
|  | Fire |  | × | int型。炎属性ダメージ値を指定する。 |
|  | Ice |  | × | int型。氷属性ダメージ値を指定する。 |
|  | Lightning |  | × | int型。雷属性ダメージ値を指定する。 |
|  | Light |  | × | int型。光属性ダメージ値を指定する。 |
|  | Dark |  | × | int型。闇属性ダメージ値を指定する。 |
| Player | Damage |  | × | プレイヤーおよび`Friendly`チームのエンティティへダメージを与える。  double型。<br>指定しない場合、自身の魔法攻撃力の値になる。 |
|  | EPF |  | × | int型。  軽減効果のある[エンチャントプロテクションファクター](https://minecraft.gamepedia.com/Armor#Enchantments)の合計値を指定する。 |
|  | DamageType |  | × | List型  `EPF`が未指定もしくは0未満の場合、プレイヤーのどののエンチャントを参照してEPFを自動取得するか指定する。<br>デフォルトは`"Global"`  `"Global"`:ダメージ軽減 `"Fire"`:火炎耐性 `"Blast"`:爆発耐性 `"Projectile"`:飛び道具耐性 `"Fall"`:落下耐性 |
|  | DisableParticle |  | × | bool型。  `true`の場合、パーティクルを表示する。 |
|  | BypassArmor |  | × | `true`の場合、防御力/防具強度を無視する。 |
|  | BypassResistance |  | × | bool型。  `true`の場合、耐性エフェクトを無視する。 |
| MP | MP |  | ○ | int型。プレイヤーのMPの増減値を指定する。 |
|  | Percent |  | × | bool型。  `true`のとき、プレイヤーのMPの増減値が%になる。 |
|  | Absorb |  | × | bool型。  `true`のとき、プレイヤーのMPを吸収するようになる。 |
| AEC |  |  | × | ダメージを与えたエンティティの位置に`AEC`を召喚する。  召喚するAECのNBTを指定する。 |
| Distance | Min |  | × | double型。ダメージを与える範囲(半径)の最小を指定する。0.01単位で指定する。<br>これが0または未指定の場合、自身にもダメージが与えられる。 |
|  | Max |  | ○ | double型。ダメージを与えるエンティティの範囲(半径)の最大を指定する。0.01単位で指定する。  最大距離は128m。 |
| Explosion |  |  | × | int型。爆発判定を指定する。<br>0でダメージなしノクバなしの演出のみ。-1でダメージなしノクバのみになる。 |

</details>

#### "ChangeMove"
自身の`Turn[0].Move`,`Turn[0].Rotate`の値を変更する。
<details>
  <summary>長いので圧縮</summary>

| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Front |  |  | × | 既存の[Move](https://github.com/TUSB/TheUnusualSkyBlock/wiki/mobのAI#move)の`Front`の方向(前後移動)に干渉する。(+が前方向) |
| Side |  |  | × | 既存の[Move](https://github.com/TUSB/TheUnusualSkyBlock/wiki/mobのAI#move)の`Side`の方向(左右移動)に干渉する。(+が右方向) |
| Up |  |  | × | 既存の[Move](https://github.com/TUSB/TheUnusualSkyBlock/wiki/mobのAI#move)の`Front`の方向(上下移動)に干渉する。(+が上方向) |
| Horizontal |  |  | × | 既存の[Rotate](https://github.com/TUSB/TheUnusualSkyBlock/wiki/mobのAI#rotate)の`Horizontal`の方向(水平方向)に干渉する。 |
| Vertical |  |  | × | 既存の[Rotate](https://github.com/TUSB/TheUnusualSkyBlock/wiki/mobのAI#rotate)の`Vertical`の方向(垂直方向)に干渉する。 |
| ↑(上記スキルデータ全て) | Add |  | × | double型。方向の指定に対し加減算を行う。 |
| ↑(上記スキルデータ全て) | Limit |  | × | double型。`Add`の加減算に対しての制限を指定する。 |
| ↑(上記スキルデータ全て) | Set |  | × | double型。現在の値を強制的に変更する。 |
| ↑(上記スキルデータ全て) | Range |  | × | double型。 AddやSetの値のばらつき度を指定する。<br>Add・SetがX、RangeがYの場合、X~(X+Y)となる。 |

</details>


#### "ChangeAI"
MobのAIを変更する。  
変更可能なトリガーは`Death`,`Time`,`Damage`,`Attack`,`Passenger`,`Block`
| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Death |  |  | × | List型。  変更する`Death`のスキルの内容を記述する。 |
| Time |  |  | × | List型。  変更する`Time`のスキルの内容を記述する。 |
| Damage |  |  | × | List型。  変更する`Damage`のスキルの内容を記述する。 |
| Attack |  |  | × | List型。  変更する`Attack`のスキルの内容を記述する。 |
| Passenger |  |  | × | List型。  変更する`Passenger`のスキルの内容を記述する。 |
| Block |  |  | × | List型。  変更する`Block`のスキルの内容を記述する。 |

#### "ChangeStatus"
Mobのステータスを変更する。  
<details>
  <summary>長いので圧縮</summary>

| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Level |  |  | × | Mobのレベルを変更する。  変更した場合、ステータスもそのレベルで計算される値に変更される。 |
| ElementFire |  |  | × | 炎属性の耐性値を変更する。 |
| ElementIce |  |  | × | 氷属性の耐性値を変更する。 |
| ElementLightning |  |  | × | 雷属性の耐性値を変更する。 |
| ElementLight |  |  | × | 光属性の耐性値を変更する。 |
| ElementDark |  |  | × | 闇属性の耐性値を変更する。 |
| HP |  |  | × | 最大HPの基礎値を指定する。  現在HPも合わせて変化する。 |
| MP |  |  | × | 最大MPの基礎値を指定する。  現在MPも合わせて変化する。 |
| Attack |  |  | × | 攻撃力の基礎値を指定する。 |
| Defence |  |  | × | 攻撃力の基礎値を指定する。 |
| SpecialAttack |  |  | × | 攻撃力の基礎値を指定する。 |
| SpecialDefence |  |  | × | 攻撃力の基礎値を指定する。 |
| ↑(上記スキルデータ全て) | Set |  | × | int型。  指定した値に変更 |
| ↑(上記スキルデータ全て) | Add |  | × | int型。  指定した値をだけ加算する。 |
| ↑(上記スキルデータ全て) | Limit |  | × | 値の上限・下限を指定する。 |

</details>

#### "Blink"
自身に幻影を付与する。  
指定属性のダメージを受けた際に、確率ですべてのダメージを無効化する。
| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Count |  |  | ○ | int型。  幻影でダメージを無効化する回数を指定する。 |
| Chance |  |  | ○ | double型。  ダメージを無効化する確率を指定する。1が100%で0.0001単位で指定する。 |
| TriggerOn |  |  | ○ | List型。  指定した属性のダメージを受けた際に無効化抽選が行われる。デフォルトは全属性。  `"Physical"`,`"Fire"`,`"Ice"`,`"Lightning"`,`"Light"`,`"Dark"`が指定可能。 |

#### "Laser"  
視線方向に光速(1tick)で発射されるレーザーを照射する。  
空気中のみレーザーが通過する。
<details>
  <summary>長いので圧縮</summary>

* 基本引数  

| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Laser |  |  | ○ | 照射するレーザーの種類を指定する。 |
| Argument |  |  | × | [`ScoreDamage`](https://github.com/ChenCMD/MCCMD-ScoreDamage#使い方)の指定をする。Callスキルの[`Damage.Player`](https://github.com/TUSB/TheUnusualSkyBlock/wiki/Call-CallSkill#damage)の指定方法を参考すること。<br>未指定の場合、`DamageType`は`Global`,`Projectile`となり、ダメージ値はMobの物理攻撃力値となる。 |
| Loop |  |  | ○ | レーザーの照射距離を指定する。1Loopで何mの距離になるかはレーザーごとに変わる可能性がある。 |

* 以下、各レーザーの追加引数の説明。
<details>
  <summary>"Test"</summary>

| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Loop |  |  | ○ | 1Loopあたり0.5mの距離になる。 |

</details>

<details>
  <summary>"PiglinSnipe"</summary>
ダメージは花火の爆発で与える。  
プレイヤーに当たったときのみ爆発する。

| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Loop |  |  | ○ | 1Loopあたり0.5mの距離になる。 |

</details>

<details>
  <summary>"FrozenLaser"</summary>

ダメージはない。  
プレイヤーに当たったときに周囲2.5mのプレイヤーへ[凍結](https://github.com/TUSB/TheUnusualSkyBlock/wiki/特殊デバフ#凍結)デバフとウィザー(10s Amplifier:1)を与える。

| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Loop |  |  | ○ | 1Loopあたり0.5mの距離になる。 |

</details>

</details>

#### "Rotate"
自身のRotationに値を追加する。
| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Horizontal |  |  | × | float型。0.01単位で指定可能。<br>自身の`Rotation[0]`に値を追加する。 |
| Vertical |  |  | × | float型。0.01単位で指定可能。<br>自身の`Rotation[1]`に値を追加する。 |

#### "Heal"
自身の魔法攻撃値で周囲のMobのHPを回復させる

| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Multiplier |  |  | × | double型。  HP回復量にかける倍率を指定する。<br>小数第4位まで有効。デフォルトは1倍 |
| Range |  |  | × | int型。  HP回復をする範囲の半径。1mずつ指定でき、<br>最大32mまで指定できる。デフォルトは8m |

#### "SmartMotion"
エンティティをMotion移動させる
<details>
  <summary>長いので圧縮</summary>

いろは丸氏の[Irohamaru/SmartMotion](https://github.com/Irohamaru/SmartMotion)を使用する。  
各引数に関する詳しい説明は、[ここを参照](https://github.com/Irohamaru/SmartMotion#readme)すること。  
SmartMotionの動作種類については、Mobシートで指定すること。

| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| OnBlock |  |  | x |  ブロックに当たった際の挙動を変更する。以下指定可能な記述<br>  `"Break"`ブロックに当たると消える。<br>`"Stick"`ブロックに当たるとくっつく。<br>`"Bounce"`ブロックに当たると跳ね返る。<br>`"Slide"`タグ消し用。 |
| TP |  |  | x | boolen型。  テレポートするとき、もしくはSmartMotionを有効化するときに`true`にする。 |
| Start |  |  | x | bool型。  `true`にするとSmartMotionを有効化する。 |
| Stop |  |  | x | bool型。  `true`にするとSmartMotionを無効化する。 |
| Speed |  |  | x | 移動速度を指定する。  (0～1000の範囲、100=1block/tick) |
| Gravity |  |  | x | 重力を指定する。  (0～1000の範囲、100=1block/tick) |
| ↑(Speed,Gravity) | Set |  | x | int型。  指定した値に設定する。 |
| ↑(Speed,Gravity) | Add |  | x | int型。  指定した値を加算する。 |

</details>

#### "Reraise"
死亡をキャンセルする。  
既に付与されているときは失敗する。

| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| RaiseCount |  |  | × | int型。  復活回数を指定する。未指定の場合1回になる。 |

<details>
  <summary>テンプレート</summary>

| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
|  |  |  |  |  |

</details>

---

# スキル指定例
<a id="skill_specification_example"></a>
`CallSkill`に記述する例をまとめる。  
シートに直接コピペすることができます。

* `"Kill"`  
```
{Name:"Kill"}
```
```
{Name:"Kill",Condition:[{Name:"HasTarget",Target:{Look:"player",Radius:32},Inverse:true}]}
```
* `"Spawn"`  
```
{Name:"Spawn",SpawnEntities:[[{Tags:[DebugRoom,Ground,Blow,Sinensama,SpawnParticles],Level:100}]],Direction:[0f,-90f],DirectionRange:[180.0f,180.0f],Absolute:{Horizontal:true,Vertical:true},Speed:4.0d,SpeedRange:8.0d,Count:2,CountRange:3}
```
```
{Name:"Spawn",SpawnEntities:[[{Tags:[DebugRoom,Ground,Blow,Sinensama,SpawnParticles],Level:100}]],Target:{Look:"player",Radius:16},Speed:2.0d,SpeedRange:4.0d,Count:1,CountRange:2}
```
```
{Name:"Spawn",SpawnEntities:[[{Tags:[Global,Event,Shoot,EnemyBullet,ArrowRain],Level:1}]],Direction:[0f,-90f],Speed:8d,Rotation:{Target:{Look:"player",Radius:24}}}
```
```
{Name:"Spawn",SpawnEntities:[[{Tags:[Global,Event,Shoot,EnemyBullet,ArrowRain],Level:1}]],Direction:[0f,-90f],Speed:8d,Rotation:{Direction:[0f,45f],DirectionRange:[360f,0f]}}
```
※ 多重Spawnの例
```
{Execute:"All",Name:"Spawn",Condition:[{Name:"HasTarget",Target:{Look:"player",Radius:16.0d,IgnoreBlocks:true}}],SpawnEntities:[[{Tags:[Global,Event,Shoot,EnemyBullet,5WayArrow],Level:1}]],Direction:[-30f,-5f],Target:{Look:"player",Radius:24.0d,IgnoreBlocks:true},Speed:0.2d,Rotation:{Target:{Look:"player",Radius:24.0d,IgnoreBlocks:true},Direction:[-30f,-5f]}},{Name:"Spawn",Condition:[{Name:"HasTarget",Target:{Look:"player",Radius:16.0d,IgnoreBlocks:true}}],SpawnEntities:[[{Tags:[Global,Event,Shoot,EnemyBullet,5WayArrow],Level:1}]],Direction:[-15f,-5f],Target:{Look:"player",Radius:24.0d,IgnoreBlocks:true},Speed:0.2d,Rotation:{Target:{Look:"player",Radius:24.0d,IgnoreBlocks:true},Direction:[-15f,-5f]}},{Name:"Spawn",Condition:[{Name:"HasTarget",Target:{Look:"player",Radius:16.0d,IgnoreBlocks:true}}],SpawnEntities:[[{Tags:[Global,Event,Shoot,EnemyBullet,5WayArrow],Level:1}]],Direction:[0f,-5f],Target:{Look:"player",Radius:24.0d,IgnoreBlocks:true},Speed:0.2d,Rotation:{Target:{Look:"player",Radius:24.0d,IgnoreBlocks:true},Direction:[0f,-5f]}},{Name:"Spawn",Condition:[{Name:"HasTarget",Target:{Look:"player",Radius:16.0d,IgnoreBlocks:true}}],SpawnEntities:[[{Tags:[Global,Event,Shoot,EnemyBullet,5WayArrow],Level:1}]],Direction:[15f,-5f],Target:{Look:"player",Radius:24.0d,IgnoreBlocks:true},Speed:0.2d,Rotation:{Target:{Look:"player",Radius:24.0d,IgnoreBlocks:true},Direction:[15f,-5f]}},{Name:"Spawn",Condition:[{Name:"HasTarget",Target:{Look:"player",Radius:16.0d,IgnoreBlocks:true}}],SpawnEntities:[[{Tags:[Global,Event,Shoot,EnemyBullet,5WayArrow],Level:1}]],Direction:[30f,-5f],Target:{Look:"player",Radius:24.0d,IgnoreBlocks:true},Speed:0.2d,Rotation:{Target:{Look:"player",Radius:24.0d,IgnoreBlocks:true},Direction:[30f,-5f]}}
```

* `"Step"`  
```
{Name:"Step",Direction:[0f,-90f],DirectionRange:[180.0f,180.0f],Absolute:{Horizontal:true,Vertical:true},Speed:0.3d,SpeedRange:0.2d}
```
```
{Name:"Step",Target:{Look:"player",Radius:16},Speed:0.08d,SpeedRange:1.2d}
```

* `"ChangeTurn"`  
```
{Name:"ChangeTurn",Loop:3}
```
```
{Name:"ChangeTurn",Set:2}
```
```
{Name:"ChangeTurn",Random:true}
```

* `"MergeNBT"`  
```
{Name:"MergeNBT",NBT:{NoAI:true}}
```

* `"Teleport"`  
```
{Name:"Teleport",Target:{Look:"player",Radius:16},Direction:[-180f,-35f],Speed:6.0d,SpeedRange:2.0d,Message:true}
```
```
{Name:"Teleport",Direction:[0f,-90f],DirectionRange:[180.0f,180.0f],Absolute:{Horizontal:true,Vertical:true},Speed:4.5d,SpeedRange:7.5}
```
* `"Message"`  ※ 主にデバッグ用  
```
{Name:"Message",Message:'{"translate":"スキルが実行されました。"}'}
```
* `"Function"`  
```
{Name:"Function",Tags:[DebugRoom,Event,Function,Explosion]}
```
* `"Casting"`  
```
{Name:"Casting",Tags:[Cast,Normal]}
```

* `"Damage"`  
```
{Name:"Damage",Mob:{Physical:10,Fire:10,Ice:10,Lightning:10,Light:10,Dark:10},Distance:{Min:2.0d,Max:8.0d}}
```
```
{Name:"Damage",Player:{Damage:100d,EPF:0,DamageType:[Global,Fire,Blast,Projectile,Fall],BypassArmor:false,BypassResistance:false,DisableParticle:false},Distance:{Min:2.0d,Max:8.0d}}
```
```
{Name:"Damage",Mob:{Physical:10,Fire:10,Ice:10,Lightning:10,Light:10,Dark:10},Player:{Damage:100d,EPF:0,DamageType:[Global,Fire,Blast,Projectile,Fall],BypassArmor:false,BypassResistance:false,DisableParticle:false},Distance:{Min:2.0d,Max:8.0d}}
```
```
{Name:"Damage",Player:{Damage:100d,EPF:0,DamageType:[Global,Fire,Blast,Projectile,Fall],BypassArmor:false,BypassResistance:false,DisableParticle:false},AEC:{Effects:[{Id:1b,Amplifier:2b,Duration:20}]},Distance:{Min:2.0d,Max:8.0d}}
```

* `"ChangeMove"`  
```
{Name:"ChangeMove",Front:{Set:1d},Side:{Add:0.05d,Limit:0.2d},Up:{Add:-0.1d,Limit:-1d}}
```

* `"ChangeAI"`
```
{Name:"ChangeAI",Death:[],Time:[],Damage:[],Attack:[],Passenger:[]}
```

* `"ChangeStatus"`  
```
{Name:"ChangeState",ElementIce:{Set:70},SpecialAttack:{Add:15,Limit:60}}
```

* `"Blink"`
```
{Name:"Blink",Count:3,Chance:0.7859d,TriggerOn:["Fire","Ice","Lightning"]}
```

* `"Laser"`
```
{Name:"Laser",Loop:50,Laser:"",Argument:{}}
```

* `"Rotate"`
```
{Name:"Rotate",Horizontal:60.0f,Vertical:3.5f}
```

* `"Heal"`
```
{Name:"Heal",Range:8,Multiplier:1.0d}
```

* `"SmartMotion"`
```
{Name:"SmartMotion",OnBlock:"Bounce",TP:true,Start:true,Speed:{Set:300},Gravity:{Set:50}}
```

* `"Reraise"`
```
{Name:"Reraise",RaiseCount:3}
```