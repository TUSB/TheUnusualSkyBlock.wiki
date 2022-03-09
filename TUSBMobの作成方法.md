# TUSBMobの作成方法
スプレッドシートを用いてMobを作成し、Minecraft上でデバッグして、Commitするまでの手順をまとめる。

## 目次

* [1. スプレッドシートでMobを作成する。](#1)  
  * [1-1. 必要なページを用意する。](#1-1)
  * [1-2. Mobの基本情報を記入する。](#1-2)
  * [1-3. MobのAIを指定。](#1-3)
* [2. Minecraftでデバッグする。](#2)
  * [2-1. Minecraftに反映する準備をする。](#2-1)
  * [2-2. 召喚コマンドを取得する。](#2-2)
  * [2-3. Minecraftに召喚する。](#2-3)
* [3. 作成終了後](#3)
* [4. 上級者向け](#4)
  * [4-1. Passengerの設定](#4-1)
  * [4-2. 交易の設定](#4-2)
  * [4-3. SmartMotionの設定](#4-3)

<a id="1"></a>
## 1. スプレッドシートでMobを作成する。
<a id="1-1"></a>
### 1-1. 必要なページを用意する。
1. [v13 Mob - MOB管理シート](https://docs.google.com/spreadsheets/d/18q90YqRiVPN9V_dRSJqOJjzSZzq0SY0qOBBTV7vCTaE/edit#gid=1339617202)  
1. [[TUSBスプレッドシートの見方#MOB管理シート]]
<a id="1-2"></a>
### 1-2. Mobの基本情報を記入する。
![Mobの基本情報を記入する範囲](https://cdn.discordapp.com/attachments/927178445010649131/927182973122543676/unknown.png)

* `NameJP` - Mobの管理名を記入。  
* `Dimension` から `NameUS` - Mobの管理情報を記入。[[MOBのフォルダ説明]]を参考に記入する。このままfunctionになるため、[a-z0-9/._-]の文字のみを使用する。  
* `ID` - ベースとなるエンティティIDを記入。  
* `ベース` - MobのベースとなるNBTを記入。CustomNameやポーションのエフェクトの指定はここになる。  
* `PortalCooldown` - 数値を指定する。ここに記入すると、0になったときにkillされる`CooldownRequired`も付与される。  
* `DeathLootTable` - 死亡時のLootTableを指定する。  
* `見た目` - Mobの見た目となるNBTを記入。CustomNameやポーションのエフェクトの指定はここになる。

![Mobの基本情報を記入する範囲2](https://media.discordapp.net/attachments/927178445010649131/927182812933685298/unknown.png)

* `最大感知範囲` から `ノックバック力` - Attributeに対応しているので、それに合わせて指定。  
* `炎属性値` から `闇属性値` - 各属性攻撃に対する耐性割合を指定。0で無効 100で等倍 200で2倍となる。  
* `最大HP` から `魔法防御力` - レベルによって変動するステータスの基本値を指定。 指定に迷えば100にしておけばよい。
<a id="1-3"></a>
### 1-3. MobのAIを指定。
※画像は範囲が広すぎたので貼れませんでしたorz

各項目については[[mobのAI]]と内容がリンクしているので参考にすること。
<a id="2"></a>
## 2. Minecraftでデバッグする。
<a id="2-1"></a>
### 2-1. Minecraftに反映する準備をする。
![Minecraftに反映する準備をする。](https://media.discordapp.net/attachments/927178445010649131/927197639097872435/unknown.png)

出力列にチェックを入れるとデータパックへ出力される。  

データパックへは専用ツールを用いて反映させる。[[exportツールの使い方]]を参考に作成したMobをデータパックへ反映させる。
<a id="2-2"></a>
### 2-2. 召喚コマンドを取得する。
[v13 Mob - スポナー管理シート](https://docs.google.com/spreadsheets/d/18q90YqRiVPN9V_dRSJqOJjzSZzq0SY0qOBBTV7vCTaE/edit#gid=645693640)に移動し、必要項目を記入する。

![2-2. 召喚コマンドを取得する。](https://media.discordapp.net/attachments/927178445010649131/927206200712515584/unknown.png)

* `Name` - Mobの名前を記入。  
* `P0-Root` - MOB管理シートの`NameJP`で名付けた名前をコピペする。  
* `Lv0` - 召喚するMobのレベルを指定する。戦わせるプレイヤーと同程度のレベルにするとよい。

![2-2. 召喚コマンドを取得する。2](https://media.discordapp.net/attachments/927178445010649131/927208210715275344/unknown.png)

名前にあったコマンドが記入されているのでコピーする。  
<a id="2-3">
### 2-3. Minecraftに召喚する。
2-2で取得したコマンドをMinecraftで実行する。

**Q. コマンドを使用しても召喚されない！**  
A. Mobの基本情報をしっかり設定していますか？ツールを使用した後、`/reload`と`/function main:load_once`のコマンドを実行しましたか？今までの動作を見直してみてください。
<a id="3"></a>
## 3. 作成終了後

![3. 作成終了後](https://media.discordapp.net/attachments/927178445010649131/927210144683683900/unknown.png)

* `進捗` - 現在のMobの状況にあったものを選択しておく。

完成したら、生成されたファイルたちをcommitする。

---

<a id="4"></a>
## 4. 上級者向け
もう一歩先の複雑なMobの作成方法。
<a id="4-1"></a>
### 4-1. Passengerの設定
上に乗っけるMobがどんなものかで変わる。

* AIがない場合  
MOB管理シートのベース列に直接NBTで記述。

* AIがある場合  
スポナー管理シートのP2列より右側を使用する。  

例となるモブに、ブタ、ウシ、ヒツジを使用する。 

1. Passengersでタワーを作るとき  
![4-1. Passengerの設定](https://media.discordapp.net/attachments/927178445010649131/933278905719218187/unknown.png)

NBTてき表現:
```
pig {Passengers[{cow,Passenger[{sheep}]}]}
```
スプレッドシートのP1,P2に上に乗っけるMobを記述して、C1にチェックを付ける。  
![4-1. Passengerの設定](https://media.discordapp.net/attachments/927178445010649131/933280824336482325/unknown.png)  
Cxにチェックを付けると、そこまでで一つのPassengerにまとめられる。

2. 同じPassengerに2体まとめる。  
![4-1. Passengerの設定](https://cdn.discordapp.com/attachments/927178445010649131/933282835622662164/unknown.png)

NBTてき表現:
```
pig {Passengers[{cow},{sheep}]}
```
スプレッドシートのP1,P2に上に乗っけるMobを記述して、C1にチェックを付けない。  
![4-1. Passengerの設定](https://media.discordapp.net/attachments/927178445010649131/933283190678884352/unknown.png)  
Cxにチェックを付けると、そこまでで一つのPassengerにまとめられる。

<a id="4-2"></a>
### 4-2. 交易の設定
[v13 アイテム - 村人取引](https://docs.google.com/spreadsheets/d/1-O_TOwbs37YKWypL-F9jslmdExLHbMqJ_5l07MgdL0c/edit#gid=238582634)で指定した交易設定をMobに反映させることができる。  
取引テータの作成方法は[こちらを参照](https://github.com/TUSB/TheUnusualSkyBlock/wiki/%E6%9D%91%E4%BA%BA%E5%8F%96%E5%BC%95%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%9C%E3%82%8A%E6%96%B9)すること。  
![4-2. 交易の設定](https://media.discordapp.net/attachments/927178445010649131/948082059002380319/unknown.png)  
1. 村人取引の列に上記のページで作成したデータ名を指定。
2. profession,type列で村人の見た目を指定。
3. 一定回数取引したら消滅させる場合、取引回数列で回数を指定。

<a id="4-3"></a>
### 4-3. SmartMotionの設定
https://github.com/Irohamaru/SmartMotion についての設定をすることができる。  

![4-3. SmartMotionの設定](https://media.discordapp.net/attachments/927178445010649131/948082827960934430/unknown.png)  

SmartMotion列では、SmartMotionを使用したときの動作種類を指定することができる。  

| 種類 | 説明 |
| - | - |
| Break | ブロックに当たったら消滅 |
| Stick | ブロックに当たったら停止 |
| Slide | ブロックに当たった際の処理無し(SmartMotionタグのみを付与) |
| Bounce | ブロックに当たったら跳ね返り |

SmartMotionの有効化や速度についてはCallSkillで操作する。[CallSkill-SmartMotion](https://github.com/TUSB/TheUnusualSkyBlock/wiki/Call-CallSkill#smartmotion)を参照。
