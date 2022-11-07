Checks an item's tool tier (wood, stone, iron etc.)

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

## Arguments
* **`source`**: An [[item source|Recurring Objects.md#item-source]] to test against
* **`tier`**: Either the name of a tier that must match exactly, or an object with names of a minimum and maximum tier