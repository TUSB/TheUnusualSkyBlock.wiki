***
サンプル

```
    summon minecraft:husk ~ ~ ~ {Tags:[
        Enemy,
        Ally,
        Boss,
        Colony,
        Pet,
        Bullet],
        Passengers:[{id:snowball,Tags:[Parameter],Item:{tag:{
            TargetSettings:{
                Target:Natural,
                Target:Ally,
                Target:Enemy,
                ActiveTrigger:Always,
                ActiveTrigger:Damaged,
                Detect:Nearest,
                Detect:ByXRay,
                Detect:BySight,
                Destination:Update,
                Destination:Memorize,
                Destination:Direction,
                FollowRange:12.34d,
                DesiredHight:12.34d,
                DesiredDistance:12.34d,
            },
            MoveSettingsList:[
                {
                    StartDirection:{
                        RotateOffset:{
                            Mean:12.34d,
                            Range:12.34d
                        },
                        TiltOffset:{
                            Mean:12.34d,
                            Range:12.34d,
                        }
                    },
                    TargetOffset:{
                        Forward:12.34d,
                        Upward:12.34d
                    },
                    SpinSpeed:12.34d,
                    Forward:{
                        Acceleration:0.1234d,
                        Speed:0.1234d,
                        MinSpeed:-0.1234d,
                        MaxSpeed:0.1234d,
                    },
                    Upward:{
                        Acceleration:0.1234d,
                        Speed:0.1234d,
                        MinSpeed:-0.1234d,
                        MaxSpeed:0.1234d,
                    },
                    Leftward:{
                        Acceleration:0.1234d,
                        Speed:0.1234d,
                        MinSpeed:-0.1234d,
                        MaxSpeed:0.1234d,
                    },
                    Repeater:{
                        Delay:{
                            Mean:12.34d,
                            Range:12.34d,
                        },
                        Duration:{
                            Mean:12.34d,
                            Range:12.34d,
                        },
                        Count:12,
                        Carry:On,
                        Carry:Off
                    }
                }
            ]
        }}}]}
```

***

#### Tags(通常のタグ)
* Enemy --- 敵側
* Ally --- 味方側
* Boss --- 優先的に狙われるモブに付ける(未実装)
* Colony --- ターゲットされない雑魚モブにつける
* Pet --- マスターを持つColony(未実装)
* Bullet --- 弾に付ける

***
### Parameter

#### TargetSettings
* Target
* * Natural --- ターゲットを取らない
* * Ally --- プレイヤー側をターゲットする
* * Enemy --- モンスター側をターゲットする
* ActiveTrigger
* * Always --- 常にターゲットを探す
* * Damaged --- ダメージを受けた時にターゲットを探す(未実装)
* Detect
* * Nearest --- 最も近い対象をターゲットする
* * ByXRay --- 向いている方向で最も近い対象を壁を無視してターゲットする
* * BySight --- 向いている方向で最も近い見える対象をターゲットする
* Destination
* * Update --- 常にターゲットの現在地点を目指す
* * Memorize --- ターゲット時の位置を目指す
* * Direction --- ターゲット時の向きを目指す
* FollowRange --- 追跡距離(m) : 0.00d
* DesiredHeight --- ターゲットより上に位置取ろうとする距離(m) : 0.00d
* DesiredDistance --- ターゲットから取ろうとする距離(m) : 0.00d

***

#### MoveSettingsList
* StartDirection
* * RotateOffset
* * * Mean --- 動き開始時の水平相対角度中央値(deg) : 0.00d
* * * Range --- 動き開始時の水平相対角度ばらつき範囲(deg) : 0.00d
* * TiltOffset
* * * Mean --- 動き開始時の垂直相対角度中央値(deg) : 0.00d
* * * Range --- 動き開始時の垂直相対角度ばらつき範囲(deg) : 0.00d
* SpinSpeed --- 目的地へ向きを変える速さ(deg/tick) : 0.00d
* Forward
* * Acceleration --- 前へ加速する速さ(m/tick) : 0.0000d
* * Speed --- 前へ進む速さ(m/tick) : 0.0000d
* * MinSpeed --- 前へ進む速さ最小値(m/tick) : 0.0000d
* * MaxSpeed --- 前へ進む速さ最大値(m/tick) : 0.0000d
* Upward
* * Acceleration --- 上へ加速する速さ(m/tick) : 0.0000d
* * Speed --- 上へ進む速さ(m/tick) : 0.0000d
* * MinSpeed --- 上へ進む速さ最小値(m/tick) : 0.0000d
* * MaxSpeed --- 上へ進む速さ最大値(m/tick) : 0.0000d
* Leftward
* * Acceleration --- 左へ加速する速さ(m/tick) : 0.0000d
* * Speed --- 左へ進む速さ(m/tick) : 0.0000d
* * MinSpeed --- 左へ進む速さ最小値(m/tick) : 0.0000d
* * MaxSpeed --- 左へ進む速さ最大値(m/tick) : 0.0000d
* Repeater
* * Delay
* * * Mean --- AI適用開始までの時間の中央値(sec) : 0.00d
* * * Range --- AI適用開始までの時間のばらつき範囲(sec) : 0.00d
* * Duration
* * * Mean --- AI適用終了までの時間の中央値(sec) : 0.00d
* * * Range --- AI適用終了までの時間のばらつき範囲(sec) : 0.00d
* * Count --- 繰り返し回数(回) : 0
* * Carry
* * * Off --- 現在の動きの設定は持ち越さない(繰り返し回数が終わればリストからなくなる)
* * * On --- 現在の動きの設定を持ち越す(繰り返し回数が終わるとリストの最後に移す)

***
## 以下古い情報
behaviour_manager

***
#### DefineTarget --- ターゲット指定nbt
* TargetType (enum) --- 普段のターゲットを決める
** Natural--- ターゲットを取らない
** NearPlayer --- 近くのプレイヤー
** TargetPlayer --- ターゲットしたプレイヤー
** TargetAlliance --- ターゲットしたプレイヤー側モブ
** TargetEnemy --- ターゲットしたモンスター側モブ
* ActiveType (enum) --- いつターゲットを取るか決める
** Always --- 常に
** Damaged --- ダメージを受けた時
* DesiredDistance (double) --- ターゲットとの望む距離
* RunAway (bool) --- ターゲットから逃げるタイプにする

***
#### DefineDirection --- 向き補正指定nbt
* TargetPos --- 向きの基準点を明示的に指定する場合
** X (double) --- X座標の基準点を設定する
** Y (double) --- Y座標の基準点を設定する
** Z (double) --- Z座標の基準点を設定する
** OffsetX (double) --- X座標の基準点を相対的に設定する
** OffsetY (double) --- Y座標の基準点を相対的に設定する
** OffsetZ (double) --- Z座標の基準点を相対的に設定する
* UpdateTargetPos (bool) --- 毎tick、TargetTypeに従ってTargetPosを上書きするかどうか
###### 最初は、Positionが指定されていない座標のみ、TargetTypeに従ってPositionを上書きする
* RotateAngle (double) --- 横方向相対角度初期値(時計回り)
** Min (double) --- 横回転相対角度初期値最小値
** Max (double) --- 横回転相対角度初期値最大値
* TiltAngle (double) --- 縦方向相対角度初期値(下方向)
** Min (double) --- 縦回転相対角度初期値最小値
** Max (double) --- 縦回転相対角度初期値最大値
* RotateSpeed (double) --- 横方向補正速度(時計回り)
* TiltSpeed (double) --- 縦方向補正速度(下方向)
* Interpolator (interpolator) --- 補正タイミング設定
** StartTime (double) --- 適用開始時間
*** Min (double) --- 適用開始時間最小値
*** Max (double) --- 適用開始時間最大値
* EndTime (double) --- 適用終了時間
*** Min (double) --- 適用終了時間最小値
** * Max (double) --- 適用終了時間最大値
** Duration (double) --- 繰り返し間隔時間
** RepeatCount (int : 1) --- 繰り返し回数
** Continue (bool) --- カウントが0になった時に次のDefineMoveに置き換えるかどうか

#### DefineMove --- 動き補正指定nbt
* Origin --- 現在の基準座標
** IgnoreMotion (bool) --- 現在のモーションを無視
** IgnoreRotate (bool) --- 現在の水平回転角を無視
** IgnoreTilt (bool) --- 現在の垂直回転角を無視
** Forward
*** Speed --- 前への速さ
*** Acceleration --- 前への加速度
*** MinSpeed
*** MaxSpeed
** Left
*** Speed --- 左への速さ
*** Acceleration --- 左への加速度
*** MinSpeed
*** MaxSpeed
** Up
*** Speed --- 上への速さ
*** Acceleration --- 上への加速度
*** MinSpeed
*** MaxSpeed
* Axis --- 回転を決める
** Rotate --- 右回り回転
*** Fixed (bool) --- 回転角を固定する
*** Angle (double) --- 回転角
###### Angleの指定がなければ初期化
** Tilt --- 俯角回転
*** Fixed (bool) --- 回転角を固定する
*** Angle (double) --- 回転角
###### Angleの指定がなければ初期化
** Spin (double) --- スピン速度
** Radius (double) --- Originからの距離
* Interpolator (interpolator) --- 補正タイミング設定
** StartTime (double) --- 適用開始時間
*** Min (double) --- 適用開始時間最小値
*** Max (double) --- 適用開始時間最大値
* EndTime (double) --- 適用終了時間
*** Min (double) --- 適用終了時間最小値
*** Max (double) --- 適用終了時間最大値
** Duration (double) --- 繰り返し間隔時間
** RepeatCount (int : 1) --- 繰り返し回数
** Continue (bool) --- カウントが0になった時に次のDefineMoveに置き換えるかどうか

#### DefineDance --- 動き補正指定nbt
* Steps -- ランダムで選ぶ
** Rotate --- 指定した右回転角度でステップを踏ませる
*** Absolete (double) --- 絶対回転角度
*** Relative (double) --- 相対回転角度
** Tilt --- 指定した前回転角度でステップを踏ませる
*** Absolete (double) --- 絶対回転角度
*** Relative (double) --- 相対回転角度
** Speed (double) --- 指定した速度でステップを踏ませる
*** Min (double) --- 速度最小値
*** Max (double) --- 速度最大値
** Rhythm (double) --- 指定した間隔でステップを踏ませる
*** Min (double) --- リズム最小値
*** Max (double) --- リズム最大値
* Interpolator (interpolator) --- 補正タイミング設定
** StartTime (double) --- 適用開始時間
*** Min (double) --- 適用開始時間最小値
*** Max (double) --- 適用開始時間最大値
* EndTime (double) --- 適用終了時間
*** Min (double) --- 適用終了時間最小値
*** Max (double) --- 適用終了時間最大値
** Duration (double) --- 繰り返し間隔時間
** RepeatCount (int : 1) --- 繰り返し回数
** Continue (bool) --- カウントが0になった時に次のDefineMoveに置き換えるかどうか

***
attribute_manager

***
#### DefineResistance --- 
* Freeze (double) --- フリーズ耐性値
* Sleep (double) --- スリープ耐性値
