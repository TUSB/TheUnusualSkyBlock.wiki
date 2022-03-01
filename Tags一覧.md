# Tags一覧
データパック内で使用されているTagsのうち、製作に有用なタグの情報と使用例についてまとめる。  
**このページでのTagsは`/tag`コマンドで付与し、`[tag=]`で検知できるもの、`Tags:[]`のNBTでエンティティに付与するものである。**

## 目次

# CooldownRequired
* 指定時間後にエンティティをkillする。  
* 指定時間になると、`Garbage`が付与されてkillされる。

### 必要データ
| 種類 | 名前 | 説明 |
|-|-|-|
| Entity_NBT | PortalCooldown | \<int> エンティティが削除されるまでの時間(tick) |

# DelayedTask
* 付与した次のtickに処理を実行する。  
* `main:task/delayed`のfunctionが実行されるため、ここへ処理の追加が必須。  
* 処理が終了した後、タグは削除される。

# FlyingRequired
* 飛翔物が空中にいる間、常に付与されている。  
* 飛翔物のInitialize処理で自動的に付与される。
* 飛翔物が地面に接地した場合、削除される。

### 必要データ
| 種類 | 名前 | 説明 |
|-|-|-|
| Tags | NativeTask | `main:task/native`を実行する |

# Garbage
* エンティティをkillする。  
* Mobに付与すると、`CallOnDeath`を実行してkillする。
* プレイヤーに付与した場合、永久にタグが削除されることなくkillされ続ける。

# HideLevel
* Mobの`CustomName`に自身のレベルを表示しないようにする。  
* Mob管理シートに記述する。

# HasAI
* AIを持っているエンティティに付与される。  
* exportツールによって自動的に付与される。

# HasSkillSnowball
* `Passengers`に`SkillSnowball`タグを持った雪玉がある場合付与する。  
* `SkillSnowball`をお片付けするために必要。

### 必要なデータ
| 種類 | 名前 | 説明 |
|-|-|-|
| Tags | NativeTask | `main:task/native`を実行する |
| Tags | FlyingRequired | `entity:in_ground`を実行する |

# IgnoreReflection
* 矢の反射削除処理を実行しないようにする。

### 必要なデータ
| 種類 | 名前 | 説明 |
|-|-|-|
| Tags | NativeTask | `main:task/native`を実行する |

# Initialized
* 初期化処理を実行し終わったエンティティに自動付与される。

# Initializing
* 初期化処理が実行されていないエンティティを指定するために使用する一時タグ。  
* 不具合を起こす原因となりうるため、必ず削除すること。  
* `[tag=!Initialize]`でも同じような指定ができる。

# KillInGround
* 地面に接地したときに、自身に`Garbage`タグを付与しkillする。

### 必要なデータ
| 種類 | 名前 | 説明 |
|-|-|-|
| Tags | NativeTask | `main:task/native`を実行する |
| Tags | FlyingRequired | `entity:in_ground`を実行する |

# Spawn
* Mob召喚用エンティティに付与されている。  
* 自身に記録されている`SpawnEntities`の内容からMobを召喚する。

# Mob
* Mobに自動付与される。  
* プレイヤーからのダメージを受ける。  
* スキルやエンチャントのダメージを受ける。

# NativeTask
* このタグが付与されたエンティティが存在する限り、`main:task/native`が実行され続ける。

# NeverRemain
* 初期化処理時に、以下のデータがmergeされる。

```
{FallHurtMax:2147483647,FallingDistance:1E10f,DropItem:false,BlockState:{Name:"minecraft:command_block"},TileEntityData:{Command:"/setblock ~ ~ ~ minecraft:air",auto:true}}
```

#### 補足
アイテムに`{Item:{tag:{NeverRemain:true}}}`のNBTが付与されているとき、初期化処理時にkillされる。

# Skill
* スキルに使用するエンティティに必ず付与する。
* `skill:tick`に処理を追加する
* ダメージを与えた時に、スキルの処理を実行するためにも必要。`player:trigger/projectile/skill`に処理を追加する。

### 必要なデータ
| 種類 | 名前 | 説明 |
|-|-|-|
| Tags | NativeSkill | `main:task/native`からの呼び出し |

# SkillSnowball
* 飛翔物スキルの演出に使用する雪玉に付与する。  
* 地面に接地したとき、ダメージを与えた時、矢が反射したときに自身がkillされる。

### 必要なデータ
| 種類 | 名前 | 説明 |
|-|-|-|
| Tags | SkillSnowball | `SkillSnowball`タグが付与された雪玉の騎乗元に付与する。 |

# LimitedTrades
* 交易回数が有限の村人に付与する。  
* `DeathLootTableSeed`が0lになったときに自身がkillされる。

### 必要なデータ
| 種類 | 名前 | 説明 |
|-|-|-|
| Entity_NBT | DeathLootTable | 指定するルートテーブルは任意だが、これがないとSeedが消えてしまう。 |
| Entity_NBT | DeathLootTableSeed | Long型。  交易回数を指定する。 |

# SmartMotion
* いろは丸氏のSmartMotionを呼び出すために必要。

### 必要なデータ
| 種類 | 名前 | 説明 |
|-|-|-|
| Tags | NativeSkill | `main:task/native`からの呼び出し |
