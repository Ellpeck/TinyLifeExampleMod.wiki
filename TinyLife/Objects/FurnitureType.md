# [FurnitureType](./FurnitureType.md)

Namespace: [TinyLife]() > [Objects]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./FurnitureType.md), [IPricedObject](./../World/IPricedObject.md)


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Textures |  | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| ReferenceTexture |  | 
| Rotations |  | 
| Settings |  | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| AreWallsInTheWay ( [`Map`](./../World/Map.md), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Direction2`](./FurnitureType.md) ) |  | 
| Construct ( [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[], [`Map`](./../World/Map.md), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid)> ) |  | 
| DrawLayers ( [`Map`](./../World/Map.md), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Direction2`](./FurnitureType.md), [`TextureRegion`](./FurnitureType.md)[], [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[], [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Furniture`](./Furniture.md), [`ObjectSpot`](./ObjectSpot.md), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Color`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color)>, [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) |  | 
| GetBestRotation ( [`Direction2`](./FurnitureType.md) ) |  | 
| GetColumns ( [`Direction2`](./FurnitureType.md) ) |  | 
| GetPrice (  ) |  | 
| GetSize ( [`Direction2`](./FurnitureType.md) ) |  | 
| GetWallsInTheWay ( [`Map`](./../World/Map.md), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Direction2`](./FurnitureType.md) ) |  | 
| HasCategory ( [`ObjectCategory`](./ObjectCategory.md) ) |  | 
| SlotIntoActionSpot ( [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Direction2`](./FurnitureType.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32), out [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), out [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single) ) |  | 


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
| Types |  | 
| UnpreparedFood |  | 
| YarnBox |  | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| DrawColumns ( [`Map`](./../World/Map.md), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Direction2`](./FurnitureType.md), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`TextureRegion`](./FurnitureType.md), [`Color`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Furniture`](./Furniture.md), [`ObjectSpot`](./ObjectSpot.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) |  | 
| GetCoveredTiles ( [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) |  | 
| GetTexture ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String) ) |  | 
| GetTextures ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32) ) |  | 
| Register ( [`TypeSettings`](./FurnitureType.md) ) |  | 
| SlotIntoObjectSpot ( [`Furniture`](./Furniture.md), [`ObjectSpot`](./ObjectSpot.md), [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), out [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), out [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) |  | 


