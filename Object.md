##Object Class

While tile layers are very suitable for anything repetitive aligned to the tile grid, sometimes you want to annotate your map with other information, not necessarily aligned to the grid. Hence the objects have their coordinates and size in pixels, but you can still easily align that to the grid when you want to. You generally use objects to add custom information to your tile map, such as spawn points, warps, exits, etc. When the object has a global set, then it is represented by the image of the tile with that global ID. Currently that means width and height are ignored for such objects. The image alignment currently depends on the map orientation. In orthogonal orientation it's aligned to the bottom-left while in isometric it's aligned to the bottom-center.   
The ObjectType enumeration is used to identify the type of the object. All objects have the same properties. An Ellipse has an X property as does a Rectangle. What makes these objects different inside the JSON file are the following:    
* If the object is an Ellipse, it has a property called `IsEllipse` which will always be true.   
* If the object is a Polygon, it will have a key called Polygon with the points stored inside it.   
* If the object is a Polyline, it will have a key called Polyline with the points stored inside it.   
* If the object is an Image, it will have a key called Image with the data stored inside it.   
* If the object is a Rectangle, it will have none of the above properties and they will all equal `NULL`.   
 
Namespace: MapImporter

###Syntax
>public class Object

###Public Constructors
**Name    -   Description**
> `Object()`  -  Constructor for the Object class.

> `Object(string, int, double, double, double, double,  string, double)`  -  Constructor for the Object class.

> `Object(string, int, double, double, double, double,  string, double, Properties)`  -  Constructor for the Object class.

###Public Fields
**Name    -   Type  -    Description**
> None

###Public Properties
**Name    -   Type  -   Description**

> `Gid`  -  `int`  -    A reference to a tile (optional).

> `Height`  -  `double`  -    The height of the object in pixels (defaults to 0).

> `Id`  -  `int`  -    The Id of the object.

> `Image`  -  `Image`  -    An image object.

> `Name`  -  `string`  -    The name of the object. An arbitrary string.

> `ObjType`  -  `ObjectType`  -    Identifies the type of the object.

> `Polygon`  -  `Polygon`  -    A polygon object.

> `Polyline`  -  `Polyline`  -    A Polyline object.

> `Props`  -  `Properties`  -    Custom properties for this object.

> `Rotation`  -  `double`  -    The rotation of the object in degrees clockwise (defaults to 0).

> `Type`  -  `string`  -    The type of the object. An arbitrary string.

> `Visible`  -  `bool`  -    Whether the object is shown (1) or hidden (0). Defaults to 1. (since 0.9.0)

> `Width`  -  `double`  -    The width of the object in pixels (defaults to 0).

> `X`  -  `double`  -    The x coordinate of the object in pixels.

> `Y`  -  `double`  -    The y coordinate of the object in pixels.

###Public Methods
**Name    -   Type  -   Description**
> None 

###Private Methods
**Name    -   Type  -   Description**
> None
