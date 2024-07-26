## List of UI Properties

Below is a list of properties that can be defined in Lua UI Elements. If any of these are left ```nil```, they have relatively sensible default values that can be found and configured in [propertyDefaults](https://github.com/flipfloppy1/VidentiUI/blob/master/src/VidentiUI.h).
<br><br>
**position**<br>
A normalised vector where (0,0) is the top-left corner of the screen and (1,1) is the bottom-right.<br>
Represents the top-left corner of the texture or solid color.

Type: table.

Fields:
* x - should be a number
* y - should be a number

<br><br>
**dimensions**<br>
A normalised vector where (0,0) is the top-left corner and (1,1) is the bottom-right.<br>
Represents how far (as a percentage of the width or height of the screen) to extend the texture or solid color. i.e. position + dimensions = the bottom-right corner of the texture or solid color.

Type: table.

Fields:
* x - should be a number
* y - should be a number

<br><br>
**textPos**<br>
A normalised vector where (0,0) is the top-left corner of the screen and (1,1) is the bottom-right.<br>
Represents the top-left corner of the first character of text.

Type: table.

Fields:
* x - should be a number
* y - should be a number

<br><br>
**color**<br>
An RGBA color representing the color of the rectangle, or the tint of the texture.<br>
If ```texture``` points to a valid texture path, the color of each pixel of the image will be multiplied by this property.

Type: table.

Fields:
* r - should be a number between 0 and 255
* g - should be a number between 0 and 255
* b - should be a number between 0 and 255
* a - should be a number between 0 and 255

<br><br>
**text**<br>
A string that is rendered as glyphs if ```font``` is a valid font path.

Type: string.

Fields: none.

<br><br>
**texture**<br>
A string that contains a path to the image file for this element's texture, relative to the current working directory of the program.

Type: string.

Fields: none.

<br><br>
**font**<br>
A string that contains a path to the font file for this element's text, relative to the current working directory of the program.<br>
The current accepted font file types are those accepted by ```freetype```, with the exception of fixed-size font types.

Type: string.

Fields: none.

<br><br>
**textSize**<br>
An integer representing the size of the text, in pixels, to be rendered.<br>
Note that this only changes the size of the vertices, not the pixel width and height of the glyph textures themselves.

Type: integer.

Fields: none.

<br><br>
**fontColor**<br>
An RGBA color representing the color of the text, if this element has any.

Type: string.

Fields: none.

<br><br>
**layer**<br>
The z-layer of the UI Element. A signed integer where elements with larger values are rendered on top of elements with smaller values.<br>
Text is always rendered one z-index above ```layer```, to ensure it is shown above the color or texture.

Type: integer.

Fields: none.