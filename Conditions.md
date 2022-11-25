Conditions are defined inside an array within an inventory action file. They all require a `type` key which contains the name of the condition. As of now, all conditions are registered within the `inventoryactions` namespace, so make sure to include it in the name.
```jsonc
"conditions": [
    {
        "type": "inventoryactions:...",
        ...
    }
]
```
**Note:** Inventory actions must have at least 1 condition.

***

# Item Condition
Checks if an item is included in a given list or that it's name matches a given pattern.

```jsonc
{
    "type": "inventoryactions:item",
    "source": ...
    "items": [ ... ],
    "namespace": ...,
    "path": ...
}
```

* **`source`**: An [[item source|Recurring Objects#item-source]] to test against
* **`items`**: **(Optional)**: Array of valid item names
* **`namespace`**: **(Optional)**: A [regular expression](https://en.wikipedia.org/wiki/Regular_expression) tested against the **namespace** of the item's resource location
* **`path`**: **(Optional)**: A [regular expression](https://en.wikipedia.org/wiki/Regular_expression) tested against the **path** of the item's resource location

# Tag Condition
Checks if an item is contained in a tag.
```jsonc
{
    "type": "inventoryactions:item_tag",
    "source": ...,
    "tags": [ ... ]
}
```
* **`source`**: An [[item source|Recurring Objects#item-source]] to test against
* **`tags`**: Array of item tag names

# Tool Condition
Checks that an item is a certain tool type

```jsonc
{
    "type": "inventoryactions:tool",
    "source": ...,
    "tool": ...
}
```

* **`source`**: An [[item source|Recurring Objects#item-source]] to test against
* **`tool`**: The type of tool, one of `sword`, `shield`, `pickaxe`, `axe`, `shovel`, `hoe` or `shears`

# Item Tier Condition
Checks an item's [tool tier](https://minecraft.fandom.com/wiki/Tiers#Tiers)

```jsonc
{
    "type": "inventoryactions:item_tier",
    "source": ...,
    
    "tier": ...,
    // OR
    "tier": {
        "minimum": ...,
        "maximum": ...
    }
}
```

* **`source`**: An [[item source|Recurring Objects#item-source]] to test against
* **`tier`**: Either the name of a tier that must match exactly, or an object with names of a minimum and maximum tier

# Player Condition
Check certain information about the player

```jsonc
{
    "type": "inventoryactions:player",
    "dimension": ...,
    "gamemode": ...,
    "nbt": {
        ...
    },
    
    "experience_level": ...,
    // OR
    "experience_level": {
        "minimum": ...,
        "maximum": ...
    }
}
```

* **`dimension`**: **(Optional)**: The name of a dimension the player must be in
* **`gamemode`**: **(Optional)**: The gamemode the player must be in (survival, adventure, creative, or spectator)
* **`nbt`**: **(Optional)**: Nbt data to test against the player's
  * You can test whether a number is within a range with `">2"` (inclusive greater than), `"<2"` (inclusive less than) and `"2...5"` (inclusive range)
* **`experience_level`**: **(Optional)**: How many experience levels the player must have. Either a constant value or an object with the minimum and maximum values

# Item NBT Condition
Checks an item's [NBT tag](https://minecraft.fandom.com/wiki/NBT_format)

```jsonc
{
    "type": "inventoryactions:nbt",
    "source": ...,
    "nbt": {
        ...
    }
}
```

* **`source`**: An [[item source|Recurring Objects#item-source]] to test against
* **`nbt`**: An object containing the nbt data the item must contain
  * You can test whether a number is within a range with `">2"` (inclusive greater than), `"<2"` (inclusive less than) and `"2...5"` (inclusive range)

# Item Map Condition
Checks whether an item is contained within an [[item map|Recurring Objects#item-maps]].

```jsonc
{
    "type": "inventoryactions:item_map",
    "source": ...,
    "item_map": {
        ...
    },
    "check_values": false
}
```

* **`source`**: An [[item source|Recurring Objects#item-source]] to test against
* **`item_map`**: An item map object or reference
* **`check_values`**: **(Optional)** Whether or not to check the item map's values instead of it's keys. Defaults to false

# Invert Condition
Inverts a condition, requiring that it **doesn't pass**.

```jsonc
{
    "type": "inventoryactions:invert",
    "condition": {
        ...
    }
}
```

* **`condition`**: Condition to invert

# And Condition
Groups multiple conditions and checks that **all of them** pass (this is the behaviour of the root conditions array).

```jsonc
{
    "type": "inventoryactions:and",
    "conditions": [ ... ]
}
```

* **`conditions`**: Array of conditions

# Or Condition
Groups multiple conditions, of which **only one needs to pass**.

```jsonc
{
    "type": "inventoryactions:or",
    "conditions": [ ... ]
}
```

* **`conditions`**: Array of conditions
