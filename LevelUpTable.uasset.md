Controls in-mission leveling. Defines cumulative levels. Part skills are unlocked _randomly_ on level up.

Path `NewGundamBreaker/Content/Data/Game/LevelUpTable.uasset`


#### `_requireExp`
IntProperty, cumulative total EXP required to unlock level. Must be integer multiples of container exp. Setting to `0` won't level up, and not unlock any skills. Setting all levels `_requireExp` to same value will also not level up multiple times, and also not unlock any skills but one.


#### `_hpCorrect`
FloatProperty


#### `_attackCorrect`
FloatProperty


#### `_defenceCorrect`
FloatProperty


#### `_headAgilityCorrect`
FloatProperty


#### `_bodyThrusterCapacityCorrect`
FloatProperty


#### `_backpackBoostSpeedUpCorrect`
FloatProperty


#### `_legMoveSpeedUpCorrect`
FloatProperty


#### `_guardCorrect`
FloatProperty


#### `_exAttackCorrect`
FloatProperty