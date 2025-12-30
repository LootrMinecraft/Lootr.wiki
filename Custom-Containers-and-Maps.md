Lootr works by detected loot tables in eligible blocks. (To read more about how it works, please check the [How Lootr works](https://github.com/LootrMinecraft/Lootr/wiki/How-Lootr-Works) page on this Wiki).

## Caveat for all versions (and mod loaders) 1.21.9 and earlier

The location of custom chests **is extremely important**. If you place it within spawn chunks, be aware that [spawn protection](https://minecraft.wiki/w/Spawn_protection) may prevent non-operators from opening the container.

In recent versions for 1.21.1 (`100` and later), Lootr contains a configurable (default true) option that allows players to interact with Lootr containers, bypassing spawn protection. Please note that this feature is new and hasn't been ported beyond 1.21.1.

# Custom Containers

If you wish to create a "spawn" chest, for example, and you do not wish to spend the time to create a data pack with a custom loot table, you can use the simpler method with the `/lootr custom` (in 1.21.1, `100` and later, this is now `/lootr custom-chest`) command.

To use this method, ensure you have the correct permissions, spawn an eligible block (currently `minecraft:barrel` and `minecraft:chest`) and place the specific items you want to be generated for your players inside it.

Then, stand on the container and execute `/lootr custom` (or `/lootr custom-chest`). This will convert it into a `lootr:lootr_inventory`.

Inventories function exactly the same as other Lootr containers: each player who opens the container will have loot specifically generated for them.

However, unlike other Lootr containers, this loot will not be based off a loot table, but **be a copy of all of the items originally placed in the container before the `/lootr custom` (or `/lootr custom-chest`) command was executed**.

# Custom Containers in an Area

The `/lootr convert` (in 1.21.1, `100` and later, this is now `/lootr custom-area`) accepts <from> and <to> positions similar to the `/fill` command. It will attempt to convert all eligible containers found in that area into `lootr:lootr_inventory`s as per the `/lootr custom` (or `/lootr custom-chest`) command.

# Custom Maps

Some custom maps may add "loot chests" with specifically selected items in them, rather than using loot tables. In 1.21.1 `100` and later, there is a `/lootr custom-map <level>` command.

This command slowly converts all containers in the specified dimension which are a) not empty, and b) do not have a loot table associated with them and c) eligible to be converted as per `/lootr custom` (or `/lootr custom-chest`) into `lootr:lootr_inventory`s.

This force-loads all generated chunks within that dimension. 

