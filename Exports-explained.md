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
- **screenPosition:** The position of the cursor on the screen as vector2 (range: vector2(0, 0) to vector2(1, 1))

### AddSubmenu(parentMenuId, title)
```lua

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
