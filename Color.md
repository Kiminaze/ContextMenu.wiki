## Working with colors in the ContextMenu
A lot of components in the ContextMenu use colors to display their elements (text, background, border, etc.).
Working with colors is made really easy in the ContextMenu. Colors are created using RGBA values ranging from 0-255.
<br><br>

### Creating a new color

To create a new color you can use the `Color(r, g, b, a)` function. Depending on the parameters used, this will create a new color.
```lua
local red   = Color(255, 0, 0)
local green = Color(0, 255, 0)
local blue  = Color(0, 0, 255)
```

You can also work with the opacity / alpha value of a color:
```lua
local seethroughRed = Color(255, 0, 0, 150)
```

Other possible combinations:
```lua
-- same as Color(0, 0, 0, 255)
local black = Color()

-- same as Color(255, 0, 0, 255)
local red   = Color(255)

-- same as Color(0, 255, 0, 255)
local green = Color(0, 255)
```
<br>

### Changing the values of a color after it is created

After a color has been created, you can easily change its values one by one as well:
```lua
-- create a color first
local myCol = Color(255, 0, 0)

-- change the RGB and alpha values
-- this results in the same as Color(147, 50, 4, 150)
myCol.r = 147
myCol.g = 50
myCol.b = 4
myCol.a = 150
```

Alternatively you can also return a new color with a changed alpha. This way you can still keep the old color.
```lua
-- create a color first
local red = Color(255, 0, 0)

-- return a new color with another opacity
local seethroughRed = red:Opacity(150)
```
<br>

### Using existing colors
There is a list of predefined colors included in the Color.lua. You can access those by simply calling Colors.COLOR_NAME:
```lua
local red   = Colors.Red
local green = Colors.Green
local blue  = Colors.Blue
```
Calling a non-existant color will result in "MISSING_COLOR", which is Magenta.