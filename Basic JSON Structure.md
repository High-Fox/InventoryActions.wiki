Inventory action files define an **array of condition objects**, as well as an **array of function objects**. The conditions are used to determine whether or not an action can be performed between the given items, and the functions are what happens when all the condition checks pass and the action actually runs.

```jsonc
{
    "conditions": [
        ...
    ],
            
    "functions": [
        ...
    ]
}
```

Conditions and functions always require a `type` key, which contains the name of the condition/function you want to add. Any arguments required can then also be added as key-value pairs.

```jsonc
{
    "type": "name",
    "argument": "value",
    ...
}
```

