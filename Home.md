## Installing the Mod
The install process is the same as any other mod, just place it inside the mods folder and you're good to go!  

**Note:** If you are installing on a server keep in mind that **players must also have the mod** in order to connect.

## Default Inventory Actions
There are several actions included in the mod, which are found [here.](https://github.com/High-Fox/InventoryActions/tree/1.19.2/src/main/resources/data/inventoryactions/inventory_actions)

If you wish to modify one of the default inventory actions, you must override it with a datapack. To override an inventory action, create a JSON file with the same name within `data/inventoryactions/inventory_actions/` inside a datapack. You can then change the contents to whatever you want, or disable it by setting the contents as:
```jsonc
{
    "empty": true
}
```

There are also some example actions with comments explaining how they work [here.](https://github.com/High-Fox/InventoryActions/tree/1.19.2/examples)

## Creating Inventory Actions

Custom inventory actions are added through datapacks, which exist on a per-world basis within the world's `datapacks` folder (more info [here](https://minecraft.fandom.com/wiki/Data_pack)) Within a datapack, inventory actions must be placed in `data/<namespace>/inventory_actions/` in order to be loaded.  

Any inventory actions loaded from datapacks on a multiplayer server are automatically synced to players who connect, so only server-side configuration is required

**Next: [[Basic Json Structure|Basic JSON Structure]]**