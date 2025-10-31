Lootr works by detected loot tables in eligible blocks. (To read more about how it works, please check the [How Lootr works](https://github.com/LootrMinecraft/Lootr/wiki/How-Lootr-Works) page on this Wiki).

# Custom Containers

If you wish to create a "spawn" chest, for example, and you do not wish to spend the time to create a data pack with a custom loot table, you can use the simpler method with the `/lootr custom` command.

To use this method, ensure you have the correct permissions, spawn an eligible block (currently `minecraft:barrel` and `minecraft:chest`) and place the specific items you want to be generated for your players inside it.

Then, stand on the container and execute `/lootr custom`. This will convert it into a `lootr:lootr_inventory`.

Inventories function exactly the same as other Lootr containers: each player who opens the container will have loot specifically generated for them.

However, unlike other Lootr containers, this loot will not be based off a loot table, but **be a copy of all of the items originally placed in the container before the `/lootr custom` command was executed**.

## Caveat for 1.21.9 and earlier

The location of custom chests **is extremely important**. If you place it within spawn chunks, be aware that [spawn protection](https://minecraft.wiki/w/Spawn_protection) may prevent non-operators from opening the container.

# Maps

Some custom maps may add "loot chests" with specifically selected items in them, rather than 