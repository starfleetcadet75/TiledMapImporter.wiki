##Importer Class

The Importer class contains the methods needed to import the Tiled maps and turn them into Map objects.

Namespace: MapImporter

###Syntax
>public class Importer

###Public Constructors
**Name    -   Description**
> None

###Public Fields
**Name    -   Type  -    Description**
> None

###Public Properties
**Name    -   Type  -   Description**
> None

###Public Methods
**Name    -   Type  -   Description**
> `ImportMap(string)`  -  `Map`  -    Creates a Map object from the given file. File can be either in JSON or TMX format.

###Private Methods
**Name    -   Type  -   Description**
> `ReadMapAsJson(string)`  -  `Map`  -    Parses the given text from a JSON file and turns it into a Map object.

> `ReadMapAsTmx(string)`  -  `Map`  -    Parses the given text from a Tmx file and turns it into a Map object

> `ToColor(string)`  -  `Color`  -    Creates a color value from an RGB hex string.

###See Also
[How To: Draw the Map](https://github.com/starfleetcadet75/TiledMapImporter/wiki/How-To:-Draw-the-Map)