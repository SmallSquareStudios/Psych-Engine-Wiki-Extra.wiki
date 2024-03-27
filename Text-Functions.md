**If you are wanting to add quotations in your lua text, you can do "'this'".**

# Adding/Removing Text

### makeLuaText(tag:String, text:String, width:Int, x:Float, y:Float)

Creates a lua text object with the text, width, and position specified.

`tag` - The name of the lua text.

`text` - The text the lua text will show.

`width` - The amount of pixels it takes for a line break.

`x` - The x position of the text.

`y` - The y position of the text.

### addLuaText(tag:String, ?front:Bool)

Adds the lua text onto the stage.

`tag` - The name of the lua text to be added onto the stage.

### removeLuaText(tag:String, ?destroy:Bool)

removes the lua text from the stage.

`tag` - The name of the lua text to be removed from the stage.

`destroy` - Optional, if true, the lua text will be removed from the memory. You will need to use `makeLuaText` again to add it back.

# General Functions

### setTextString(tag:String, text:String)
Sets the text of a lua text.

**If you want to add variables into your text, you can do something like this: `setTextString('tag', 'health: ' .. getProperty('health') .. '%'.`**

### getTextString(tag:String)
Gets the text of a lua text.