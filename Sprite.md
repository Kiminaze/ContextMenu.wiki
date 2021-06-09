## Working with Sprite in the ContextMenu

Most Items can have a Sprite attached to them. The tick box of the CheckboxItem also counts as a Sprite.
You can also use this class to draw your own sprites / images to the screen.
<br><br>

### Creating a new Sprite

To create a new sprite you can use the `Sprite(dict, name, position, size, heading, color)` function. This will result in a new sprite being created.
```lua
local mySprite = Sprite("commonmenu", "shop_box_tick", vector2(0.5, 0.5), vector2(0.02, 0.02), 0, Colors.White)

-- only the dictionary and name have to be set when creating
local mySprite = Sprite("commonmenu", "shop_box_tick")
```
<br>

### Sprite variables

A sprite provides 6 distinct variables.
```lua
local mySprite = Sprite("commonmenu", "shop_box_tick")

-- access or change the texture dictionary
mySprite.dict = "commonmenu"
-- access or change the texture name
mySprite.name = "shop_box_tick"

-- change the position on the screen
-- vector2(0.0, 0.0) is left top corner of the safezone
-- vector2(1.0, 1.0) is right bottom corner of the safezone
mySprite.position = vector2(0.5, 0.5)

-- change the heading (rotation) of the sprite
mySprite.heading = 90.0

-- change the size of the sprite
mySprite.size = vector2(1.0, 1.0)

-- change the color of the sprite
mySprite.color = Colors.Green
```
<br>

### Drawing the Sprite on the screen

Drawing sprites must be done every frame and can be achieved using the Draw() function of the Sprite.
Example:
```lua
Citizen.CreateThread(function()
    local mySprite = Sprite("commonmenu", "shop_box_tick")
    
    while (true) do
        Citizen.Wait(0)
        
        mySprite:Draw()
    end
end)
```
<br>

### Displaying custom sprites / images / textures using a TextureDictionary

