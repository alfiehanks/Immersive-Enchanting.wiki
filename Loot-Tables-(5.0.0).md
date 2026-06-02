Immersive Enchanting uses [global loot modifiers](https://docs.neoforged.net/docs/resources/server/loottables/glm/) to inject ancient books into loot tables. This means the loot files do not overwrite or actually change loot tables, they just add ancient books to them after normal loot table generation. You also do not need to touch the loot tables themselves, instead you just need to write loot modifier files.

You can download the default loot table datapack [here](https://drive.google.com/file/d/1fqzYUazmt633JMYcW38atr2EtboIXkIM/view?usp=drive_link) if you would like to see how it works.


# Loot Modifier File

Loot modifiers go in `data/immersiveenchanting/loot_modifiers/<file_name>.json`. `<file_name>` can be anything you like. I find it helpful to have 1 file per loot table, as it makes it easier to edit properties like chance and enchantments, and makes it easier to see what loot tables you have. But you can have multiple in one file.

```json
{
  "type": "immersiveenchanting:ancient_book_loot_modifier", //Type must match this
  "mode": "random_enchantment_from_list", //See below for different modes
  "enchantments": [
    "minecraft:efficiency",
    "minecraft:fortune",
    "minecraft:silk_touch",
    "minecraft:unbreaking"
  ],
  "min_rolls": 1, //Minimum number
  "max_rolls": 1, //Maximum number (will generate a random number of ancient books between min - max)
  "conditions": [
    {

      "condition": "minecraft:any_of",
      "terms": [
        {
          "condition": "minecraft:all_of",
          "terms": [
            {"condition": "neoforge:loot_table_id", "loot_table_id": "minecraft:chests/buried_treasure"}, //ID of loot table
            {"condition": "minecraft:random_chance", "chance": 0.25} //Chance for this loot table
          ]
        },

        //You can put another loot table in the same file if you want to:

        {
          "condition": "minecraft:all_of",
          "terms": [
            {"condition": "neoforge:loot_table_id", "loot_table_id": "minecraft:chests/desert_pyramid"}, //Another ID
            {"condition": "minecraft:random_chance", "chance": 0.4} //Another chance
          ]
        }

      ]
    }
  ]
}
```

## Modes
* `random_enchantment_from_enabled`: Selects a random enchantment from all of the enabled enchantments. Enchantments are enabled/disabled in the `enchantment_costs` of your datapack.
* `random_enchantment_from_list`: Selects a random enchantment from the list of `"enchantments": []` _(the example above uses this)_
* `random_enchantment_from_enabled_except`: Selects a random enchantment from all of the enabled enchantments, except for any of the enchantments in the list of `"enchantments: []"`

# Register your Loot Modifier

After you have made your loot modifier under `data/immersiveenchanting/loot_modifiers/<file_name>.json`, you need to register it under a file at `data/immersiveenchanting/neoforge/loot_modifiers/global_loot_modifiers.json` (On 1.20.1 Forge, it will be `forge` instead of `neoforge`!)

Let's say I have a loot modifier called `data/immersiveenchanting/loot_modifiers/my_example_loot_modifier.json` and another one called `data/immersiveenchanting/loot_modifiers/another_loot_modifier.json`, here's how my json must look:

```json
{
  "replace": false, //You must include this
  "entries": [
    "immersiveenchanting:my_example_loot_modifier",
    "immersiveenchanting:another_loot_modifier"
  ]
}
```
