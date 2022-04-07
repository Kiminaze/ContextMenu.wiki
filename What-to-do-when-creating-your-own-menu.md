# How to add your own options to the menu
Adding your own options is quite easy once you get the gist of it.

## Register a function to the menu
These lines are required and should not be changed.
```lua
-- save exports in a variable for easy access
local ECM = exports["ContextMenu"]

-- set up register function
ECM:Register(function(screenPosition, hitSomething, worldPosition, hitEntity, normalDirection)
    -- the next part of the code will go here
end)
```

## Adding items to the menu
```lua
local item = ECM:AddItem(0, "ItemName", function()
    -- what the item should do
    print("Activated item!")
end)
```
__OR__
```lua
local item = ECM:AddItem(0, "ItemName")
ECM:OnActivate(item, function()
    -- what the item should do
    print("Activated item!")
end)
```