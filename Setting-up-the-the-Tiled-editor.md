# What is tiled?
Tiled is free, easy to use and flexible level editor.

[Tiled Page](https://www.mapeditor.org/)

# How to set it up to work with unreal
## Paper2D and Tiled
Thanks to [Epic Games](https://www.epicgames.com/) Paper2d has build-in support for importing of the tile maps made in Tiled, as long as they are saved in .json format with embedded spritesheets
## Setting up
### Working with Tiled
Before starting to use the editor it's important to know that unreal only supports maps with embedded tilesets

1. Create tileset

2.1. You can create tileset using tileset creation function, located in `Edit->New->New Tileset`
![Create tileset for all levels](https://github.com/CreativeMetalCat/Pictures/blob/main/unrael_tileset_tut.png)

2.2. Or you can 

![for this map](https://github.com/CreativeMetalCat/Pictures/blob/main/unrael_tileset_tut2.png)
### It is important to embed any sprite sheet you are using
![embed the set](https://github.com/CreativeMetalCat/Pictures/blob/main/unrael_tileset_tut3.png)

2. Save your map as json file
Even though on this image it shows .csv file 

![map settings](https://github.com/CreativeMetalCat/Pictures/blob/main/unrael_tileset_tut4.png)

in the `Save As` menu you need to select `.json`

![json](https://github.com/CreativeMetalCat/Pictures/blob/main/unrael_tileset_tut5.png)

## Importing
Importing the tile maps is as easy as dragging and dropping the map file in unreal. If it asks if you want to override the files -> click yes
### Few rules
* TileMaps are imported into maps folder
* If you import TileMap add your `.json` files to source folder. 

Location for `.json` file is `RPG\Source\TileMapSource\`

Path must me same as in `Maps` folder of the project - So if your map is located in `Maps/Demo/Map.uasset`, for `.json` file  it should be `RPG\Source\TileMapSource\Demo\Map.json`
* If you are importing maps that share tilesets then you need to replace the references(so that they all would use one file, that will help with saving space)
For that 
1. Select all of the tilesets you need
2. Right click
3. Go to `Asset Actions`-> `Replace References`

![the option](https://github.com/CreativeMetalCat/Pictures/blob/main/unrael_tileset_tut6.png)

4. Select asset that you want to be the asset that will be left in game(rest will be deleted)

![asset](https://github.com/CreativeMetalCat/Pictures/blob/main/unrael_tileset_tut7.png)
There is no need to only do that with files that are in the same folder, you can import them and then replace with assets from `Assets` folder
## Updating the file
Currently unreal doesn't support updating tilemaps like other assets, by just clicking reimport button 

What you have to do
1. Name your file like that `<some map name>v2.json`
2. Import that same way as before
3. Replace references same way as with tilesets 
4. Rename it to what it was before
