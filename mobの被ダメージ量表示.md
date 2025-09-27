![2023-01-03_22 56 37](https://user-images.githubusercontent.com/62683212/210371707-35127b53-06fc-4f91-a251-a80cc24330a7.png)

Mob が受けたダメージを数値で表示する。  
属性ダメージと Mob の属性耐性の関係で回復する場合にも回復した数値を表示する。

表示されるタイミングは、

- Hit ダメージを受けた時(※Hit ダメージ：非持続ダメージで、殴り・矢・ポーションによるダメージもこれに該当)
- ワールド同期で 10tick に 1 回(持続ダメージはスコアに蓄積してこの時表示される)
- 死んだとき

の 3 種類になる。

---

コマンドによって、Mob -> Mob へのダメージ/回復があるときに、この表示を使いたい場合は、  
`00000000-0000-0000-0000-000000000000 StoredDamage`に表示量を指定し、`execute at <実行位置> as 0-0-0-0-0 run function enemy:damage/show/show`を実行する。

> Call スキルの`"Heal"`に実装されているダメージ量表示例

```
#ダメージ表示
scoreboard players operation @s StoredDamage += @s[scores={Damage=-2147483648..}] Damage
scoreboard players operation 00000000-0000-0000-0000-000000000000 StoredDamage = @s StoredDamage
execute if entity @a[distance=..16] anchored eyes positioned ^ ^ ^ as 0-0-0-0-0 run function enemy:damage/show/show
scoreboard players reset @s StoredDamage
```

#
