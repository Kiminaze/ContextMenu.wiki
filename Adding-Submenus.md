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
