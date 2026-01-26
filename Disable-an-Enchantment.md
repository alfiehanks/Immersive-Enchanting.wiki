Disabling an enchantment will **prevent ancient books from spawning with the enchantment** and it **will not appear in the enchantment table**.

_Technical note: All enchantments in the enchantment registry are automatically added to the list of enabled enchantments by default. This means mods or other datapacks that 'disable' enchantments may not work correctly. For example, 'Dungeons and Taverns Enchant Disabler' will not work. If you want to disable an enchantment, use the method on this page._

Take a look at [modifying enchantment costs](https://github.com/alfiehanks/Immersive-Enchanting/wiki/Modifying-Enchantment-Costs) first, as the concept is exactly the same.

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

First, you need to navigate to the correct enchantment cost json file.

## Enchantment Cost Json
``` json
{}
```

Simply put `{}` inside the enchantment cost json file, and this will disable the enchantment. It must only contain `{}`. If it contains any other characters, it will not disable the enchantment correctly.