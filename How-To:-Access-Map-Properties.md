The Map class has a ton of methods available to help you implement your game logic. I have also included some examples of how I implement them.

First off, to create a Map object you call:   
`Map m = Importer.ImportMap(filename)   
m.LoadTilesetTextures(content)`   
   
For convenience, I usually wrap this up into a nice simple method in my World class:   
`private Map InitMap(string filename)
{
    Map m = Importer.ImportMap(filename);
    m.LoadTilesetTextures(ScreenManager.Content);
    return m;
}`

This allows me to simply pass in the file path for a map and then load it. I create a Map object property in the World class, which will be the map currently being used. Whenever I want to change the current map, I simply call this Init method and set the Map property to the new map that it returns. Make sure to add the file extension to the file path as it uses it to determine whether to parse a JSON or TMX map.

If I want to get the global id of a Tile on the screen, say the tile in front of my player, I use the GetTileGid() method in Map. This is an easy way to handle collisions. When I make Tiled maps, as shown in my examples, I add a tile layer called TriggerLayer and a tileset called triggers. I make the layer invisible and then use one of its tiles to mark anything in the game that should be treated as a collision. Calling this method in game tells me whether the player is in front of a solid tile. 
