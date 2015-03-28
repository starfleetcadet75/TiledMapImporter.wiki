Once you have created a new Map object, you're going to want to draw it to the screen. There are a number of ways to accomplish this.

Tiled lets you create different layers of tiles that can be drawn one by one. The Map class contains one private Draw method which draws one individual layer to the screen. To use it, there are a number of different Draw methods that you can use. You can call any of these methods from your Game1 class's Draw method by using `map.MethodName`.

`public void Draw(SpriteBatch spriteBatch, Rectangle location, Vector2 startIndex)`
- Draws all tile layers in the list of layers that have a Visible property set to `true`
- To manually set the Visible property, use `Layers[index].Visible = true`
- `location` is the screen dimensions as a Rectangle object
- `startIndex` is the i and j indices of the first tile to be drawn stored as a Vector2 object

`public void DrawLayer(SpriteBatch spriteBatch, int layerId, Rectangle location, Vector2 startIndex)`
- Draws the tile layer with the given layer id
- `layerId` is the index of the layer in the list of layers (Layers[layerId])
- `location` is the screen dimensions as a Rectangle object
- `startIndex` is the i and j indices of the first tile to be drawn stored as a Vector2 object

`public void DrawLayer(SpriteBatch spriteBatch, string layerName, Rectangle location, Vector2 startIndex)`
- Draws the tile layer with the given layer name
- `layerName` is the name of the layer in the list of layers
- `location` is the screen dimensions as a Rectangle object
- `startIndex` is the i and j indices of the first tile to be drawn stored as a Vector2 object

`public void DrawLayer(SpriteBatch spriteBatch, Layer layer, Rectangle location, Vector2 startIndex)`
- Draws the passed in tile layer. While this method is included, the previous DrawLayer methods are recommended
- `layer` is a Layer object to be drawn
- `location` is the screen dimensions as a Rectangle object
- `startIndex` is the i and j indices of the first tile to be drawn stored as a Vector2 object

Essentially, calling `map.Draw(spriteBatch, graphics.GraphicsDevice.Viewport.Bounds, startIndex)` is the exact same as:  
`map.DrawLayer(spriteBatch, 0, graphics.GraphicsDevice.Viewport.Bounds) //Draw layer 0`   
`map.DrawLayer(spriteBatch, 1, graphics.GraphicsDevice.Viewport.Bounds) //Draw layer 1`    
`map.DrawLayer(spriteBatch, 2, graphics.GraphicsDevice.Viewport.Bounds) //Draw layer 2`    