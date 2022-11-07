Checks if an item is included in a given list or that it's name matches a given pattern.

```jsonc
{
    "type": "inventoryactions:item",
    "source": ...
    "items": [ ... ],
    "name": ...
}
```

## Arguments
* **`source`**: An [[item source|Recurring Objects.md#item-source]] to test against
* **`items`**: Array of valid item names
* **`name`**: A [regular expression](https://dl.icewarp.com/online_help/203030104.htm) tested against the item's name