# Resource Location
Resource locations are unique identitifiers that reference various things within Minecraft (usually registry elements such as items and blocks). They consist of a **namespace** and a **path**, seperated by a colon. For example:  

* `minecraft:stone`
* `othermod:custom_block`

If a namespace is not provided, it will instead become `minecraft`, so **make sure that you include it when referencing modded objects!**

More info [here.](https://minecraft.fandom.com/wiki/Resource_location)

# Item Source
**`action_target`**: The slotted item the player has right clicked  
**`action_using`**: The carried item the player has right clicked with

# Number Provider
Same as [the ones used in vanilla.](https://minecraft.fandom.com/wiki/Loot_table#Number_Providers) Can be an integer or an object with a `type` key.

# Loot Context
Inventory actions provide certain [loot context parameters](https://minecraft.fandom.com/wiki/Loot_table#Loot_context_types) that can be referenced by loot tables, number providers and loot item functions.  
**Make sure your inventory actions don't reference context parameters that aren't supplied, or else they will produce errors!**

| Always given | Sometimes given |
| ------------ | --------------- |
| `origin`: the players block position | `tool`: can be specified in certain conditions/functions |
| `this`: the player |