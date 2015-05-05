Welcome to the TiledMapImporter wiki! You'll find here a complete documentation of how to use the importer for your projects.
I also plan to add some tutorials that do not only show how to use this library, but also demonstrate the Tiled editor itself.

###Go to the Documentation page for the full overview

Some important and miscellaneous things to note:
- If you download the entire project and run it in Visual Studio, there are two demo maps, one in JSON and one in TMX.
- Visual Studio Professional 2013 was used in the writing of this code.
- The most recent version of Tiled as of writing is 0.11.0. Although it probably can work with previous versions and possibly future ones, I cannot guarantee it.
- Tiled currently allows the creation of maps in orthogonal, isometric, and staggered orientations. This project only will support orthogonal. I have no plans to support the others.
- Tiled allows you to add new tilesets either from a collection of images or from one single image. This project does not support using a collection of images as a tileset, only tilesets based on single images. This may change.
- Do not use commas (,) in any of your custom properties or it might mess up the properties parsing.
- Hopefully MonoGame will come out with a better way to load images, and in that event the necessary changes will be made.

##Contributing
Feel free to send suggestions that you have for new features.

##Release Notes
Most current release is v1.1.0.      
v1.2.0 will feature full support for using Objects.   
v1.3.0 will feature full support for using Terrain and TerrainTypes.    
v1.4.0 will feature full support for ImageLayers.    
v2.0.0 will feature full support for Tiled-made maps.    

## To Do List
- [x] Working demo
- [x] JSON format is fully supported
- [x] Allow margins and offsets to make their adjustments
- [x] Finish writing the documentation
- [>] Support Objects such as Polylines and Ellipses (Note: The classes are there but have no functionality yet)
- [ ] Support using Terrains and Terrain types
- [ ] Support using ImageLayers
- [ ] TMX format is fully supported

## Useful Links
- Tiled Map Editor - www.mapeditor.org
- MonoGame - www.monogame.net
- Newtonsoft Json.Net - www.newtonsoft.com/json
- XNA Game Studio (not the official download, but the most up-to-date) - msxna.codeplex.com