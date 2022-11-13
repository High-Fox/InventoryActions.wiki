Item providers are used to construct items that can be passed into functions. Like always, a `type` key is needed to define the type of provider. If a type key isn't given, it will default to `inventoryactions:simple` and therefore attempt to create a simple item provider (If that fails the action will not load).  

**Note:** For providers which use item modifiers, make sure you don't use item functions that reference paramaters not given. More info [[here|Recurring Objects#loot-context]]

***

# Simple Provider
A simple provider which produces 1 item, optionally with modifiers applied to it.

```jsonc
{
    "type": "inventoryactions:simple",
    "item": ...,
    "functions": [ ... ],
    
    "tool": ...,
    "block_state": {
        ...
    }
}
```

* **`item`**: Name of the item to give
* **`functions`**: **(Optional)**: An array of [item functions](https://minecraft.fandom.com/wiki/Item_modifier#Item_function_JSON_format) to apply to the item
* **`tool`**: **(Optional)**: Either an [[item source|Recurring Objects#item-source]] or item provider to be used as the `tool` loot context parameter (If the provider produces multiple items, only the first will be used)
* **`block_state`**: **(Optional)**: A [[block state|Recurring Objects#block-states]] to be used as the `block_state` loot context parameter

# Tag Item Provider
Returns items from an [item tag](https://minecraft.fandom.com/wiki/Tag#Items), optionally applying modifiers to them

```jsonc
{
    "type": "inventoryactions:tag",
    "tag": ...,
    "amount": ...,
    "functions": [ ... ],
    
    "tool": ...,
    "block_state": {
        ...
    }
}
```

* **`tag`**: Name of an item tag
* **`amount`**: **(Optional)**: The amount of items to return from the tag, or all of them if not given. **Items are retrieved randomly, and duplicates may occur**
* **`functions`**: **(Optional)**: An array of [item functions](https://minecraft.fandom.com/wiki/Item_modifier#Item_function_JSON_format) to apply to the items
* **`tool`**: **(Optional)**: Either an [[item source|Recurring Objects#item-source]] or item provider to be used as the `tool` loot context parameter (If the provider produces multiple items, only the first will be used)
* **`block_state`**: **(Optional)**: A [[block state|Recurring Objects#block-states]] to be used as the `block_state` loot context parameter

# Loot Table Provider
Gets the items returned by a [loot table](https://minecraft.fandom.com/wiki/Loot_table)

```jsonc
{
    "type": "inventoryactions:loot_table",
    "loot_table": ...,
    
    "tool": ...,
    "block_state": {
        ...
    }
}
```

* **`loot_table`**: A [[resource location|Recurring Objects#resource-location]] that points to the loot table
* **`tool`**: **(Optional)**: Either an [[item source|Recurring Objects#item-source]] or item provider to be used as the `tool` loot context parameter (If the provider produces multiple items, only the first will be used)
* **`block_state`**: **(Optional)**: A [[block state|Recurring Objects#block-states]] to be used as the `block_state` loot context parameter

# Mapped Item Provider
Returns different items depending on an input item, optionally applying modifiers to it

```jsonc
{
    "type": "inventoryactions:mapped",
    "source": ...,
    "item_map": ...,
    "functions": [ ... ],
    
    "tool": ...,
    "block_state": {
        ...
    }
}
```

* **`source`**: An [[item source|Recurring Objects#item-source]] who's name will be used to find a key within the item map
* **`item_map`**: An [[item map|Recurring Objects#item-maps]] to get the corresponding item from
* **`functions`**: **(Optional)**: An array of [item functions](https://minecraft.fandom.com/wiki/Item_modifier#Item_function_JSON_format) to apply to the items
* **`tool`**: **(Optional)**: Either an [[item source|Recurring Objects#item-source]] or item provider to be used as the `tool` loot context parameter (If the provider produces multiple items, only the first will be used)
* **`block_state`**: **(Optional)**: A [[block state|Recurring Objects#block-states]] to be used as the `block_state` loot context parameter

# Group Provider
For conveniance, groups multiple item providers together and applies modifiers to all of their results  
**Note:** This will only affect item providers which normally accept an array of item modifiers

```jsonc
{
    "type": "inventoryactions:group",
    "children": [ ... ],
    "functions": [ ... ],
    
    "tool": ...,
    "block_state": {
        ...
    }
}
```

* **`children`**: An array of item providers
* **`functions`**: **(Optional)**: An array of [item functions](https://minecraft.fandom.com/wiki/Item_modifier#Item_function_JSON_format) to apply to the item providers. If a sub-provider has its own item functions, those are applied first
* **`tool`**: **(Optional)**: Either an [[item source|Recurring Objects#item-source]] or item provider to be used as the `tool` loot context parameter (If the provider produces multiple items, only the first will be used)
* **`block_state`**: **(Optional)**: A [[block state|Recurring Objects#block-states]] to be used as the `block_state` loot context parameter