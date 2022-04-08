# WIP
This section explains on how to use all the different exports that are provided by the ContextMenu.
All functions assume that you already set up the following in the script you are working:
```lua
local ECM = exports["ContextMenu"]
```

## Adding menus

### Register(func)
Registers a new function that gets called when opening the menu. Used to set up all the options inside the menu.
```lua
ECM:Register(function(screenPosition, hitSomething, worldPosition, hitEntity, normalDirection)

end)
```
| Variable | Type | Range | Description |
| --- | --- | --- | --- |
| **screenPosition** | vector2 | (0, 0) to (1, 1) | The position of the cursor on the screen. |
| **hitSomething** | bool | true or false | If anything was clicked at all. |
| **worldPosition** | vector3 | world coordinates | The position that was clicked in the world. |
| **hitEntity** | bool | true or false |  |
| **normalDirection** | vector3 | (0, 0, 0) to (1, 1, 1) | Surface normal of the clicked surface. |

### AddSubmenu(parentMenuId, title)
Adds a new submenu to the specified parent menu
```lua
local menuId, itemId = ECM:AddSubmenu(parentMenuId, title)
```

**Parameters:**
| Variable | Type | Range | Description |
| --- | --- | --- | --- |
| **parentMenuId** | integer | 0 and above | The menu this submenu should be attached to. (always 0 for the default menu) |
| **title** | string | - | The name of the item of the submenu. |

**Returned values:**
| Variable | Type | Range | Description |
| --- | --- | --- | --- |
| **menuId** | integer | 1 and above | The menu id of the submenu. |
| **itemId** | integer | 1 and above | The item id of the submenus item. |

**Example:**
```lua
-- create submenu
local playerMenu, playerMenuItem = ECM:AddSubmenu(0, "Player")
-- create submenu inside submenu
local animMenu, animMenuItem = ECM:AddSubmenu(playerMenu, "Animations")
```

### AddScrollSubmenu(parentMenuId, title, maxItems)
```lua

```

### AddPageSubmenu(parentMenuId, title, maxItems)
```lua

```


## Adding items

### AddItem
```lua

```

### AddItems
```lua

```

### AddTextItem
```lua

```

### AddCheckboxItem
```lua

```

### AddSpriteItem
```lua

```


## Item functions
```lua

```

### OnActivate
```lua

```

### OnRelease
```lua

```

### OnValueChanged
```lua

```

### Enabled
```lua

```

### CloseOnActivate
```lua

```

### RightText
```lua

```
