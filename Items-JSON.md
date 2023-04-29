The **items.json** file in assets/data contains a list of items that can be found in the game. During the build process, this file gets converted into our custom binary format - items.tfs.

Each item has its own ID, the first item in the JSON has the ID 0, the second item has ID 1, and so on.

Each item has six fields:
* `name`: The name of the item shown in the bag and when the item is received.
* `description`: The description text shown when the item is selected in the bag.
* `effect`: The name of the effect the item has when it is used. X is the `effectParameter` field.
  * `"heal"`: Heals one phone by X percent.
  * `"revive"`: Revives a dead phone and gives it X percent health.
  * `"upgrade"`: Allows the user to upgrade a stat of a phone X times.
  * `"repair"`: Improves one condition of a phone X times.
  * `"combine"`: Combines two phones to create one phone with better condition. X is unused.
  * `"skill"`: Can be used to teach a skill to a phone. X is the skill's ID.
  * For an up-to-date list of effects, see itemEffects in [json2tfs.py](assets/data/json2tfs.py).
* `effectParameter`: A parameter number given to the effect type.
* `sprite`: The name of the sprite used by this item (assets/graphics/items/\_\_\_.png)
* `pocket`: The bag pocket that this item belongs to:
  * `"cards"`: Memory cards
  * `"items"`: Anything that doesn't belong in the other two
  * `"healing"`: Items that recover a phone's health or other stats that were lost during a battle.