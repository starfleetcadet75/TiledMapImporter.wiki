###Class -  Description

> [Data](https://github.com/starfleetcadet75/TiledMapImporter/wiki/Data) -   Stores the data for each layer. Each layer contains a list of global ids and we store those as a matrix.

> [Image](https://github.com/starfleetcadet75/TiledMapImporter/wiki/Image) -   An image object that can be used like a tileset.

> [ImageLayer](https://github.com/starfleetcadet75/TiledMapImporter/wiki/ImageLayer) -   A layer consisting of a single image.

> [Importer](https://github.com/starfleetcadet75/TiledMapImporter/wiki/Importer) - The Importer class contains the methods needed to import the Tiled maps.

> [Map](https://github.com/starfleetcadet75/TiledMapImporter/wiki/Map) - A map object created using the Tiled Map Editor.

> [Object](https://github.com/starfleetcadet75/TiledMapImporter/wiki/Object) - A map object that can be used for multiple custom purposes.

> [ObjectGroup](https://github.com/starfleetcadet75/TiledMapImporter/wiki/ObjectGroup) - The object group is in fact a map layer, and is hence called "object layer" in Tiled Qt.

> [Polygon](https://github.com/starfleetcadet75/TiledMapImporter/wiki/Polygon) - A polygon object.

> [Polyline](https://github.com/starfleetcadet75/TiledMapImporter/wiki/Polyline) - A polyline follows the same placement definition as a polygon object.

> [Properties](https://github.com/starfleetcadet75/TiledMapImporter/wiki/Properties) - Wraps any number of custom properties. Can be used as a child of the map, tile (when part of a tileset), layer, objectgroup and object elements.

> [Terrain](https://github.com/starfleetcadet75/TiledMapImporter/wiki/Terrain) - Specific terrains can be created from Tilesets.

> [TerrainTypes](https://github.com/starfleetcadet75/TiledMapImporter/wiki/TerrainTypes) - This element defines an array of terrain types, which can be referenced from the terrain attribute of the tile element.

> [Tile](https://github.com/starfleetcadet75/TiledMapImporter/wiki/Tile) - An individual tile object.

> [TileLayer](https://github.com/starfleetcadet75/TiledMapImporter/wiki/TileLayer) - A single layer of tiles in the map.

> [TileOffset](https://github.com/starfleetcadet75/TiledMapImporter/wiki/TileOffset) -  This element is used to specify an offset in pixels, to be applied when drawing a tile from the related tileset. When not present, no offset is applied.

> [Tileset](https://github.com/starfleetcadet75/TiledMapImporter/wiki/Tileset) - Tileset object that contains the tiles used in a map.

###Interfaces -  Description

> None

###Structures -  Description

> [LayerData](https://github.com/starfleetcadet75/TiledMapImporter/wiki/LayerData) -   Holds layer specific information for each layer.

> [Line](https://github.com/starfleetcadet75/TiledMapImporter/wiki/Line) -   A line object that is drawn based on specified points.

###Enumerations -  Description

> [DrawOrder](https://github.com/starfleetcadet75/TiledMapImporter/wiki/DrawOrder) -   The different draw orders for objects.

> [LayerType](https://github.com/starfleetcadet75/TiledMapImporter/wiki/LayerType) -   The different types of Layers possible in a Tiled map.

> [ObjectType](https://github.com/starfleetcadet75/TiledMapImporter/wiki/ObjectType) -    Defines the possible types that an Object can be. Objects have the same properties and ObjectType allows the program determine how to treat them.

> [Orientation](https://github.com/starfleetcadet75/TiledMapImporter/wiki/Orientation) -   The different kinds of orientation types that Tiled supports.

> [RenderOrder](https://github.com/starfleetcadet75/TiledMapImporter/wiki/RenderOrder) -   The different render orders possible for drawing the maps.