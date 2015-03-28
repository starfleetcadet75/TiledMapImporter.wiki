##Data Class

Stores the data for each layer. Each layer contains a list of global ids and the data class stores those as a matrix.

Namespace: MapImporter

###Syntax
>public class Data

###Public Constructors
**Name    -   Description**
> `Data(int, int)`  -  Instantiates the new 2d array.

###Public Fields
**Name    -   Type  -    Description**
> None

###Public Properties
**Name    -   Type  -   Description**
> `TileData`  -  `int[,]`  -    Contains the global id at the given indices for a layer.

###Public Methods
**Name    -   Type  -   Description**
> `ChangeTileDataAt(int, int, int)`  -  `void`  -    Changes the global id of the given indices to the new value. 
  
> `GetTileData(int, int)`  -  `int`  -    Returns the global id of the tile at the specified indices. 
  
> `PrintData()`  -  `void`  -    Prints the entire matrix to the console.  

###Private Methods
**Name    -   Type  -   Description**
> None

