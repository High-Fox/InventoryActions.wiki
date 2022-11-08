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

# Apply Modifiers
Applies [item functions](https://minecraft.fandom.com/wiki/Item_modifier#Item_function_JSON_format) to an item.

```jsonc
{
    "type": "inventoryactions:apply_modifiers",
    "source": ...,
    "functions": [ ... ],
    "tool": ...
}
```

* **`source`**: An [[item source|Recurring Objects.md#item-source]] to apply the functions to
* **`functions`**: An array of item functions
* **`tool`**: **(Optional)**: Either an [[item source|Recurring Objects.md#item-source]] or item provider (ITEM PROVIDERS LINK) to be used as the `tool` loot context parameter  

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

* **`source`**: An [[item source|Recurring Objects.md#item-source]] to damage
* **`amount`**: A [[number provider|Recurring Objects#number-providers]]

# Shrink Item
Decrements an item's count. (Can also be used to increase an item's count)

```jsonc
{
    "type": "inventoryactions:shrink_item",
    "source": ...,
    "amount": ...
}
```

* **`source`**: An [[item source|Recurring Objects.md#item-source]] to shrink
* **`amount`**: A [[number provider|Recurring Objects#number-providers]]. A negative number will increase the count

# Give Items
Gives items to a player (or drops them if their inventory is full).

```jsonc
{
    "type": "inventoryactions:give_items",
    "items": [ ... ]
}
```

* **`items`**: An array of item providers