Checks if an item is contained in a tag.
```jsonc
{
    "type": "inventoryactions:tag",
    "source": ...,
    "tags": [ ... ]
}
```
## Arguments
* **`source`**: An [[item source|Recurring Objects.md#item-source]] to test against
* **`tags`**: Array of valid item or block tags  

**Note:** Block tags will only work if the item is a block item.