## Folder Structure
By default, Immersive Enchanting uses 1 lapis lazuli per enchantment as well as the enchantment cost, reflecting Vanilla behaviour.

If you would like to change this cost, you can do so by adding an extra file `lapis_cost.json` to your data pack.

<pre>
.
└── data/
    └── immersiveenchanting/
        └── enchantment_costs/
            └── lapis_cost.json
</pre>

## lapis_cost.json

```json
{
  "item": "minecraft:lapis_lazuli",
  "amount": 1
}
```

Here you can set the item using the `namespace:identifier` system, and the amount of the item.

If you want to disable this altogether, you can set it to `"minecraft:air"` or set the amount to 0.

Please note:
* At the moment, changing the lapis cost does not change the items that can be shift-clicked. This means your new lapis cost won't shift click into the slot.
* The default GUI texture has a greyed out lapis texture on the lapis slot. If you change the lapis cost, you may want to change this using a resource pack so that players know which item to put in.