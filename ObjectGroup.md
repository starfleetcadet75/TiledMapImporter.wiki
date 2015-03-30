##ObjectGroup Class

The object group is in fact a map layer, and is hence called "object layer" in Tiled Qt.

Namespace: MapImporter

###Syntax
>public class ObjectGroup

###Public Constructors
**Name    -   Description**
> `ObjectGroup()`  -  Constructor for the ObjectGroup class.

> `ObjectGroup(string, int, int, int, int, float, Color)`  -  Constructor for the ObjectGroup class.

###Public Fields
**Name    -   Type  -    Description**
> None

###Public Properties
**Name    -   Type  -   Description**
> `Color`  -  `Color`  -    The color used to display the objects in this group.

> `DrawOrder`  -  `DrawOrder`  -    The draw order for the object group.

> `Height`  -  `int`  -    The height of the object group in tiles. Meaningless.

> `Objects`  -  `List<Object>`  -    Objects contained in this object group.

> `Opacity`  -  `float`  -    The opacity of the layer as a value from 0 to 1. Defaults to 1.

> `Props`  -  `Properties`  -    Custom properties for the object group.

> `Visible`  -  `bool`  -    Whether the layer is shown (1) or hidden (0). Defaults to 1.

> `Width`  -  `int`  -    The width of the object group in tiles. Meaningless.

> `X`  -  `int`  -    The x coordinate of the object group in tiles. Defaults to 0 and can no longer be changed in Tiled Qt.

> `Y`  -  `int`  -    The y coordinate of the object group in tiles. Defaults to 0 and can no longer be changed in Tiled Qt.

###Public Methods
**Name    -   Type  -   Description**
> `Draw(SpriteBatch, Rectangle, Vector2)`  -  `void`  -    Draws all Objects that are part of this ObjectGroup.

> `Draw(SpriteBatch, Rectangle, Vector2, ObjectType)`  -  `void`  -    Draws all Objects of the specified ObjectType that are part of this ObjectGroup.

###Private Methods
**Name    -   Type  -   Description**
> None
