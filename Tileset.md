##Tileset Class

A map object created using the Tiled Map Editor. The main goal of the Importer Library is to create and draw Map objects inside games.

Namespace: MapImporter

###Syntax
>public class Tileset

###Public Constructors
**Name    -   Description**
> `Tileset()`  -  Constructor for the Tileset class.    
> `Tileset(int, string, int, int, int, int)`  -  Constructor for the Tileset class.

###Public Fields
**Name    -   Type  -    Description**
> None

###Public Properties
**Name    -   Type  -   Description**
> `Firstgid`  -  `int`  -    The first global tile id of this tileset. This global id maps to the first tile in this tileset.

> `Image`  -  `Image`  -    An image used as a tileset. Not the same as the image at Source.

> `Margin`  -  `int`  -    The margin around the tiles in this tileset.

> `Name`  -  `string`  -    The name of this tileset.

> `Props`  -  `Properties`  -    Custom properties for the tileset object.

> `Source`  -  `string`  -    The file path that specifies where the tileset image is located. Be sure to manually check inside the Tiled map and verify the path!

> `Spacing`  -  `int`  -    The spacing in pixels between the tiles in this tileset.

> `TerrainTypes`  -  `TerrainTypes`  -    Terrain types in this tileset.

> `TileHeight`  -  `int`  -    The (maximum) height of the tiles in this tileset.

> `TileOffset`  -  `TileOffset`  -    Offset in pixels for this tileset.

> `Tiles`  -  `List<Tiles>`  -    List of all tiles in this tileset.

> `TileWidth`  -  `int`  -    The (maximum) width of the tiles in this tileset.

###Public Methods
**Name    -   Type  -   Description**
> `GetTile(int)`  -  `int`  -    Finds and returns the Tile with the given global id.

> `GetTileByLocalId(int)`  -  `int`  -    Finds and returns the Tile with the given local id (its Id within its Tileset; chances are you will never need this).

> `GetTilesWithProperty(string)`  -  `List<Tile>`  -    Finds and returns all Tiles with the given property name.

###Private Methods
**Name    -   Type  -   Description**
> None

###See Also   
[How To: Access Map Properties](https://github.com/starfleetcadet75/TiledMapImporter/wiki/How-To:-Access-Map-Properties)