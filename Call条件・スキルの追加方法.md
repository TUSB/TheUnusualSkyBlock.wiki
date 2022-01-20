# Call条件・スキルの追加方法
スキルを発動する条件とスキルの追加する方法をまとめる。

## 目次

* [条件の追加方法](#1)
  * [条件の分岐を追加する](#1-1)
  * [条件判定ファイルを作成する](#1-2)
* [スキルの追加方法](#2)
  * [スキルの分岐を追加する](#2-1)
  * [スキルファイルを作成する](#2-2)
* [`NameLaser`の追加方法](#3)
  * [レーザーの分岐を追加する](#3-1)
  * [レーザーの処理を追加する](#3-2)
* [追加した後](#4)

<a id="1"></a>
## 条件の追加方法
<a id="1-1"></a>
### 条件の分岐を追加する。
![条件分岐追加フォルダ](https://media.discordapp.net/attachments/927178445010649131/933568042644955236/unknown.png)  
![条件分岐追加ファイル](https://media.discordapp.net/attachments/927178445010649131/933568132176576563/unknown.png)  
`enemy:ai/call/condition/condition/`ファイルの`条件フラグ`の下に
```
execute if data storage mob_data: Call.Condition{Name:"<条件名>"} run function enemy:ai/call/condition/<条件判定ファイル名>
```
を追加する。  
`Name:"<条件名>"`のところに`Call[].Condition[].Name`で記述する条件名を書いておく。  
`<条件判定ファイル名>`は適切な名前を付けておく。

<a id="1-2"></a>
### 条件判定ファイルを作成する。  
![条件判定ファイル](https://media.discordapp.net/attachments/927178445010649131/933568748701511710/unknown.png)  
`enemy:ai/call/condition/condition/`フォルダの中に、`<条件ファイル名>"`で付けた名前のファイルもしくはフォルダを作成する。  
あとは条件の内容を自由に作成しましょう。  
ファイルの最後に、条件に成功した場合は`_ Calc`を`1`に設定し、条件に失敗した場合は`_ Calc`を`0`に設定する。

#### 注意点 
条件データについては、`mob_data: Condition`に記述されています。  

<a id="2"></a>
## スキルの追加方法
<a id="2-1"></a>
### スキルの分岐を追加する
![スキル追加分岐フォルダ](https://media.discordapp.net/attachments/927178445010649131/933569251363655810/unknown.png)  
![スキル追加分岐ファイル](https://media.discordapp.net/attachments/927178445010649131/933569486915780710/unknown.png)  
`enemy:ai/call/call`ファイルに
```
execute if data storage mob_data: Call{Name:"<スキル名>"} run
```
を追加する。  
`Name:"<スキル名>"`のところにCallで記述するスキル名を書いておく。  
runの後には、1コマンドで済むならそのコマンドを書き、functionにつなげるならfunctionコマンドでスキルファイルを呼び出す。

<a id="2-3"></a>
### スキルファイルを作成する
スキルが上の分岐ファイル内で完結しているなら追加しなくてもよい。  
![スキルファイル追加](https://media.discordapp.net/attachments/927178445010649131/933570679591305226/unknown.png)  
`skill:enemy/`フォルダの中に、`Name:"<スキル名>"`で付けた名前のファイルもしくはフォルダを作成する。  
あとはスキルの内容を自由に作成しましょう。  

#### 注意点
モブのAIの編集をするときは、`oh_my_dat:`ではなく、`mob_data:`で編集してください。  
スキルデータについては、`mob_data: Call`に記述されています。

<a id="3"></a>
## [`Name:"Laser"`](https://github.com/TUSB/TheUnusualSkyBlock/wiki/Callの条件・スキル一覧と指定方法#laser)の追加方法
<a id="3-1"></a>
### レーザーの分岐を追加する
![レーザー追加フォルダ](https://media.discordapp.net/attachments/927178445010649131/933571172057088030/unknown.png)  
`skill:enemy/laser/main/fork`ファイルに
```
execute if data storage mob_data: Call{Laser:"<レーザー名>"} run function skill:enemy/laser/loop/<LaserFunction>
```
を追加する。  
`Laser:"<レーザー名>"`のところにCallで記述するレーザー名を書いておく。  
runの後には、レーザーの処理を行うfunctionへコマンドで呼び出す。`<LaserFunction>`をfunctionのファイル名にする。

<a id="3-2"></a>
### レーザーの処理を追加する
レーザーでは主に、ダメージを与える・演出を表示する・照射距離を設定する、などの処理を記述する。  

#### ダメージの与え方
> [`skill:enemy/laser/loop/test`](https://github.com/TUSB/TheUnusualSkyBlock/blob/a71553726b416fd98e2b19586c8e640805599f89/data/skill/functions/enemy/laser/loop/test.mcfunction#L2)
```
execute positioned ^ ^ ^0.5 as @a[gamemode=!creative,gamemode=!spectator,scores={SnowballTime=0..},dx=0,dy=0,dz=0] run function skill:enemy/laser/main/damage
```
プレイヤーへのセレクターには、`[scores={SnowballTime=0..}]`を追加しておくと良い。これは投てき物ダメージのクールダウン用である。  
ダメージを与えるプレイヤーをasで指定して、`skill:enemy/laser/main/damage`を実行する。

#### 演出を表示
`makeup`名前空間に`makeup:skill/enemy/laser/loop/<LaserFunction>`ファイルを用意し、このfunctionを実行させる。レーザーが照射された線上に演出が表示される。

#### 照射距離の設定
Loop指定をするときに、1Loopにつき何mレーザーが進むかを指定する。
> [`skill:enemy/laser/loop/test`](https://github.com/TUSB/TheUnusualSkyBlock/blob/a71553726b416fd98e2b19586c8e640805599f89/data/skill/functions/enemy/laser/loop/test.mcfunction#L8-L9)
```
execute store result storage mob_data: Call.Loop int 0.99999 run data get storage mob_data: Call.Loop
execute unless data storage mob_data: Call{Loop:0} positioned ^ ^ ^0.5 if block ^ ^ ^ air run function skill:enemy/laser/loop/test
```
Loop回数は`Call.Loop`に保存されており、これを0.99999倍して同じところに保存すると値が1減る。(3を0.99999倍すると、2.99997だが切り捨てで2となる。)  
`unless data storage Call{Loop:0}`でLoopが0以外のときに実行、さらに、`if block ^ ^ ^ air`で、空気のときのみレーザー処理が実行されるようになる。  
`positionded ^ ^ ^x`で1Loopにつきxmレーザーが進むという指定ができる。

<a id="4"></a>
## 追加した後
条件・スキルの名前、条件データ・スキルデータ、使用方法などをシステム班やモブ班に共有してください。
