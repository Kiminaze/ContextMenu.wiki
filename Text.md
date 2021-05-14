## Working with TextElement in the ContextMenu

All items in the ContextMenu use this TextElement to display their text.
For the menu itself you normally never need to create this manually (unlike e.g. a new [Color](https://github.com/Kiminaze/ContextMenu/wiki/Color)).
You can however use this class to draw additional text on the screen (e.g. for custom HUD elements).
<br><br>

### Creating a new text

To create a new text you can use the `TextElement(text)` function. This will result in a new TextElement being created.
```lua
local myText = TextElement("Hello world!", Colors.White)
```
<br>

### TextElement variables

TextElement provides 4 distinct variables. These are also the only things you would ever want to change.
```lua
local myText = TextElement("Hello world!")

-- prints the actual text
print(myText.text)

-- change the position on the screen
-- vector2(0.0, 0.0) is left top corner of the safezone
-- vector2(1.0, 1.0) is right bottom corner of the safezone
myText.position = vector2(0.5, 0.5)

-- change the scaling of the text
myText.scale = vector2(0.1, 0.1)

-- change the color of the text
myText.color = Colors.Green
```
<br>

### Drawing the TextElement on the screen

Drawing text must be done every frame and can be achieved using the Draw() function of the TextElement.
Example:
```lua
Citizen.CreateThread(function()
    local myText = TextElement("Hello world!")
    
    while (true) do
        Citizen.Wait(0)
        
        myText:Draw()
    end
end)
```
<br>

### Getting the width of a TextElement

You can retrieve the current width of a TextElement using the GetWidth() function of the TextElement.
```lua
local myText = TextElement("Hello world!")

local textWidth = myText:GetWidth()
```