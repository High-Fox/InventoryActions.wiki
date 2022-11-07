Checks whether an item is contained within an item map.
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

## Arguments
* **`source`**: An [[item source|Recurring Objects.md#item-source]] to test against
* **`item_map`**: An [[item map|Recurring Objects.md#item-maps]] object or reference
* **`check_values`**: **(Optional)** Whether or not to check the item map's values instead of it's keys. Defaults to false
