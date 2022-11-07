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