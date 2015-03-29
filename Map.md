##Map Class

A map object created using the Tiled Map Editor. The main goal of the Importer Library is to create and draw Map objects inside games.

Namespace: MapImporter

###Syntax
>public class Map

###Public Constructors
**Name    -   Description**
> `Map()`  -  Constructor for the Map class.

###Public Fields
**Name    -   Type  -    Description**
> None

###Public Properties
**Name    -   Type  -   Description**
> `BackgroundColor`  -  `Color`  -    The background color of the map (since 0.9, optional).

> `Height`  -  `int`  -    The map height in tiles.

> `ImageLayers`  -  `List<ImageLayer>`  -    List of all image layers in this map.

> `LayerDataList`  -  `List<LayerData>`  -    The list of every layer regardless of layer type.

> `NextObjectId`  -   `int`    -     The id of the next object in the map.

> `ObjectGroups`  -  `List<ObjectGroup>`  -    List of all object groups in this map.

> `Orientation`  -  `Orientation`  -    Map orientation. This library only supports Orthogonal.

> `Props`  -  `Properties`  -    Custom properties for the map object.

> `RenderOrder`  -  `RenderOrder`  -    The order in which tiles on tile layers are rendered.

> `TileHeight`  -  `int`  -    The height of a tile.

> `TileLayers`  -  `List<TileLayer>`  -    List of all layers (regular tile layers) in this map.

> `Tilesets`  -  `List<Tileset>`  -    List of all tilesets used in this map.

> `TileWidth`  -  `int`  -    The width of a tile.

> `Version`  -  `string`  -    The TMX format version, generally 1.0.

> `Width`  -  `int`  -    The map width in tiles.

###Public Methods
**Name    -   Type  -   Description**
> `Draw(SpriteBatch, Rectangle, Vector2)`  -  `void`  -    Draws all visible layers of the Map to the screen.

> `DrawLayer(SpriteBatch, int, Rectangle, Vector2)`  -  `void`  -    Draws the specified layer from the overall layer list to the screen.

> `DrawLayer(SpriteBatch, string, Rectangle, Vector2)`  -  `void`  -    Draws the specified layer to the screen.

> `DrawLayer(SpriteBatch, TileLayer, Rectangle, Vector2)`  -  `void`  -    Draws the specified layer to the screen.

> `DrawLayer(SpriteBatch, ObjectGroup, Rectangle, Vector2)`  -  `void`  -    Draws the specified object group to the screen.

> `DrawLayer(SpriteBatch, ImageLayer, Rectangle, Vector2)`  -  `void`  -    Draws the specified image layer to the screen.

> `GetImageLayer(int)`  -  `ImageLayer`  -    Returns the image layer at the given index in the image layer list. 

> `GetImageLayer(string)`  -  `ImageLayer`  -    Returns the image layer with the given name.

> `GetGetObjectGroup(string)`  -  `ObjectGroup`  -    Returns the object group with the given name.

> `GetGetObjectGroup(int)`  -  `ObjectGroup`  -    Returns the object group at the given index in the object group list

> `GetTile(int)`  -  `Tile`  -    Finds and returns the Tile with the given global id.

> `GetTileGid(Vector2, Vector2, TileLayer)`  -  `int`  -    Returns the gid of the tile at the specified postion on the screen. Use this method in combination with your game logic to determine collisions, doors, etc.

> `GetTileLayer(string)`  -  `TileLayer`  -    Returns the tile layer with the given name.

> `GetTileLayer(int)`  -  `TileLayer`  -    Returns the tilelayer at the given index in the tilelayer list.

> `GetTileProps(int)`  -  `Dictionary<string, string>`  -    Returns a Dictionary object of all properties for the tile with the given global id.

> `GetTileset(int)`  -  `Tileset`  -    Returns the tileset at the given index in the tileset list.

> `GetTileset(string)`  -  `Tileset`  -    Returns the tileset with the given name.

> `GetTilesetWithGid(int)`  -  `Tileset`  -    Returns the tileset that contains the given global id.

> `LayerToBottom(int)`  -  `void`  -    Moves the given layer in the layer list from its current index to the bottom.

> `LayerToBottom(LayerData)`  -  `void`  -    Moves the given layer in the layer list from its current index to the bottom.

> `LayerToTop(int)`  -  `void`  -    Moves the given layer in the layer list from its current index to the top.

> `LayerToTop(LayerData)`  -  `void`  -    Moves the given layer in the layer list from its current index to the top.

> `LoadTilesetTextures(ContentManager)`  -  `void`  -    The textures need to be loaded for each tileset. This must be called immediately after loading a new Map object.

> `TranslateScreenToMap(Vector2, Vector2)`  -  `Vector2`  -    Translates the tile at the screen location to a tile coordinate on the overall map.

###Private Methods
**Name    -   Type  -   Description**
> `Draw(SpriteBatch, TileLayer, Rectangle, Vector2)`  -  `void`  -    Performs all the math for the tile layer and then makes the call to render it screen.

> `Draw(SpriteBatch, ObjectGroup, Rectangle, Vector2)`  -  `void`  -    Performs the actual rendering for the object group.

> `Draw(SpriteBatch, ImageLayer, Rectangle, Vector2)`  -  `void`  -    Performs the actual rendering for the image layer.

> `Draw(SpriteBatch, int, int, int, int, TileLayer)`  -  `void`  -    Performs the actual drawing. Above Draw method tells it what render order to use.

###See Also
[How To: Draw the Map](https://github.com/starfleetcadet75/TiledMapImporter/wiki/How-To:-Draw-the-Map)   
[How To: Access Map Properties](https://github.com/starfleetcadet75/TiledMapImporter/wiki/How-To:-Access-Map-Properties)