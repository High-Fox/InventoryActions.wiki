Functions are also defined inside an array within an inventory action file. They all require a `type` key which contains the name of the function. As of now, all conditions are registered within the `inventoryactions` namespace, so make sure to include it in the name.

```jsonc
"functions": [
    {
        "type": "inventoryactions:...",
        ...
    }
]
```

***

# Conditional
Executes a function only if certain conditions are met

```jsonc
{
    "type": "inventoryactions:conditional",
    "function": {
        ...
    },
    "conditions": [ ... ]
}
```

* **`function`**: The function to run if all conditions pass
* **`conditions`**: An array of conditions

# Alternatives
Executes the **first** group of functions which pass all their associated conditions

```jsonc
{
    "type": "inventoryactions:alternatives",
    "entries": [
        {
            "conditions": [ ... ],
            "functions": [ ... ]
        },
        ...
    ]
}
```

* **`entries`**: An array of entry objects:
    * **`conditions`**: Array of conditions that must pass
    * **`functions`**: An array of functions that will run if this entry passes

# Apply Modifiers
Applies [item functions](https://minecraft.fandom.com/wiki/Item_modifier#Item_function_JSON_format) to an item.

```jsonc
{
    "type": "inventoryactions:apply_modifiers",
    "source": ...,
    "functions": [ ... ],
    
    "tool": ...,
    "block_state": {
        ...
    }
}
```

* **`source`**: An [[item source|Recurring Objects#item-source]] to apply the functions to
* **`functions`**: An array of item functions
* **`tool`**: **(Optional)**: Either an [[item source|Recurring Objects#item-source]] or [[item provider|Item Providers]] to be used as the `tool` loot context parameter
* **`block_state`**: **(Optional)**: A [[block state|Recurring Objects#block-states]] to be used as the `block_state` loot context parameter

**Note:** Make sure you don't use item functions that reference paramaters not given. More info [[here|Recurring Objects#loot-context]]

# Damage Item
Damages (and potentially breaks) an item.

```jsonc
{
    "type": "inventoryactions:damage_item",
    "source": ...,
    "amount": ...
}
```

* **`source`**: An [[item source|Recurring Objects#item-source]] to damage
* **`amount`**: **(Optional)**: A [[number provider|Recurring Objects#number-providers]]. Defaults to 1

# Shrink Item
Decrements an item's count. (Can also be used to increase an item's count)

```jsonc
{
    "type": "inventoryactions:shrink_item",
    "source": ...,
    "amount": ...
}
```

* **`source`**: An [[item source|Recurring Objects#item-source]] to shrink
* **`amount`**: **(Optional)**: A [[number provider|Recurring Objects#number-providers]]. A negative number will increase the count. Defaults to 1

# Give Items
Gives items to a player (or drops them if their inventory is full).

```jsonc
{
    "type": "inventoryactions:give_items",
    "items": [ ... ]
}
```

* **`items`**: An array of [[item providers|Item Providers]]

# Craft Item
Simulates the crafting of a recipe with the specified ingredients

```jsonc
{
    "type": "inventoryactions:crafting",
    "pattern": [
        "...",
        "...",
        "..."
    ],
    "key": {
        ...
    }
}
```

* **`pattern`**: An array of up to 3 strings that represent the rows of a crafting table. Each string can contain up to 3 keys that act as placeholders for items
* **`key`**: An object that maps the keys used in the pattern with either an item name or an [[item source|Recurring Objects#item-source]]  

**More info [here.](https://minecraft.fandom.com/wiki/Recipe#crafting_shaped)**

# Give XP
Grants experience points/levels to the player

```jsonc
{
    "type": "inventoryactions:give_xp",
    "amount": ...,
    "add_levels": false
}
```

* **`amount`**: A [[number provider|Recurring Objects#number-providers]]. A negative number will reduce the player's experience
* **`add_levels`**: **(Optional)**: If true, grants the player experience levels instead of experience points. Defaults to false

# Play Sound
Plays a sound at the player's position

```jsonc
{
    "type": "inventoryactions:play_sound",
    "sound": ...,
    "category": ...,
    "volume": ...,
    "pitch": ...
}
```

* **`sound`**: The name of a [sound event](https://minecraft.fandom.com/wiki/Sounds.json#Sound_events)
* **`category`**: **(Optional)**: The category the sound should be played under and how players' sound options affect what volume they hear it at. Valid values are `master`, `music`, `record`, `weather`, `block`, `hostile`, `neutral`, `player` (default), `ambient`, and `voice`
* **`volume`**: **(Optional)** A positive floating point number. A value greater than 1.0 won't increase the loudness any further, but will increase how far away the sound can be heard from. Defaults to 1.0
* **`pitch`**: **(Optional)**: A positive floating point number. A value less than 0.5 equates to 0.5, and a value greater than 2.0 equates to 2.0. Defaults to 1.0