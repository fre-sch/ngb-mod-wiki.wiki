Mission name appears to be special.

Mission entries starting with `Q01`, `Q02`, `Q03` are sub quests that start/occur on `_occurTimer` or by completing a sub quest having `_next` property.
Start of entry `MAIN` is not directly related to `_occurTimer` or other sub quests `_next`. There are additional dependencies relating to `QXX` sub quests, because removing `QXX` sub quests will result in `MAIN` never starting.


#### `_occurTimer`
FloatProperty

#### `_objectiveType`
EnumProperty

* `MISSION_OBJECTIVE::CONTAINER_COUNT`
* `MISSION_OBJECTIVE::CONTAINER_GOLD`
* `MISSION_OBJECTIVE::DELIVER_PARTS_COUNT`
* `MISSION_OBJECTIVE::DELIVER_PARTS_TARGET`
* `MISSION_OBJECTIVE::NPC_PLAYER_TARGET`
* `MISSION_OBJECTIVE::PLAYER_COUNT`
* `MISSION_OBJECTIVE::THIRDFORCE_ENDLESS`
* `MISSION_OBJECTIVE::THIRDFORCE_ESCAPE`
* `MISSION_OBJECTIVE::THIRDFORCE_TARGET`


#### `_target`
NameProperty

#### `_targetRandom`
ArrayProperty

#### `_count`
IntProperty, objective completion count, eg `MISSION_OBJECTIVE::THIRDFORCE_ENDLESS` with `_count == 15` means destroy 15 enemies to complete.

#### `_limitTimer`
FloatProperty

#### `_questPoint`
IntProperty, completion reward points

#### `_next`
NameProperty, allows chaining sub quests

#### `_spawnPoint`
ArrayProperty

#### `_gimmick`
NameProperty

#### `_limitCount`
IntProperty

#### `_delayTimer`
FloatProperty

#### `_bgmSoundId`
NameProperty
