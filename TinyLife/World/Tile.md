# [Tile](./Tile.md)

Namespace: [TinyLife]() > [World]()

Assembly: Tiny Life.dll

Implements [IPricedObject](./IPricedObject.md)

## Summary
A tile is an object on a [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map.md) that represents the covering of the ground (or the ground itself)

## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| BaseName | The name of this type of tile. Whereas [Name](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Tile.md) has the index of its [color](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Tile.md) appended to it, this one is just the type's name. | 
| CanBuy | A field that indicates whether this tile can be bought without the "ShowNonBuyable" cheat enabled | 
| ColorScheme | The color scheme that this tile can have | 
| Icon | The build mode icon for this object, which represents the category / theme / mod that it comes from.  If this value is nonnull, the icon will be displayed in the corner of the build mode button for this object. | 
| Name | The name of this specific tile. This is comprised of the [BaseName](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Tile.md) with the [color](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Tile.md)'s index attached to it. | 
| Natural | A field that indicates whether this tile is considered natural.  A natural tile is a tile that objects with the [NaturalGroundRequired](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ObjectCategory.md) category can be placed on. | 
| PathCostModifier | A field that indicates the "cost" for pathfinding of this tile.  The default modifier is 1, and it should not be set to a value lower than that. | 
| Price | The price of this tile | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Draw ( [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single) ) | Draws this tile at the given position in the world | 
| DrawUi ( [`Element`](./Tile.md), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single) ) | Draws this tile on the given ui element, in ui space | 
| GetPrice (  ) |  | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Height | The height of each tile, in pixels | 
| ReferencePrice | The reference price for tiles.  Since Grass is replaced by Concrete in a newly created room, the two tiles have to cost the same. This is that price.  This value is set to 5. | 
| Tiles | A registry of all tiles that exist in the game and its mods | 
| Width | The width of each tile, in pixels | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Register ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32), [`TextureRegion`](./Tile.md), [`ColorScheme`](./../Utilities/ColorScheme.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`TextureRegion`](./Tile.md) ) | Registers a new tile with the given settings | 


