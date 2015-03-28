##Tile Class

An individual tile object.

Namespace: MapImporter

###Syntax
>public class Tile

###Public Constructors
**Name    -   Description**
> `Tile()`  -  Constructor for the Tile class.   
> `Tile(int, int, Rectangle)`  -  Overloaded constructor for the Tile class.

###Public Fields
**Name    -   Type  -    Description**
> None

###Public Properties
**Name    -   Type  -   Description**
> `Gid`  -  `int`  -    The global tile Id.

> `Id`  -  `int`  -    The local tile Id within its tileset.

> `Location`  -  `Rectangle`  -    The location of this individual tile in the tileset.

> `ObjectGroup`  -  `ObjectGroup`  -    Object group this tile is part of (optional).

> `Probability`  -  `int`  -    A percentage indicating the probability that this tile is chosen when it competes with others while editing with the terrain tool. (optional) (since 0.9.0)

> `Props`  -  `Properties`  -    Custom properties for the tile object.

> `Terrain`  -  `Terrain`  -    Defines the terrain type of each corner of the tile, given as comma-separated indexes in the terrain types array in the order top-left, top-right, bottom-left, bottom-right. Leaving out a value means that corner has no terrain. (optional) (since 0.9.0)

###Public Methods
**Name    -   Type  -   Description**
> None

###Private Methods
**Name    -   Type  -   Description**
> None
