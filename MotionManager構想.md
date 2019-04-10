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
#### ModifyDirection --- 向きを補正する
* RotateSpeed (double) --- 横方向回転速度(時計周り)
    * Min (double) --- 横方向回転速度最低値
    * Max (double) --- 横方向回転速度最大値
* TiltSpeed (double) --- 縦方向回転速度(下方向)
    * Min (double) --- 縦方向回転速度最低値
    * Min (double) --- 縦方向回転速度最大値
* RotateAngle (double) --- 横方向補正角度(時計回り)
    * Min (double) --- 横方向補正角度最低値
    * Min (double) --- 横方向補正角度最大値
* TiltAngle (double) --- 縦方向補正角度(下方向)
    * Min (double) --- 縦方向補正角度最低値
    * Min (double) --- 縦方向補正角度最大値
* Target (enum) --- 指定したタイプの最も近いターゲットの向きに補正する
    * Player --- プレイヤーをターゲットとする
    * Friendly --- プレイヤー、ペット、味方NPCをターゲットとする
    * Enemy --- 敵をターゲットとする
    * Current --- 現在座標をターゲットとする(TargetX/Y/Zを上書きする)
* TargetX (double) --- 指定した絶対X座標の向きに補正する
* TargetY (double) --- 指定した絶対Y座標の向きに補正する
* TargetZ (double) --- 指定した絶対Z座標の向きに補正する
* TargetOffsetX (double) --- 指定した相対X座標の向きに補正する
* TargetOffsetY (double) --- 指定した相対Y座標の向きに補正する
* TargetOffsetZ (double) --- 指定した相対Z座標の向きに補正する
* Interpolator (interpolator) --- 補正タイミング設定(後述のInterpolatorを指定する)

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
