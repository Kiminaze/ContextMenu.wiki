This tutorial section explains on how to use all the different exports that are provided by the ContextMenu.
All functions assume that you already set up the following in the script you are working in:
```lua
local ECM = exports["ContextMenu"]
```
It shortens code writing by a lot and makes it more readable.

## Creating the menu

### Register(func)
Registers a new function that gets called when opening the menu. Used to set up all the options inside the menu.
```lua
ECM:Register(function(screenPosition, hitSomething, worldPosition, hitEntity, normalDirection)

end)
```

| Parameter | Type | Range | Description |
| --- | --- | --- | --- |
| **screenPosition** | vector2 | (0, 0) to (1, 1) | The position of the cursor on the screen. |
| **hitSomething** | bool | true or false | If anything was clicked at all. |
| **worldPosition** | vector3 | world coordinates | The position that was clicked in the world. |
| **hitEntity** | integer | - | The entity handle if an entity was clicked. |
| **normalDirection** | vector3 | (0, 0, 0) to (1, 1, 1) | Surface normal of the clicked surface. |
