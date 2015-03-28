##Image Class

An image object that can be used like a tileset.

Namespace: MapImporter

###Syntax
>public class Image

###Public Constructors
**Name    -   Description**
> None

###Public Fields
**Name    -   Type  -    Description**
> None

###Public Properties
**Name    -   Type  -   Description**
> `Format`  -  `string`  -    Used for embedded images, in combination with a data child element. Valid values are file extensions like png, gif, jpg, bmp, etc. (since 0.9.0)

> `Height`  -  `int`  -    The image height in pixels (optional).

> `Width`  -  `int`  -    The image width in pixels (optional, used for tile index correction when the image changes).

> `Source`  -  `string`  -    The reference to the tileset image file (Tiled supports most common image formats).

> `Texture`  -  `Texture2D`  -    Specifically for use by the Xna/MonoGame Framework. The image must be loaded
from the Source path using the content pipeline.

> `Trans`  -  `Color`  -    Defines a specific color that is treated as transparent (example value: "#FF00FF" for magenta). Up until Tiled 0.10, this value is written out without a # but this is planned to change.

###Public Methods
**Name    -   Type  -   Description**
> None 

###Private Methods
**Name    -   Type  -   Description**
> None
