Compares an item's [NBT tag](https://minecraft.fandom.com/wiki/NBT_format) to the specified object

```jsonc
{
    "type": "inventoryactions:nbt",
    "source": ...,
    "nbt": {
        ...
    }
}
```

## Arguments
* **`source`**: An [[item source|Recurring Objects.md#item-source]] to test against
* **`nbt`**: An object containing the nbt data the item must contain