# Resource Location
Resource locations are unique identitifiers that reference various things within Minecraft (usually registry elements such as items and blocks). They consist of a **namespace** and a **path**, seperated by a colon. For example:  

* `minecraft:stone`
* `othermod:custom_block`

**Note:** If a namespace is not provided, it will instead become `minecraft`, so make sure that you include it when referencing modded objects!

More info [here.](https://minecraft.fandom.com/wiki/Resource_location)

# Item Source
* **`action_target`**: The slotted item the player has right clicked
* **`action_using`**: The carried item the player has right clicked with
* **`player`**: A reference to a slot in the following locations:
  * **`player.inventory.X`**: Player inventory slot number (0-35)
  * **`player.hotbar.X`**: Hotbar slot number (0-8)
  * **`player.armor.X`**: Armor slot name (head, chest, legs, or feet)
  * **`player.weapon.X`**: Either offhand or mainhand

# Number Providers
Same as [the ones used in vanilla](https://minecraft.fandom.com/wiki/Loot_table#Number_Providers), can be a constant value or an object with a `type` key. Floating point numbers are supported, but may be rounded to a whole number depending on the situation. For example:

* A constant value of 2

```jsonc
"amount": 2
// Evaluates to
"amount": {
    "type": "minecraft:constant",
    "value": 2
}
```

* A random number between 2 and 4.5 (inclusive)

```jsonc
"amount": {
    "type": "minecraft:uniform",
    "min": 2,
    "max": 4.5
}
```

# Loot Context
Inventory actions provide certain [loot context parameters](https://minecraft.fandom.com/wiki/Loot_table#Loot_context_types) that can be referenced by loot tables, number providers and loot item functions.  
**Make sure your inventory actions don't reference context parameters that aren't supplied, or else they will produce errors!**

| Always given | May be given |
| ------------ | --------------- |
| `origin`: the players block position | `tool`: an item |
| `this`: the player | `block_state`: a blockstate |

# Block States
Block states define a block in a specific state. They consist of the name of the block and, optionally, an object that maps property names to their values. For example:
```jsonc
{
    "Name": "minecraft:spruce_trapdoor",
    "Properties": {
        "facing": "east",
        "half": "bottom",
        "open": true
    }
}
```

A list of blocks and their associated properties can be found [here.](https://minecraft.fandom.com/wiki/Block_states)

# Item Maps
An item map is a list of key-value pairs of item names. These are useful when making an inventory action that needs to change depending on the input as it prevents the need to create many slightly different action files.

```jsonc
{
    "minecraft:stone": "minecraft:cobblestone",
    "minecraft:deepslate": "minecraft:cobbled_deepslate",
    ...
}
```

For conveniance, there are a few useful **dynamic item maps**. These are registered in-code, and therefore automatically update their contents depending on what mods you have loaded. To use them, just insert their name in place of an item map object.

* `inventoryactions:strippables`: Mapping of log blocks to their stripped counterparts
* `inventoryactions:oxidization_add`: Mapping of oxidizable blocks to their next oxidization states
* `inventoryactions:oxidization_remove`: Mapping of oxidizable blocks to their previous oxidization states
* `inventoryactions:wax_on`: Mapping of waxable, unwaxed blocks to their waxed counterparts
* `inventoryactions:wax_off`: Mapping of waxed blocks to their unwaxed counterparts
