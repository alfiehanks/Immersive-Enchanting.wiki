Immersive Enchanting uses [global loot modifiers](https://docs.neoforged.net/docs/1.21.1/resources/server/loottables/glm) to spawn ancient books with random enchantments.

This guide will vary slightly depending on your version. This guide is written for NeoForge 1.21.1.

For Forge 1.20.1 users: all references to **`"neoforge"`** **replace** with **`"forge"`**.

## Create a Loot Modifier

This will add an ancient book to loot table(s) with a random *([enabled](https://github.com/alfiehanks/Immersive-Enchanting/wiki/Modifying-Enchantment-Costs#json-properties))* enchantment

In your datapack, ([see here if you have not set one up yet](https://github.com/alfiehanks/Immersive-Enchanting/wiki/Getting-Started-with-Datapacks)), you will need the following folder structure

```
<datapack name>/
├── data/
│   ├── neoforge/
│   │   └── loot_modifiers/
│   │       └── global_loot_modifiers.json
│   └── immersiveenchanting/
│       └── loot_modifiers/
│           └── <loot_modifier_name>.json
```

`<loot_modifier_name>` can be whatever you like - in this example it will be called `my_loot_modifier`. This file is where you will define which loot tables you want ancient books to spawn in.

##### my_loot_modifier.json
```json
{
  "type": "immersiveenchanting:ancient_book_loot_modifier",
  "conditions": [
    {
      "condition": "any_of",
      "terms": [
        { "condition": "neoforge:loot_table_id", "loot_table_id": "minecraft:chests/abandoned_mineshaft" },
        { "condition": "neoforge:loot_table_id", "loot_table_id": "minecraft:chests/ancient_city" }
      ]
    }
  ],
  "count": 1,
  "item": "immersiveenchanting:ancient_book",
  "chance": 0.5
}
```
* `"type"` must be `"immersiveenchanting:ancient_book_loot_modifier"`.
* `"loot_table_id"` - the in-game ID for the loot table you want to add to, i.e `"minecraft:chests/abandoned_mineshaft"`.
* `"count"` - how many ancient books are spawned each time (recommended to keep at 1).
* `"chance"` - how it is for this loot modifier to trigger.

##### global_loot_modifier.json
After you have finished setting up your loot modifier, you need to add it to `neoforge/loot_modifiers/global_loot_modifiers.json`
```json
{
  "replace": false,
  "entries": [
    "immersiveenchanting:my_loot_modifier",
  ]
}
```

## Add a Specific Enchantment to a Loot Table

You may want to add an ancient book with a specific enchantment to a loot table, for example, only fire based enchantments in Nether fortresses.

To do this, you can edit [vanilla loot tables](https://minecraft.wiki/w/Loot_table).

You need to set the `stored_enchantments` data component (or NBT if on Forge 1.20.1) of the ancient book. This is an example of how to do that in a loot table:

```json
"type": "minecraft:item",
"functions": [
    {
      "function": "minecraft:set_components",
      "components": {
        "minecraft:stored_enchantments": {
          "levels": {
            "minecraft:swift_sneak": 1
          }
        }
      }
    }
    ],
    "name": "immersiveenchanting:ancient_book",
    "weight": 3
```

Note that the `level` of enchantment does not matter, as ancient books cannot have a level.