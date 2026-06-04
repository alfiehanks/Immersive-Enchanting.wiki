Once you have setup your datapack [(see here)](https://github.com/alfiehanks/Immersive-Enchanting/wiki/Getting-Started-with-Datapacks) you can now get started with modifying enchantment costs.

## JSON Format

All costs follow the same JSON format. Below is an example cost file


### efficiency.json
```json
{
  "levels": {
    "1": [{"item_cost": {"item": "minecraft:cake", "count": 1}}],
    "2": [{"item_cost": {"item": "minecraft:redstone_block", "count": 1}}],
    "3": [{"item_cost": {"item": "minecraft:glistering_melon_slice", "count": 1}}],
    "4": [{"item_cost": {"item": "minecraft:rabbit_foot", "count": 1}}],
    "5": [{"item_cost": {"item": "minecraft:dragon_breath", "count": 1}}]
  }
}
```


### example_cost.json

```json
{
  "enabled": true,
  "levels": {
    "1": [
      {
        "item_cost": {
          "item": "minecraft:diamond", //Single item cost
          "count": 2
        }
      }
    ],
    "2": [
      {
        "item_cost": {
          "items": ["minecraft:diamond", "minecraft:emerald"], //Multiple item cost
          "count": 3
        }
      }
    ],
    "3": [
      {
        "item_cost": {
          "tag": "c:gems", //An item tag
          "count": 4
        },
        "xp_levels": 5 //Xp levels
      }
    ],
    "4": [
      {
        "item_cost": {
          "item": "minecraft:potion",
          "count": 1,
          "components": { //Data components!
            "minecraft:potion_contents": {
              "potion": "minecraft:strength"
            }
          }
        }
      }
    ]
  }
}

```

### Json Properties
`"enabled"` - if `false`, the enchantment will **not** appear in the enchanting table GUI and ancient books can **not** spawn with this enchantment on them. (This property is not mandatory - all costs are treated as enabled unless specified as false).

>! Mending is disabled by default! If you want to re-enable mending, you should edit the cost at `./enchantment_costs/minecraft/mending.json` and set `"enabled"` to true.


`"levels"` - a list of levels i.e `"1"`, `"2"`, `"3"`. For example, costs in level `"2"` define level 2 of the enchantment, i.e Efficiency II. The amount of levels determines the max enchantment level. You can have more than the default maximum, for example `"6"` will allow Efficiency VI to be obtained in the enchanting table.

`"item"` - an item's in-game ID, such as `"minecraft:cake"`

`"items"` - a list of items

`"tag"` - an [item tag](https://minecraft.wiki/w/Tag_(Java_Edition)) such as `"minecraft:planks"` or `"c:gems"`

`"count"` - the amount of the item/item tag that is required.

`"xp_levels"` - optional field for the number of XP levels required.

`"components" | "nbt"` - optional field for data components/NBT 

## Enchantment Costs
```
<datapack name>
└── data/
    └── immersiveenchanting/
        └── enchantment_costs/
            └── minecraft/
                ├── efficiency.json
                └── ...
```
Costs are read from the directory at `data/immersiveenchanting/enchantment_costs/<namespace>/<enchantment name>`. For example, the aqua affinity enchantment is read from `./enchantment_costs/minecraft/aqua_affinity.json`. This format allows enchantments from other mods to have costs too. For example, a mod with the namespace `moreenchantments` that has an enchantment called `vein_mining` would be read from `./enchantment_costs/moreenchantments/vein_mining.json`

To edit the enchantment cost for efficiency, for example, create/edit the file at `./enchantment_costs/minecraft/efficiency.json` using the JSON format from above.

## Transmute and Replicate Costs
Immersive Enchanting has a feature called transmuting and replicating. Transmuting will convert an ancient book into a different type of enchantment. Replicating will make an exact copy of an ancient book.

```
<datapack name>
└── data/
    └── immersiveenchanting/
        └── enchantment_costs/
            └── immersiveenchanting/
                ├── replicate.json
                ├── transmute.json
                └── ...
```

These can be edited with the same JSON format as above.

## Valid Enchanting Fuels
In vanilla, lapis lazuli is the only valid enchanting fuel. You may want different fuels or different amounts of fuels per level.

```
<datapack name>
└── data/
    └── immersiveenchanting/
        └── enchantment_costs/
            └── immersiveenchanting/
                ├── enchanting_fuels.json
                └── ...
```

These can be edited with the same JSON format as above.

Valid enchanting fuels are applied across **all enchantments**

For example, level `"3"` in this file will make every level 3 enchantment (i.e Efficiency III, Unbreaking III) use this level `"3"` enchanting fuel cost.