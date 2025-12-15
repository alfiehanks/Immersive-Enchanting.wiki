# Modifying Enchantment Costs

Immersive Enchanting uses data packs to modify enchantment costs. It is recommended that you have a basic understanding of how data packs work. You can find more information on [creating data packs](https://minecraft.fandom.com/wiki/Tutorials/Creating_a_data_pack) here.

If you're like me and you'd rather just get stuck in and edit a template, here is a data pack that contains all the default enchantment costs for all the vanilla recipes:

* [Enchantment Cost Data Pack 1.20.1.zip](https://github.com/user-attachments/files/24177134/Enchantment.Cost.Data.Pack.1.20.1.zip)
* [Enchantment Cost Data Pack 1.21.1.zip](https://github.com/user-attachments/files/24177095/Enchantment.Cost.Data.Pack.zip).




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
  "levels": {
    "1": {
      "item": "minecraft:bedrock",
      "amount": 1
    },
    "2": {
      "item": "minecraft:end_portal_frame",
      "amount": 5
    },
    "3": {
      "item": "minecraft:reinforced_deepslate",
      "amount": 1
    },
    "4": {
      "item": "minecraft:barrier",
      "amount": 3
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



