##Object Class

While tile layers are very suitable for anything repetitive aligned to the tile grid, sometimes you want to annotate your map with other information, not necessarily aligned to the grid. Hence the objects have their coordinates and size in pixels, but you can still easily align that to the grid when you want to. You generally use objects to add custom information to your tile map, such as spawn points, warps, exits, etc. When the object has a global set, then it is represented by the image of the tile with that global ID. Currently that means width and height are ignored for such objects. The image alignment currently depends on the map orientation. In orthogonal orientation it's aligned to the bottom-left while in isometric it's aligned to the bottom-center.   
*If IsEllipse is true, then the object is an Ellipse.   
*If Polygon is not null, the object is a Polygon. If Polyline is not null, then the object is a Polyline.   
*If Image is not null, the object is an Image.   
*If all of these are null, then the object is a Rectangle.   
 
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
> `IsEllipse`  -  `bool`  -    Used to mark an object as an ellipse. The regular x, y, width, height attributes are used to determine the size of the ellipse.

> `Gid`  -  `int`  -    A reference to a tile (optional).

> `Height`  -  `double`  -    The height of the object in pixels (defaults to 0).

> `Id`  -  `int`  -    The Id of the object.

> `Image`  -  `Image`  -    An image object.

> `Name`  -  `string`  -    The name of the object. An arbitrary string.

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
