# MOBのフォルダ説明
MOBのデータを格納するフォルダについての説明をまとめる。  
また、スキルの`"Function"`で呼び出されることもある。

## Dimension
MOBが主に出現するDimension別に分類する。

| 名前 | 説明 |
| ---- | --- |
| global | 全エリアで出現する可能性あり |
| babel | 初期ダンジョンのバベルに登場する |
| battle_area | クエストで専用のMOBと戦う |
| casino | カジノの支配人などのMOBが登場しそう |
| cloudia | クラウディアに登場する |
| control_area | データのみ存在する |
| debug_room | デバッグ用のMOBはここかも |
| desert | 砂漠に登場する  追憶の海  微睡の海溝 |
| end | 本編最後を飾るMOB |
| extra_domain | データのみ存在する |
| flying_island | 飛空島に登場する |
| gullivers_land | ガリバーランドに登場する |
| imaginary_space | 虚数空間に登場する |
| moon | 月に登場する  現在データのみ |
| nether | ネザーに出現する |
| nether_dungeon | 煉獄に出現する |
| nether_trial | データのみ存在する |
| quest_area | クエストで登場する |
| table_mountain | テーブルマウンテンで登場する |
| theater | 劇場で登場する 表も裏もすべてここ |
| tocult_colde | トカルトコルデ・ツルトベルデで登場する |
| underworld | 地下世界で登場する |
| void | 無限奈落に登場する |

## Group
MOBの種別で分類する。

| 名前 | 説明 |
| ---- | --- |
| ground | 地上で活動する  10秒以上空中で活動するならsky |
| sky | 空中で活動する  途中で地上に落ちるものもsky |
| water | 水中で活動する  水陸両用の場合ground |
| other | その他の活動をする  クモの巣の中を移動したり地面の中を潜ったりするもの |
| boss | エリアのボスMOBに分類する |
| friendly | 味方支援をしてくれるMOBに分類する  戦闘参加やHPMP回復をしてくれる |
| neutrality | 完全中立するMOBに分類する  反撃するものはここに入らない  交易村人もここ |
| event | スキルで召喚されるようなMOBに分類する。 |

指定優先度は water > ground > sky


## AI
MOBのAIの大まかな種類で分類する。

| 名前 | 説明 |
| ---- | --- |
| blow | 近接攻撃をする |
| shoot | 飛び道具を用いて攻撃をする |
| summon | トロッコスポナーなどでMOB召喚をする |
| function | 演出専用ファイル |
| bullet | 弾専用ファイル |

指定優先度は blow > summon > shoot

## SubFolder
任意で追加する。  
例えば、アイ系でひとまとめにしたい場合、eyeというSubFolderを作ってその中にアイ系のMOBデータを入れるということができる。  

# フォルダの分け方
一つのモブで、演出コマンドや、召喚するモブなど、複数個のファイルで一つのモブになる場合は、SubFolderにそのモブの名前を記述し、最初に召喚するモブのファイル名を`main`などにする。
