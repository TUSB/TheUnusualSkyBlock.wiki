***
target_manager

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
* UseTarget (tag) --- 内部タグ
* IsActive (tag) --- 内部タグ
* Managed (tag) --- 内部タグ(Enemy + Alliance + Player)
* TimeToSeek (score) --- 内部スコア

***
direction_manager

#### ModifyDirection --- 向き補正指定nbt
* Initialize (enum) --- 最初の向き
* * Natural
* * NearPlayer
* * NearAlliance
* * NearEnemy
* Base (enum) --- 向きの基準点
* * Natural
* * NearPlayer
* * Target
* * Zero --- Rotation:[0f, 0f]
* Offset -- 基準点の補正
* * Forward (double) --- 向いている方向の前方向に基準点を補正する
* * X (double) --- X座標方向に基準点を補正する
* * Y (double) --- Y座標方向に基準点を補正する
* * Z (double) --- Z座標方向に基準点を補正する
* * Rotate (double) --- 横補正角度基準
* * * Min (double) --- 横補正角度基準最小値
* * * Max (double) --- 横補正角度基準最大値
* * Tilt (double) -- 縦補正角度基準
* * * Min (double) --- 縦補正角度基準最小値
* * * Max (double) --- 縦補正角度基準最大値
* Rotate --- 横方向補正角度(時計回り)
* * Speed (double) --- 横回転速度
* * Acceleration (double) --- 横回転加速度
* * MinSpeed (double) --- 横回転速度最小値
* * MaxSpeed (double) --- 横回転速度最大値
* Tilt --- 縦方向補正角度(下方向)
* * Speed (double) --- 縦回転速度
* * Acceleration (double) --- 縦回転加速度
* * MinSpeed (double) --- 縦回転速度最小値
* * MaxSpeed (double) --- 縦回転速度最大値
* Interpolator (interpolator) --- 補正タイミング設定(後述のInterpolatorを指定する)

***
motion_manager

***
#### ModifyMotion ---- モーションを補正する
* EnableDistance (double) --- 指定した距離「以上」でのみ「補正」する
* Speed (double) --- 向いている方向の「前方向」にこの速度で補正をかける
    * Min (double) --- 補正速度最小値
    * Max (double) --- 補正速度最大値
* HorizontalSpeed (double) --- 向いている方向の「左方向」にこの速度で補正をかける
    * Min (double) --- 補正速度最小値
    * Max (double) --- 補正速度最大値
* VerticalSpeed (double) --- 向いている方向の「下方向」にこの速度で補正をかける
    * Min (double) --- 補正速度最小値
    * Max (double) --- 補正速度最大値
* Acceleration (double) --- 向いている方向の「前方向」に加速していく(前向きの重力)
* SideWind (double) --- 向いている方向の「左方向」に加速していく(前向きの重力)
* Gravity (double) --- 向いている方向の「下方向」に加速していく(下向きの重力)
* IgnoreCurrent (bool) --- 現在のモーションを無視する
* Interpolator (interpolator) --- 補正タイミング設定(後述のInterpolatorを指定する)

***
#### DanceMotion --- ステップを踏ませる（一瞬モーションに加算する）
* DisableDistance (double) --- 指定した距離「未満」でのみ「ステップ」を踏ませる
* StepForward --- 前方向に一時加速
    * Speed (double) --- 指定した速度でステップを踏ませる
        * Min (double) --- 速度最小値
        * Max (double) --- 速度最大値
    * Rhythm (double) --- 指定した間隔でステップを踏ませる
        * Min (double) --- リズム最小値
        * Max (double) --- リズム最大値
* StepBackward --- 後ろ方向に一時加速
    * (同じ)
* StepRight --- 右方向に一時加速
    * (同じ)
* StepLeft --- 左方向に一時加速
    * (同じ)
* StepHorizontal --- 左右方向プレイヤーに近づく側に一時加速 (プレイヤーに向いていればStepRightに同じ)
    * (同じ)
* StepUp --- 上方向に一時加速
    * (同じ)
* StepDown --- 下方向に一時加速
    * (同じ)
* StepVertical --- 上下方向プレイヤーに近づく側に一時加速
    * (同じ)

***
#### ReverseMotion --- モーションを反転する
* DisableDistance (double) --- 指定した距離「未満」でのみ「反転」する
* ReverseOnHurt (bool) --- 被ダメージ時に反転する

***
#### FreezeMotion --- モーションを停止させる
* Time (double) --- 停止時間
* Speed (double) --- 停止時間経過速度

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

***
#### AimAndApplyOnInit --- 最初に向き補正・速度補正をかけるInterpolator
* Duration (double) --- 継続までの遅延時間
* ContinueWith (ModifyMotion or ModifyDirection) --- カウントが0になった時に置き換わるModifier (Staticタグが付いていないと無効)

***
#### AimOnInitAndLateApply --- 最初に向き補正をかけ、後で速度補正をかけるInterpolator
* Duration (double) --- 遅延時間
* ContinueWith (ModifyMotion or ModifyDirection) --- カウントが0になった時に置き換わるModifier (Staticタグが付いていないと無効)

***
#### ApplyOnInitAndLateAim --- 最初に速度補正をかけ、後で向き補正をかけるInterpolator
* Duration (double) --- 遅延時間
* ContinueWith (ModifyMotion or ModifyDirection) --- カウントが0になった時に置き換わるModifier (Staticタグが付いていないと無効)

***
#### LateAimAndApply --- 後で向き補正と速度補正をかけるInterpolator
* Duration (double) --- 遅延時間
* ContinueWith (ModifyMotion or ModifyDirection) --- カウントが0になった時に置き換わるModifier (Staticタグが付いていないと無効)
