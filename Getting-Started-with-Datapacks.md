It is recommended you have a basic understanding of what a [datapack](https://minecraft.wiki/w/Data_pack) is. 

Immersive enchanting uses datapacks when configuring enchantment costs and where ancient books can spawn.

## Creating a Datapack
You can generate a template datapack in-game with `/immersiveenchanting generateEmptyDatapack`. This is outputted to your worlds 'generated' folder.

##### Datapack Folder Structure
```
<data pack name>/
├── pack.mcmeta
└── data/
    └── ...
```

##### pack.mcmeta
This file is mandatory. `"pack_format"` is different depending on your version:
* Forge 1.20.1: `"pack_format": 15`
* NeoForge 1.21.1: `"pack_format": 48`
```mcmeta
{
  "pack": {
    "description": "This is the description of your data pack",
    "pack_format": 48,
    "min_format": 48,
    "max_format": 48
  }
}
```
Place your created datapack in your world's 'datapacks' folder.

## Testing
You can verify if your datapack is enabled using the command `/datapack list`. You will now be able to configure Immersive Enchanting! You can use the `/reload` command to reload the datapack and any changes you made when testing.
