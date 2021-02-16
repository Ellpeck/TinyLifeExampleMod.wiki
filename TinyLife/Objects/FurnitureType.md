# [FurnitureType](./FurnitureType.md)

Namespace: [TinyLife]() > [Objects]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./FurnitureType.md), [IPricedObject](./../World/IPricedObject.md)

## Summary
A furniture type is basically a blueprint for [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) objects.  Each furniture type can create a furniture instance and the type's data will be transferred to the instance.  Furniture types are automatically listed in the [FurnitureTool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/FurnitureTool.md) if registered using [TypeSettings)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType/Register(TinyLife/Objects/FurnitureType/TypeSettings).md).

## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Textures | The textures that this furniture type has.  Each texture is automatically loaded based on the registered [DataTextureAtlas](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Data/DataTextureAtlas.md) instances.  If a furniture type has multiple [ColorMap](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType/TypeSettings.md) entries (or multiple [ColorSchemes](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType/TypeSettings.md)), additional texture regions will automatically be created to the right of the original texture region. | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| ReferenceTexture | A reference texture that is used for visual size calculations. Always returns the first available texture of [DefaultRotation](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType/TypeSettings.md) in [Textures](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md) | 
| Rotations | The valid rotations that this furniture has, which are automatically determined based on the available [Textures](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md) | 
| Settings | This furniture type's settings | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| AreWallsInTheWay ( [`Map`](./../World/Map.md), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Direction2`](./FurnitureType.md) ) | Returns whether or not there would be walls in the way if this furniture type was placed at the given position with the given rotation | 
| Construct ( [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[], [`Map`](./../World/Map.md), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid)> ) | Constructs a new [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) object from this furniture type | 
| DrawLayers ( [`Map`](./../World/Map.md), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Direction2`](./FurnitureType.md), [`TextureRegion`](./FurnitureType.md)[], [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[], [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Furniture`](./Furniture.md), [`ObjectSpot`](./ObjectSpot.md), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Color`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color)>, [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | Draws the furniture type with the given data | 
| GetBestRotation ( [`Direction2`](./FurnitureType.md) ) | Returns a [Direction2](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Misc/Direction2.md) that is closest to `goal`, but that this object is allowed to have.  The return value is guaranteed to be contained in [Rotations](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md) and have the same verticality as `goal`, or be the same value. | 
| GetColumns ( [`Direction2`](./FurnitureType.md) ) | Returns the amount of columns that this furniture should be drawn in, based on the given rotation. | 
| GetPrice (  ) |  | 
| GetSize ( [`Direction2`](./FurnitureType.md) ) | Returns the [Size](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType/TypeSettings.md) of this furniture type, modified based on the given rotation. | 
| GetWallsInTheWay ( [`Map`](./../World/Map.md), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Direction2`](./FurnitureType.md) ) | Returns a set of walls that would be in the way if this furniture type was placed at the given position with the given rotation | 
| HasCategory ( [`ObjectCategory`](./ObjectCategory.md) ) | Returns whether this type's [Settings](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md) have any of the supplied [ObjectCategory](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ObjectCategory.md) values | 
| SlotIntoActionSpot ( [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Direction2`](./FurnitureType.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32), out [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), out [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single) ) | A helper method that modifies `depthPos` and `depthOffset` so that they can be used for depth calculations that will make an object look as if it was slotted into the given action spot | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Book |  | 
| CountryFence |  | 
| CustomPainting |  | 
| EmptyPlate |  | 
| FoodPlate |  | 
| GrassPatch |  | 
| Gravestone |  | 
| Hedge |  | 
| LongDinnerTable |  | 
| Mailbox |  | 
| MapleTree |  | 
| ModernBed |  | 
| ModernComputer |  | 
| ModernFridge |  | 
| ModernSingleBed |  | 
| ModernSink |  | 
| ModernStove |  | 
| ModernTv |  | 
| PaintBrush |  | 
| Pot |  | 
| PotPlant |  | 
| PreparedFood |  | 
| Puddle |  | 
| SimpleBench |  | 
| SimpleBookshelf |  | 
| SimpleChair |  | 
| SimpleCounter |  | 
| SimpleDesk |  | 
| SimpleDrawer |  | 
| SimpleEasel |  | 
| SimpleShower |  | 
| SimpleToilet |  | 
| SmallBush |  | 
| SmallMirror |  | 
| SmallPlant |  | 
| Spanner |  | 
| Sponge |  | 
| SquareDinnerTable |  | 
| Types | A list of all available furniture types. Register furniture types using [TypeSettings)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType/Register(TinyLife/Objects/FurnitureType/TypeSettings).md). | 
| UnpreparedFood |  | 
| YarnBox |  | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| DrawColumns ( [`Map`](./../World/Map.md), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Direction2`](./FurnitureType.md), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`TextureRegion`](./FurnitureType.md), [`Color`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Furniture`](./Furniture.md), [`ObjectSpot`](./ObjectSpot.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | Draws the given texture region in columns, which allows for depth calculation in isometric view to be possible.  Bigger objects, including all furniture, are drawn in this matter. | 
| GetCoveredTiles ( [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | Returns a rectangle that contains all of the tiles which intersect with the furniture when placed at the given position, with the given size. | 
| GetTexture ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String) ) | Returns a [TextureRegion](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Textures/TextureRegion.md) with the given name, based on all of the textures in the base game and all [GetCustomFurnitureTextures](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Mods/Mod/GetCustomFurnitureTextures.md) textures. | 
| GetTextures ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32) ) | Create a dictionary of textures for all [Adjacent](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Misc/Direction2Helper.md) directions that have a texture registered for them.  Textures are gathered using [GetCustomFurnitureTextures](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Mods/Mod/GetCustomFurnitureTextures.md), and textures need to be suffixed with the direction's string to be recognized.  This method is used for furniture of all kinds. | 
| Register ( [`TypeSettings`](./FurnitureType.md) ) |  | 
| SlotIntoObjectSpot ( [`Furniture`](./Furniture.md), [`ObjectSpot`](./ObjectSpot.md), [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), out [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), out [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | A helper method that modifies `depthPos` and `drawSize` to make an object look like it is slotted into the given [ObjectSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ObjectSpot.md) | 


