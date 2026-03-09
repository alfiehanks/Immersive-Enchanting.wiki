_Datapacks have changed in 4.0.0, please use this guide if on 4.0.0._
**Old datapacks are compatible, however, if you have disabled any enchantments, these will no longer work. Please use the `enabled` property in your json (read on for more information)**

# Modifying Enchantment Costs

Immersive Enchanting uses data packs to modify enchantment costs. It is recommended that you have a basic understanding of how data packs work. You can find more information on [creating data packs](https://minecraft.fandom.com/wiki/Tutorials/Creating_a_data_pack) here.

***

## Folder Structure

<pre>
.
└── data/
    └── immersiveenchanting/
        └── enchantment_costs/
            └── minecraft/
                ├── efficiency.json
                └── ...
</pre>

Enchantment costs are read from `data/immersiveenchanting/enchantment_costs/minecraft`. Inside this directory, enchantment costs are stored in .json format.

The data pack system uses the `namespace:identifier` system. It is important that your file names match this, or the files will not be read correctly. For example, `minecraft:efficiency` must be stored as `minecraft/efficiency.json`.

You can get the `namespace:identifier` for any enchantment in-game using the `/enchant` command, as a list of all available enchantments is displayed.

This also works for enchantments added by other mods. This is an example of a mod called 'more_enchantments' that adds an enchantment called 'reckoning'.

<pre>
.
└── data/
    └── immersiveenchanting/
        └── enchantment_costs/
            └── more_enchantments/
                ├── reckoning.json
                └── ... 
</pre>

## Enchantment Cost Json

``` json
{
  "enabled": true,
  "levels": {
    "1": {
      "item": "minecraft:bedrock",
      "amount": 1
    },
    "2": {
      "item": "minecraft:end_portal_frame",
      "amount": 5,
      "xp_levels": 10
    },
    "3": {
      "item": "#minecraft:planks",
      "amount": 1
    },
    "4": {
      "any_of": [
        {
          "item": "minecraft:book",
          "amount": 1
        },
        {
          "item": "minecraft:bone",
          "amount": 1,
          "xp_levels": 1
        }
      ]
    },
    "5": {
      "item": "minecraft:command_block",
      "amount": 1
    },
    "6": {
      "item": "minecraft:bedrock",
      "amount": 2
    }
  }
}
```

This is an example of an enchantment cost json file. Each number is a level of enchantment - if we named this file `efficiency.json` then Efficiency III would cost 1 reinforced deepslate.

You can add as many levels as you like. 10 levels in the cost file means players could get Efficiency X. You aren't limited to the default maximum level from vanilla.

The `"item"` field also follows the `namespace:identifier` system, and you can add items and blocks from any other mod.

## Json Properties
`enabled`: boolean - if false, the enchantment will not show in the enchanting table and will not spawn on ancient books.

`item`: "namespace:id" or "#namespace:id" - accepts items and item tags. If an item tag is used, any of the items in that tag are valid.

`amount`: int - amount of the item that is needed.

`xp_levels`: int - optional xp cost

`any_of`: list - any of the items in this list will be accepted.

```json
"any_of": [
        {
          "item": "minecraft:book",
          "amount": 1
        },
        {
          "item": "minecraft:bone",
          "amount": 1,
          "xp_levels": 1
        }
      ]
```

## Lapis Cost

Lapis cost was previously defined in `lapis_cost.json`, this now uses the item tag `#neoforge:enchanting_fuels` which you can override to add as many fuels as you like.

## Transmute and Replicate Cost

Transmute and replicate use the same cost format as regular enchantment costs. They are at the file paths `enchantment_costs/immersiveenchanting/replicate.json` and `enchantment_costs/immersiveenchanting/transmute.json`
