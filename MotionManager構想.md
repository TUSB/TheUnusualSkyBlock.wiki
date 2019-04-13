#### DefineTarget --- ターゲット指定nbt
* TargetType (enum) --- 普段のターゲットを決める
* * Natural
* * NearPlayer
* * TargetPlayer
* * TargetAlliance
* * TargetEnemy
* ActiveType (enum) --- いつ行動するか決める
* * Always
* * Damaged
* DesiredDistance (double) --- ターゲットとの望む距離
* RunAway (bool) --- ターゲットから逃げるタイプにする
* UseTarget (tag) --- 内部タグ
* IsActive (tag) --- 内部タグ
* Managed (tag) --- 内部タグ(Enemy + Alliance + Player)
* TimeToSeek (score) --- 内部スコア

#### DefineMove --- 動き補正指定nbt
* TargetPos --- 向きの基準点を明示的に指定する場合
* * X (double) --- X座標の基準点を設定する
* * Y (double) --- Y座標の基準点を設定する
* * Z (double) --- Z座標の基準点を設定する
* * OffsetX (double) --- X座標の基準点を相対的に設定する
* * OffsetY (double) --- Y座標の基準点を相対的に設定する
* * OffsetZ (double) --- Z座標の基準点を相対的に設定する
* UpdateTargetPos (bool) --- 毎tick、TargetTypeに従ってTargetPosを上書きするかどうか
###### 最初は、Positionが指定されていない座標のみ、TargetTypeに従ってPositionを上書きする
* RotateAngle (double) --- 横方向補正角度(時計回り)
* * Min (double) --- 横回転相対角度初期値最小値
* * Max (double) --- 横回転相対角度初期値最大値
* TiltAngle (double) --- 縦方向補正角度(下方向)
* * Min (double) --- 縦回転相対角度初期値最小値
* * Max (double) --- 縦回転相対角度初期値最大値
* RotateSpeed (double) --- 横方向補正速度(時計回り)
* TiltSpeed (double) --- 縦方向補正速度(下方向)
* Origin
* * IgnoreMotion (bool) --- 現在のモーションを無視
* * IgnoreRotate (bool) --- 現在の水平回転角を無視
* * IgnoreTilt (bool) --- 現在の垂直回転角を無視
* * Forward
* * * Speed
* * * Acceleration
* * * MinSpeed
* * * MaxSpeed
* * Left
* * * Speed
* * * Acceleration
* * * MinSpeed
* * * MaxSpeed
* * Up
* * * Speed
* * * Acceleration
* * * MinSpeed
* * * MaxSpeed
* Axis
* * Rotate
* * * Fixed (bool)
* * * Angle (double)
###### Angleの指定がなければ初期化
* * Tilt
* * * Fixed (bool)
* * * Angle (double)
###### Angleの指定がなければ初期化
* * Spin (double)
* * Radius (double)
* Interpolator (interpolator) --- 補正タイミング設定(後述のInterpolatorを指定する)

***
#### DefineDance --- ステップを踏ませる
* Steps -- ランダムで選ぶ
* * Rotate --- 指定した右回転角度でステップを踏ませる
* * * Absolete (double) --- 絶対回転角度
* * * Relative (double) --- 相対回転角度
* * Tilt --- 指定した前回転角度でステップを踏ませる
* * * Absolete (double) --- 絶対回転角度
* * * Relative (double) --- 相対回転角度
* * Speed (double) --- 指定した速度でステップを踏ませる
* * * Min (double) --- 速度最小値
* * * Max (double) --- 速度最大値
* * Rhythm (double) --- 指定した間隔でステップを踏ませる
* * * Min (double) --- リズム最小値
* * * Max (double) --- リズム最大値
* ActiveDistance --- 指定した距離間でのみステップする
* * Min (double) -- 距離最小値
* * Min (double) -- 距離最大値
* Interpolator (interpolator) --- 補正タイミング設定(後述のInterpolatorを指定する)

***
#### DefineResistance --- 
* Freeze (double) --- フリーズ耐性値
* Sleep (double) --- スリープ耐性値

***
#### Interpolator --- interpolatorの箇所に設定して、タイミングをカスタマイズする
* StartTime (double) --- 適用開始時間
    * Min (double) --- 適用開始時間最小値
    * Max (double) --- 適用開始時間最大値
* EndTime (double) --- 適用終了時間
    * Min (double) --- 適用終了時間最小値
    * Max (double) --- 適用終了時間最大値
* Duration (double) --- 繰り返し間隔時間
* RepeatCount (int : 1) --- 繰り返し回数
* ContinueWith (ModifyMotion or ModifyDirection) --- カウントが0になった時に置き換わるModifier (Staticタグが付いていないと無効)
