Here are some common questions along with the answers.

**Note**: This guide uses the term **Container**. This refers to all uniquely textured Lootr alternatives for Chests, Trapped Chests, Barrels, Minecarts-with-Chests and Shulker Boxes.

## How does Lootr work? What is instanced loot?

Every player who opens a Lootr container for the first time is guaranteed their own unique loot, generated from the loot table associated with the container, regardless of whether the container has been opened by another player.

This is "instanced" in the same way as an ender chest: the contents of each Lootr container are accessible only to **you**.

**Example**: If you are on a multiplayer server and you and a friend enter a village, you may both open the same chest but you will both see different contents. 

**Example**: If someone has looted a chest before you and dumped their "trash" in it, you **will still get your own unique loot**. Indeed, you will not be able to see another person's trash.

## Can I break a Lootr container?

Yes, **but it is not recommended**.

Unless you have a specific need to remove the container, breaking it will merely prevent others from having a chance to get loot from it.

Servers can be configured to prevent containers from being broken at all (except by people in creative mode). 

## Can I use Lootr containers for storage?

Yes, **but it is not recommended**. 

Anyone can break a Lootr container with enough effort (unless the server is configured otherwise). Once broken, **the contents of the container will be destroyed**, including any items you or others may have stored in them.

Additionally, some Lootr chests

## Is Lootr available for ... [1.12.2, 1.14.4, 1.15.2]

No version of Lootr exists for 1.12.2.

Lootr was created on 1.14.4 and ported to 1.15.2. However, due to how badly it functioned on both of these versions, they have been archived from CurseForge.

If you are still desperate, you can compile them yourself based off of the branches. They are not offered for download due to:

a) The 1.14.4 version replaced **all** chest block entities and may have had unwanted side-effects.
b) The 1.15.2 version **regularly** caused crashes during world generation.

## Does Lootr work with datapacks? Does Lootr work with mods?

Yes, but there are a few specific exceptions.

Lootr generates loot for containers using **the exact same code as vanilla**. This means that mods which inject to loot tables, Forge global modifiers or datapacks that modify loot tables should all be respected.

Loot containers are replaced automatically whenever it is suitable: whether the container is blacklisted (either by loot table, location, structure, etc), whenever the container block type has a specified replacement, and whenever the container has a specified loot table. 

**Exception**: Some mods do not use loot tables, but instead manually create containers and fill them with items. *Indeed, the vanilla Woodland Mansion does this with the 'axe near tree' chest.*

**Exception**: Some mods and datapack loot tables specifically look at the **block type** of the container being opened. If they are specifically looking for `minecraft:chest`, the logic will fail and the additional items may not be added.

## Does Lootr change loot tables?

No. **Lootr fills containers in a manner identical to vanilla**. There is no modification or manipulation of tables.

Likewise, Lootr doesn't have any functionality to allow you to modify loot.

## Does Lootr work with Luck?

Yes, all player stats and contexts are properly passed through when filling containers from a loot table.

**Note**: Most loot tables are not configured to function with luck. Indeed, of the vanilla loot tables, **only the fishing loot tables function in this manner**.

## Can I disable the unique textures?

Yes.

The configuration for this is found in `lootr-client.toml` in the `config` directory in your Minecraft or modpack folder.

## Can I use Lootr as a plug-in? Can I install Lootr only on my server?

No.

Amongst other things, Lootr registers new blocks and block entities, as well as network packets. It is not designed to function as a server-side only mod.

## Can I use Lootr with [Bukkit, CraftBukkit, Mohist, Sponge, etc]?

Maybe.

Lootr requires the Forge mod loader. However, it has known incompatibilities with `CraftBukkit`, but this is not something that Lootr can fix.