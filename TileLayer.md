##TileLayer Class

A single layer of tiles in the map.

Namespace: MapImporter

###Syntax
>public class TileLayer

###Public Constructors
**Name    -   Description**
>  `TileLayer()`  -    Constructor for TileLayer class.

>  `TileLayer(string, int, int, int, int, float)`  -    Constructor for TileLayer class.

###Public Fields
**Name    -   Type  -    Description**
> None

###Public Properties
**Name    -   Type  -   Description**
> `Name`  -  `string`  -    The name of the layer.

> `X`  -  `int`  -    The x coordinate of the layer in tiles. Defaults to 0 and can no longer be changed in Tiled Qt.

> `Y`  -  `int`  -    The y coordinate of the layer in tiles. Defaults to 0 and can no longer be changed in Tiled Qt.

> `Width`  -  `int`  -    The width of the layer in tiles. Traditionally required, but as of Tiled Qt always the same as the map width.

> `Height`  -  `int`  -    The height of the layer in tiles. Traditionally required, but as of Tiled Qt always the same as the map width.

> `Opacity`  -  `float`  -    The opacity of the layer as a value from 0 to 1. Defaults to 1.

> `Visible`  -  `bool`  -    Whether the layer is shown (1) or hidden (0). Defaults to 1.

> `Data`  -  `Data`  -    Contains the global ids for the layer.

> `Props`  -  `Properties`  -    Custom properties for the layer object.

###Public Methods
**Name    -   Type  -   Description**
> None 

###Private Methods
**Name    -   Type  -   Description**
> None
