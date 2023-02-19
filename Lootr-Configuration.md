Forge
-----

Common Configuration
====================

**Please note that structure blacklists are not functional outside of 1.16.5 due to tagging and holder changes.**

Values specified `in variable definition` are defaults.

`skip_unloaded = true` - Skip unloaded block entities that are eligible for conversion, set to false to potentially resolve issues with containers that aren't being converted [default: true]

`convert_wooden_chests = true` - Whether or not the entire forge:chests/wooden tag should be added to the conversion list for structures (if they are backed by RandomizableContainerBlockEntity) [default: true]

`decay_loot_tables = []` - List of loot tables which will decay (default blank, meaning no chests decay, in the format of ["modid:loot_table", "othermodid:other_loot_table"])

`additional_chests = []` - A list of additional chests that should be converted (in the format of ["modid:name", "modid:other_name"], must be a tile entity instance of RandomizableContainerBlockEntity)

`decay_modids = []` - List of mod IDs whose loot tables will decay (default blank, meaning no chests decay, in the format ["modid", "othermodid"])

`loot_modid_blacklist = []` - List of modids whose loot tables shouldn't be converted (in the format of ["modid", "other_modid"])

`additional_trapped_chests = []` - A list of additional trapped chests that should be converted (in the format of ["modid:name", "modid:other_name"], must be a tile entity instance of RandomizableContainerBlockEntity)

`dimension_whitelist = []` - List of dimensions (to the exclusion of all others) that loot chest should be replaced in (default: blank, allowing all dimensions, e.g., ["minecraft:overworld", "minecraft:the_end"])

`decay_dimensions = []` - List of dimensions where loot chests should automatically decay (default: blank, e.g., ["minecraft:the_nether", "minecraft:the_end"])

`convert_trapped_chests = true` - Whether or not the entire forge:chests/trapped tag should be added to the conversion list for structures (if they are backed by RandomizableContainerBlockEntity

`report_unresolved_tables = false` - Lootr will automatically log all unresolved tables (i.e., for containers that have a loot table associated with them but, for whatever reason, the lookup for this table returns empty). setting this option to true additionally informs players when they open containers.

`loot_table_blacklist = []` - List of loot tables which shouldn't be converted (in the format of ["modid:loot_table", "othermodid:other_loot_table"])

`refresh_dimensions = []` List of dimensions where loot chests should automatically refresh (default: blank, e.g., ["minecraft:overworld", "othermod:otherdimension"])

`refresh_modids = []` -  List of mod IDs whose loot tables will refresh (default blank, meaning no chests refresh, in the format of ["modid", "othermodid"])

`randomise_seed = true` - Determine whether or not loot generated is the same for all players using the provided seed, or randomised per player [default:true]

`maximum_age = 3600` - the maximum age for containers; entries above this age will be discarded [default: 180 * 20, 3 minutes]
#Range: > 0

`convert_quark = true` - Whether or not quark chests used in world generation for loot purposes should be replaced with Lootr chests

`decay_value = 6000` - How long (in ticks) a decaying loot containers should take to decay (default 5 minutes = 5 * 60 * 20): Range: > 0

`refresh_loot_tables = []` - List of loot tables which will refresh (default blank, meaning no chests refresh, in the format of ["modid:loot_table", "othermodid:loot_table"])

`refresh_all = false` - Overriding refresh_loot_tables, refresh_modids and refresh_dimensions: all chests will refresh after being opened for the first time

`decay_all = false` - Overriding decay_loot_tables, decay_modids and decay_dimensions: all chests will decay after being opened for the first time

`blast_resistant = false` -  Lootr chests cannot be destroyed by explosions

`dimension_blacklist = []` - List of dimensions that loot chests should not be replaced in (default: blank, allowing all dimensions, format e.g., ["minecraft:overworld", "minecraft:the_end"])

`disable_break = false` - Prevent the destruction of Lootr chests except while sneaking in creative mode (this prevents players from breaking chests outside of creative)

`convert_mineshafts = true` - Whether or not mineshaft chest minecarts should be converted to standard loot chests

`power_comparators = true` - When true, comparators on Lootr containers will give an output of 1; when false, they will give an output of 0. This is important for trap-based structures.

`refresh_value = 24000` - How long (in ticks) a refreshing loot containers should take to refresh their contents (default 20 minutes = 20 * 60 * 20) Range: > 0

Client Configuration
====================

`vanilla_textures = false` - Set to true to use vanilla textures instead of Lootr special textures. Note: this will prevent previously opened chests from rendering differently
