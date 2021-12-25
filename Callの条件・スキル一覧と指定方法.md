# Callの条件・スキル一覧と指定方法
Mobが実行できるスキルの一覧と指定方法を説明する。

## 指定方法
`AI.Death`,`AI.Time`,`AI.Damage`,`AI.Initial`,`AI.Attack`,`AI.Passenger.Call`,`AI.Turn[].Skill[].Call`で指定する。  
リスト形式になっており、`Execute`タグでどのように実行させるかを変えられる。10個までスキルを登録できる。
```
root #List
└ {
　 ├ Name
　 ├ Condition #List
　 │ └ {
　 │   ├ Name
　 │   ├ Inverse
　 │   ├ Logic
　 │   ├ (Global)
　 │   └ <条件データ>
　 │     └ <子タグ>
　 ├ Execute
　 ├ (Position)
　 ├ (Element)
　 ├ (CallOnExit)
　 └ <スキルデータ>
     └ <子タグ>
       └ <孫タグ>
```

#### ・`Name`
必須。スキル名を指定する。

---

#### ・`Condition`
任意。スキルを実行する条件を指定する。  
以下子タグの説明。

#### ・`Name`
必須。条件名を指定する。

#### ・`Inverse`
任意。bool値を指定する。  
`true`のとき、条件が失敗するとスキルを発動する。

#### ・`Logic`
任意。`OR`,`AND`の2つが有効。複数個の条件があった場合のOR,AND指定をする。  
未指定の場合、ANDで処理される。

#### ・`Global`
任意。`Call[0].Condition[0]`に指定する。`true`にすると、そのconditionの結果が、他のCallにも反映される。

#### ・`<条件データ>`
必須。[条件判定](https://github.com/TUSB/TheUnusualSkyBlock/wiki/Call%E3%81%AE%E6%9D%A1%E4%BB%B6%E3%83%BB%E3%82%B9%E3%82%AD%E3%83%AB%E4%B8%80%E8%A6%A7%E3%81%A8%E6%8C%87%E5%AE%9A%E6%96%B9%E6%B3%95#%E6%9D%A1%E4%BB%B6%E4%B8%80%E8%A6%A7)に使用するデータを指定する。  
以上`Condition`タグの子タグの説明。

---

#### ・`Execute`
`Call[0]`のスキルにのみ使用する。  
未指定の場合、リストの中のスキルを[0]から順番に同時に実行する。  
`"Random"`の場合、リストの中のスキルをランダムに1つ選択し実行する。  
`"If"`の場合、リストの0番目から順番に実行チェックをして、成功したらそれ1つのみを実行する。リストの最後以外にはConditionが必須。

#### ・`Position`
`AI.Attack`のトリガーにのみ使える。  
`Call[0]`のスキルにのみ使用する。  
未指定の場合、攻撃を受けたプレイヤーの位置を実行位置にする。  
`"Source"`の場合、近接なら攻撃を与えたMobが実行位置に、遠距離なら投てき物を召喚したMobが実行位置になる。

#### ・`Element`
List型 `Fire` `Ice` `Lightning` `Light` `Dark`のみ指定可能。   
`Physical`は使用不可。  
`AI.Damage`のトリガーにのみ使える。  
`Call[0]`のスキルにのみ使用する。  
未指定の場合、属性の検知はしない。  
`Fire` `Ice`を記述した場合、炎属性、氷属性の攻撃をMobが受けた場合、スキルを実行する。

#### ・`CallOnExit`
Turnで実行するスキルの`Call[0]`のスキルにのみ使用する。  
`true`の場合、TurnがExitするときにIntervalが0になったときと同じ動作をします。

#### ・`<スキルデータ>`
実行するスキルのデータを追加する。

#### ・`<子タグ>`
スキルデータの下のデータ。

#### ・`<孫タグ>`
子タグの下のデータ。

## 条件一覧
条件名とその内容、条件データについてまとめる。

#### "HasTarget"
Targetを探索し、存在する場合成功する。  
| 条件データ | 子タグ | 必須 | 内容説明 |
| --------- | ------ | --------- | ------- |
| Target |  | ○ | [`AI.Turn[].Target`](https://github.com/TUSB/TheUnusualSkyBlock/wiki/mob%E3%81%AEAI#target)と同じ形。 |
| Half |  | × | Target(0-0-0-0-1)の位置を確認し、条件に合っていれば成功する。`"up"`,`"down"`,`"front"`,`"back"`が有効。`"up"`は、Mobの上(仰角5°以上)。`"down"`は、Mobの下(仰角5°以上)。`"front`"は、Mobの前方。`"back"`は、Mobの後方を確認する。 |

#### "RandomChance"
スキルを発動する確率を指定する。  
| 条件データ | 子タグ | 必須 | 内容説明 |
| --------- | ------ | --------- | ------- |
| Chance |  | ○ | double型で0.01単位で指定する。100％成功の場合はChance:1.00dと指定する |

#### "MP"
現在のMPをチェックし、指定したMPより多ければ成功する。成功したとき指定したMP分が減少する。  
| 条件データ | 子タグ | 必須 | 内容説明 |
| --------- | ------ | --------- | ------- |
| MP |  | ○ | int型。  必要・消費MPを指定する。 |
| Percent |  | × | bool型。  `true`のとき、MPの値が%になる。  MPが30の場合、30%以上のMPがあれば成功し、30%のMPが減少する。 |

#### "HP"
現在のHPをチェックし、指定したHPより多ければ成功する。成功したとき指定したHP分が減少する。  
| 条件データ | 子タグ | 必須 | 内容説明 |
| --------- | ------ | --------- | ------- |
| HP |  | ○ | int型。  必要・消費HPを指定する。 |
| Percent |  | × | bool型。  `true`のとき、HPの値が%になる。  HPが30の場合、30%以上のHPがあれば成功し、30%のHPが減少する。 |

#### "MinMP"
現在のMPをチェックし、指定したMPより多ければ成功する。  
| 条件データ | 子タグ | 必須 | 内容説明 |
| --------- | ------ | --------- | ------- |
| MP |  | ○ | int型。  必要MPを指定する。 |
| Percent |  | × | bool型。  `true`のとき、MPの値が%になる。  MPが30の場合、30%以上のMPがあれば成功する。 |

#### "MinHP"
現在のHPをチェックし、指定したHPより多ければ成功する。  
| 条件データ | 子タグ | 必須 | 内容説明 |
| --------- | ------ | --------- | ------- |
| HP |  | ○ | int型。  必要HPを指定する。 |
| Percent |  | × | bool型。  `true`のとき、HPの値が%になる。  HPが30の場合、30%以上のHPがあれば成功する。 |

#### "CheckNBT"
自身のNBTと指定したNBTが一致する場合、成功する。
| 条件データ | 子タグ | 必須 | 内容説明 |
| --------- | ------ | --------- | ------- |
| NBT |  | ○ | チェックするNBTを指定する。 |

#### "CheckBlock"
自身の足元の座標(`~ ~ ~`)に指定したブロックがある場合、成功する。
| 条件データ | 子タグ | 必須 | 内容説明 |
| --------- | ------ | --------- | ------- |
| Block |  | ○ | List型。  `Water`,`Lava`,`Air`が指定可能で、複数個指定できる。 |

#### "Function"
モブのデータファイルの演出コマンドを呼び出す。  
最後のコマンドのsuccessでの判別となる。
| 条件データ | 子タグ | 必須 | 内容説明 |
| ----------- | ------ | ---- | -------- |
| Tags |  | ○ | Tagsには[データファイルへのパス](https://github.com/TUSB/TheUnusualSkyBlock/wiki/MOBのフォルダ説明)を使用する。  MOB管理シートからもコピーできる。  このスキルを実行時にエンティティが持っているTagsは`mob_data: Tags`に退避させているので、参照や操作をする場合にはこちらを使う。 |

<details>
  <summary>テンプレート</summary>

| 条件データ | 子タグ | 必須 | 内容説明 |
| --------- | ------ | --------- | ------- |
|  |  |  |  |

</details>

---

## スキル一覧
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
| SpawnEntities |  |  | ○ | [SpawnEntities](https://github.com/TUSB/TheUnusualSkyBlock/wiki/MOBのsummonコマンドの作り方#MOBの召喚データ)で指定したMobを召喚する。  召喚されるMobのレベルは召喚したMobのレベルと同じになる。 |
| Direction |  |  | × | 指定方向にMobを召喚する。これを指定しない場合はMobと同じ向きに召喚する。  floatのリスト型。  Direction[0]は水平方向、Direction[1]は垂直方向(-が上、+が下)で、デフォルトはMobの向きの相対向き指定となる。  0.01単位で指定する。 |
| Absolute | Horizontal |  | × | Directionの方向決定方法を指定する。`true`の場合`Direction[0]`(水平方向)が絶対向きになる。 |
|  | Vertical |  | × | `true`の場合`Direction[1]`(垂直方向)が絶対向きになる。 |
| DirectionRange |  |  | ×  **Direction**が必須 | floatのリスト型。  各方向のばらつき度を指定する。0以上の指定をする。  Direction[0]がXf、DirectionRange[0]がYの場合、X\~(X+Y)となる。 |
| Target |  |  | × | Targetを探索し、そのエンティティへの方向にする。  [`AI.Turn[].Target`](https://github.com/TUSB/TheUnusualSkyBlock/wiki/mob%E3%81%AEAI#target)と同じ形。 |
| Speed |  |  | × | double型。召喚する位置を指定する。Directionの方向に、指定した数値分進んだ位置に召喚する。 0.01単位で指定する。 |
| SpeedRange |  |  | ×  **Speed**が必須 | dounble型。召喚する位置のばらつき度を指定する。0以上の指定をする。  SpeedがXd、SpeedRangeがYの場合、X\~(X+Y)となる。 |
| Count |  |  | × | int型。同時召喚数。Count、CountRange指定なしのときは1体となる。 |
| CountRange |  |  | × | int型。CountがX、CountRangeがYの場合、X\~(X+Y)体に召喚数をばらつかせる。指定する場合はCountも指定する。 |
| Rotation | Target |  | × | `"Spawn"`の向き補正をする。Targetを探索し、そのエンティティへの方向に向ける。  [`AI.Turn[].Target`](https://github.com/TUSB/TheUnusualSkyBlock/wiki/mob%E3%81%AEAI#target)と同じ形。 |
|  | Direction |  | × | 指定方向へと向ける。  floatのリスト型。  Direction[0]は水平方向、Direction[1]は垂直方向(-が上、+が下)で、デフォルトはMobの向きの相対向き指定となる。  0.01単位で指定する。 |
|  | Absolute | Horizontal | × | Directionの方向決定方法を指定する。`true`の場合`Direction[0]`(水平方向)が絶対向きになる。 |
|  |  | Vertical | × | `true`の場合`Direction[1]`(垂直方向)が絶対向きになる。 |
|  | DirectionRange |  | ×  **Direction**が必須 | floatのリスト型。  各方向のばらつき度を指定する。0以上の指定をする。  Direction[0]がXf、DirectionRange[0]がYの場合、X\~(X+Y)となる。 |

</details>

#### "Step"
指定方向に指定速度でMobを飛ばす。
<details>
  <summary>長いので圧縮</summary>

| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Direction |  |  | × | floatのリスト型。  Direction[0]は水平方向、Direction[1]は垂直方向(-が上、+が下)で、デフォルトはMobの向きの相対向き指定となる。  0.01単位で指定する。 |
| Absolute | Horizontal |  | × | Directionの方向決定方法を指定する。`true`の場合`Direction[0]`(水平方向)が絶対向きになる。 |
|  | Vertical |  | × | `true`の場合`Direction[1]`(垂直方向)が絶対向きになる。 |
| DirectionRange |  |  | ×  **Direction**が必須 | floatのリスト型。  各方向のばらつき度を指定する。0以上の指定をする。  Direction[0]がXf、DirectionRange[0]がYの場合、X\~(X+Y)となる。 |
| Target |  |  | × | Targetを探索し、そのエンティティへの方向にする。  [`AI.Turn[].Target`](https://github.com/TUSB/TheUnusualSkyBlock/wiki/mob%E3%81%AEAI#target)と同じ形。 |
| Speed |  |  | × | double型。飛ばす速度を指定する。 0.01単位で指定する。 |
| SpeedRange |  |  | ×  **Speed**が必須 | dounble型。飛ばす速度のばらつき度を指定する。0以上の指定をする。  SpeedがXd、SpeedRangeがYの場合、X\~(X+Y)となる。 |

</details>

#### "ChangeTurn"
自身のAI行動パターン(Turn)を変更する。  
現在のTurnの処理の最後に変更される。  
※ [exit処理実行の優先順](https://github.com/TUSB/TheUnusualSkyBlock/wiki/mobのAI#exit処理実行の優先順) こちらも確認すると良い。
| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Loop |  |  | × | 自身のTurnをLoopで指定した数進める。  int型の数値で指定する。 |
| Set |  |  | × | 自身のTurnを指定したTurnに変更する。  int型の数値で指定する。 |
| Random |  |  | × | bool型。`true`の場合、自身のTurnを現在のTurn以外からランダムに変更する。ランダムの上限はTurn数10まで。 |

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
| Speed |  |  | × | double型。テレポートする位置を指定する。これを指定しない場合はTargetのエンティティと同じ位置にテレポートする。  Directionの方向に、指定した数値分もしくはブロックに当たるまで進んだ位置にテレポートする。 0.01単位で指定する。 |
| SpeedRange |  |  | ×  **Speed**が必須 | dounble型。テレポートする位置のばらつき度を指定する。0以上の指定をする。  SpeedがXd、SpeedRangeがYの場合、X\~(X+Y)となる。 |
| Direction |  |  | × | 指定方向にMobをテレポートする。  floatのリスト型。  Direction[0]は水平方向、Direction[1]は垂直方向(-が上、+が下)で、デフォルトはTargetのエンティティの向きの相対向き指定となる。  0.01単位で指定する。 |
| Absolute | Horizontal |  | × | Directionの方向決定方法を指定する。`true`の場合`Direction[0]`(水平方向)が絶対向きになる。 |
|  | Vertical |  | × | `true`の場合`Direction[1]`(垂直方向)が絶対向きになる。 |
| DirectionRange |  |  | ×  **Direction**が必須 | floatのリスト型。  各方向のばらつき度を指定する。0以上の指定をする。  Direction[0]がXf、DirectionRange[0]がYの場合、X\~(X+Y)となる。 |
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
| Tags |  |  | ○ | Tagsには[データファイルへのパス](https://github.com/TUSB/TheUnusualSkyBlock/wiki/MOBのフォルダ説明)を使用する。  MOB管理シートからもコピーできる。  このスキルを実行時にエンティティが持っているTagsは`mob_data: Tags`に退避させているので、参照や操作をする場合にはこちらを使う。 |

#### "Casting"
スキル使用前の詠唱のような演出を表示する。
| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
|  |  |  | - |  |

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
| Player | Damage |  | × | プレイヤーへダメージを与える。  double型。  指定しない場合、自身の魔法攻撃力の値になる。 |
|  | EPF |  | × | int型。  軽減効果のある[エンチャントプロテクションファクター](https://minecraft.gamepedia.com/Armor#Enchantments)の合計値を指定する。 |
|  | DamageType |  | × | List型  `EPF`が未指定もしくは0未満の場合、プレイヤーのどののエンチャントを参照してEPFを自動取得するか指定する。デフォルトは`"Global"`  `"Global"`:ダメージ軽減 `"Fire"`:火炎耐性 `"Blast"`:爆発耐性 `"Projectile"`:飛び道具耐性 `"Fall"`:落下耐性 |
|  | DisableParticle |  | × | bool型。  `true`の場合、パーティクルを表示する。 |
|  | BypassArmor |  | × | `true`の場合、防御力/防具強度を無視する。 |
|  | BypassResistance |  | × | bool型。  `true`の場合、耐性エフェクトを無視する。 |
| MP | MP |  | ○ | int型。プレイヤーのMPの増減値を指定する。 |
|  | Percent |  | × | bool型。  `true`のとき、プレイヤーのMPの増減値が%になる。 |
|  | Absorb |  | × | bool型。  `true`のとき、プレイヤーのMPを吸収するようになる。 |
| AEC |  |  | × | ダメージを与えたエンティティの位置に`AEC`を召喚する。  召喚するAECのNBTを指定する。 |
| Distance | Min |  | × | double型。ダメージを与える範囲(半径)の最小を指定する。0.01単位で指定する。  これが0または未指定の場合、自身にもダメージが与えられる。 |
|  | Max |  | ○ | double型。ダメージを与えるエンティティの範囲(半径)の最大を指定する。0.01単位で指定する。  最大距離は128m。 |
| Explosion |  |  | × | int型。爆発判定を指定する。  0でダメージなしノクバなしの演出のみ。-1でダメージなしノクバのみになる。 |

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
| ↑ | Add |  | × | double型。方向の指定に対し加減算を行う。 |
| ↑ | Limit |  | × | double型。`Add`の加減算に対しての制限を指定する。 |
| ↑ | Set |  | × | double型。現在の値を強制的に変更する。 |
| ↑ | Range |  | × | double型。 AddやSetの値のばらつき度を指定する。  Add・SetがX、RangeがYの場合、X~(X+Y)となる。 |

</details>


#### "ChangeAI"
MobのAIを変更する。  
変更可能なトリガーは`Death`,`Time`,`Damage`,`Attack`,`Passenger`
| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Death |  |  | × | List型。  変更する`Death`のスキルの内容を記述する。 |
| Time |  |  | × | List型。  変更する`Time`のスキルの内容を記述する。 |
| Damage |  |  | × | List型。  変更する`Damage`のスキルの内容を記述する。 |
| Attack |  |  | × | List型。  変更する`Attack`のスキルの内容を記述する。 |
| Passenger |  |  | × | List型。  変更する`Passenger`のスキルの内容を記述する。 |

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
| ↑ | Set |  | × | int型。  指定した値に変更 |
| ↑ | Add |  | × | int型。  指定した値をだけ加算する。 |
| ↑ | Limit |  | × | 値の上限・下限を指定する。 |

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
| Argument |  |  | × | [`ScoreDamage`](https://github.com/ChenCMD/MCCMD-ScoreDamage#使い方)の指定をする。Callスキルの[`Damage.Player`](https://github.com/TUSB/TheUnusualSkyBlock/wiki/Callの条件・スキル一覧と指定方法#damage)の指定方法を参考すること。  未指定の場合、`DamageType`は`Global`,`Projectile`となり、ダメージ値はMobの物理攻撃力値となる。 |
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

| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Loop |  |  | ○ | 1Loopあたり0.5mの距離になる。 |

</details>

</details>

#### "Rotate"
自身のRotationに値を追加する。
| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
| Horizontal |  |  | × | float型。0.01単位で指定可能。  自身の`Rotation[0]`に値を追加する。 |
| Vertical |  |  | × | float型。0.01単位で指定可能。  自身の`Rotation[1]`に値を追加する。 |

<details>
  <summary>テンプレート</summary>

| スキルデータ | 子タグ | 孫タグ | 必須 | 内容説明 |
| ----------- | ------ | ----- | ---- | -------- |
|  |  |  |  |  |

</details>

---

## おさらいとまとめ

<span style="font-size: 700%; color: red;">{Execute:"①",Name:"②",③,Condition:[{④,⑤}]},{Name:"②",③,Condition:[{④,⑤}]}</span>

[①](https://github.com/TUSB/TheUnusualSkyBlock/wiki/Callの条件・スキル一覧と指定方法#execute) `Execute` 任意。必ず１つ目の`Name`に記述。

[②](https://github.com/TUSB/TheUnusualSkyBlock/wiki/Callの条件・スキル一覧と指定方法#スキル一覧) `スキル名` ここの記載によって③の項目が変わる

[③](https://github.com/TUSB/TheUnusualSkyBlock/wiki/Callの条件・スキル一覧と指定方法#スキル一覧) `スキルデータ`

[④](https://github.com/TUSB/TheUnusualSkyBlock/wiki/Callの条件・スキル一覧と指定方法#condition) `条件データ` 任意。Condition内の指定。

[⑤](https://github.com/TUSB/TheUnusualSkyBlock/wiki/Callの条件・スキル一覧と指定方法#inverse) `Inverse` 任意。④が必須。④の条件失敗した場合に発動。`Logic`も同様任意ではあるが書かない場合ANDになる。



## 指定例
`Call`に記述する例をまとめる。  
シートに直接コピペすることができます。

### Condition,CallSkill全部乗せ  
```
{Name:"ChangeTurn",Random:true,Condition:[{Name:"HasTarget",Logic:"OR",Target:{Look:"player",Radius:32},Inverse:true},{Name:"RandomChance",Chance:0.45d}]},{Name:"Kill",Condition:[{Name:"RandomChance",Chance:0.45d}]},{Name:"Spawn",SpawnEntities:[[{Tags:[DebugRoom,Ground,Blow,Sinensama,SpawnParticles],Level:10}]]}
```
```
{Execute:"Random",Name:"Step",Target:{Look:"player",Radius:16},Speed:0.08d,SpeedRange:1.2d,Condition:[{Name:"HasTarget",Logic:"AND",Target:{Look:"player",Radius:16}},{Name:"RandomChance",Chance:0.75d,Inverse:true}]},{Name:"Spawn",SpawnEntities:[[{Tags:[Global,Other,Blow,Bullet,LatticeBullet],Level:1}]],Direction:[0.0f,-90.0f],Speed:0.8d,Condition:[{Name:"RandomChance",Chance:0.45d}]},{Name:"MergeNBT",NBT:{CutomName:'{"translate":"もう怒ったぞー！"}',CustomNameVisible:true}}
```
CallDamageに指定
```
{Element:[Fire,Light],Name:"Teleport",Direction:[0f,-90f],DirectionRange:[180.0f,180.0f],Absolute:{Horizontal:true,Vertical:true},Speed:4.5d,SpeedRange:7.5}
```
`Execute:"If"`の例  
```
[{Execute:"If",Name:"Message",Message:'{"translate":"コンディションがないので必ずこれが実行"}'},{Name:"Message",Message:'{"translate":"実行されない"}'}]
```
```
[{Execute:"If",Condition:[{Name:"HasTarget",Target:{Look:"player",Radius:8f}}],Name:"Message",Message:'{"text":"プレイヤーがいる"}'},{Name:"Message",Message:'{"text":"プレイヤーがいない"}'}]
```
```
[{Execute:"If",Condition:[{Name:"RandomChance",Chance:0.33}],Name:"Message",Message:'{"text":"A 33%"}'},{Condition:[{Name:"RandomChance",Chance:0.33}],Name:"Message",Message:'{"text":"B 33%"}'},{Name:"Message",Message:'{"text":"C 33%"}'}]
```

### Condtion

* `Target`  
```
{Condition:[{Name:"HasTarget",Target:{Look:"player",Radius:32},Inverse:true}],Name:"ChangeTurn",Random:true}
```

* `RandomChance`  
```
{Condition:[{Name:"RandomChance",Chance:0.45d}],Name:"ChangeTurn",Random:true}
```

* `MP`,`HP`,`MinMP`,`MinHP`  
<details>
  <summary>長いので圧縮</summary>

```
{Condition:[{Name:"MP",MP:10}],Name:"ChangeTurn",Random:true}
```
```
{Condition:[{Name:"HP",HP:10,Percent:true}],Name:"ChangeTurn",Random:true}
```
```
{Condition:[{Name:"MinMP",MP:75,Percent:1b,Inverse:1b,Logic:"AND"},{Name:"MP",MP:5}],Name:"Step",Direction:[0f,-90f],DirectionRange:[180.0f,180.0f],Absolute:{Horizontal:true,Vertical:true},Speed:0.3d,SpeedRange:0.2d}
```

* Condition MP 基本編

```
{Name:"ChangeTurn",Random:true,Condition:[{Name:"MinMP",MP:5}]}
```
**MPが5以上あれば、実行。**
```
{Name:"ChangeTurn",Random:true,Condition:[{Name:"MP",MP:5}]}
```
**MPが5以上あれば、MP5消費して実行。**
```
{Name:"ChangeTurn",Random:true,Condition:[{Name:"MP",MP:25,Percent:true}]}
```
**MPが25%以上あれば、MP25%消費して実行。**
```
{Name:"ChangeTurn",Random:true,Condition:[{Name:"MinMP",MP:75,Percent:true,Inverse:true},{Name:"MP",MP:5}]}
```
**MPが75%以下の時、MP5消費して実行。**



* Condition HP 基本編

```
{Name:"ChangeTurn",Random:true,Condition:[{Name:"MinHP",HP:10}]}
```
**HPが10以上あれば、実行。**
```
{Name:"ChangeTurn",Random:true,Condition:[{Name:"HP",HP:10}]}
```
**HPが10以上あれば、HP10消費して実行。**
```
{Name:"ChangeTurn",Random:true,Condition:[{Name:"HP",HP:50,Percent:true}]}
```
**HPが50%以上あれば、HP50%消費して実行。**
```
{Name:"ChangeTurn",Random:true,Condition:[{Name:"MinHP",HP:40,Percent:true,Inverse:true},{Name:"HP",HP:10}]}
```
**HPが40%以下の時、HP10消費して実行。**



* Condition HPMP 混成応用編

```
{Name:"ChangeTurn",Random:true,Condition:[{Name:"MinHP",HP:50,Percent:true,Inverse:true},{Name:"MP",MP:5},{Name:"HP",HP:-30}]}
```
**HPが50%以下の時、MP5消費し、HPを30回復して実行。**
```
{Name:"ChangeTurn",Random:true,Condition:[{Name:"MinMP",MP:5,Percent:true,Inverse:true},{Name:"MinHP",HP:50,Percent:true},{Name:"HP",HP:30},{Name:"HP",HP:-200}]}
```
**MPが5%以下で、HPが50%以上の時、HP30消費し、MPを200回復して実行。**
```
{Name:"ChangeTurn",Random:true,Condition:[{Name:"MinMP",MP:20,Percent:true,Inverse:true},{Name:"MinHP",HP:20,Percent:true,Inverse:true},{Name:"MP",MP:19,Percent:true},{Name:"HP",HP:19,Percent:true}]}
```
**MP、HPが20%以下である時、MP、HP19%消費して実行。**
```
{Name:"ChangeTurn",Random:true,Condition:[{Name:"MinMP",MP:100,Percent:true},{Name:"MP",MP:100,Percent:true}]}
```
**MPが100%以上の時、MP100%消費して実行。**

</details>

* `"CheckNBT"`  
```
{Name:"CheckNBT",NBT:{OnGround:1b}}
```
```
{Name:"CheckNBT",NBT:{Tags:[A]}}
```

* `"CheckBlock"`  
```
{Name:"CheckBlock",Block:[Water,Lava]}
```

* `"Function"`  
```
{Name:"Function",Tags:[Global,Neutrality,Blow,PassingTree,ItemDetectionLogs]}
```

### CallSkill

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
{Name:"Casting"}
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
{Name:"Laser",Loop:50,Argument:{}}
```

* `"Rotate"`
```
{Name:"Rotate",Horizontal:60.0f,Vertical:3.5f}
```
