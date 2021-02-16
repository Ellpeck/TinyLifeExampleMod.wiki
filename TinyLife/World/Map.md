# [Map](./Map.md)

Namespace: [TinyLife]() > [World]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./Map.md)


## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Map ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String), [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) |  | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Name |  | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Size |  | 
| SizeInSections |  | 
| StaticVersion |  | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| AddHousehold ( [`Lot`](./Lot.md), [`Person`](./Map.md)[] ) |  | 
| AddLot ( [`Rectangle`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Rectangle) ) |  | 
| AddObject ( [`MapObject`](./../Objects/MapObject.md) ) |  | 
| AddRoad ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) |  | 
| AddRoof ( [`Roof`](./Roof.md) ) |  | 
| AddWall ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) |  | 
| AddWall ( [`Wall`](./Wall.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) |  | 
| Draw ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) |  | 
| GetClosestEmptyTile ( [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) |  | 
| GetClosestRoad ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32) ) |  | 
| GetClosestSidewalk ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2) ) |  | 
| GetDeadPerson ( [`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid) ) |  | 
| GetDepth ( [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) |  | 
| GetHousehold ( [`Person`](./../Objects/Person.md) ) |  | 
| GetHousehold ( [`Lot`](./Lot.md) ) |  | 
| GetHouseholds (  ) |  | 
| GetLot ( [`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid) ) |  | 
| GetLot ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) |  | 
| GetLots (  ) |  | 
| GetObject ( [`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid) ) |  | 
| GetObjects ( [`RectangleF`](./Map.md) ) |  | 
| GetPathCost ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) |  | 
| GetPeople (  ) |  | 
| GetRoads (  ) |  | 
| GetRoof ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) |  | 
| GetRoom ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) |  | 
| GetSection ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) |  | 
| GetSections ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32) ) |  | 
| GetSections ( [`RectangleF`](./Map.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32) ) |  | 
| GetTile ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) |  | 
| GetWallBetween ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) |  | 
| IsFreeSpot ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) |  | 
| IsInBounds ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) |  | 
| IsInSectionBounds ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) |  | 
| IsRoad ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) |  | 
| MarkDirtyForPathfinding ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) |  | 
| PlaySound ( [`SoundEffect`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.SoundEffect), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) |  | 
| PlaySound ( [`SoundEffect`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.SoundEffect), [`AudioEmitter`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.AudioEmitter), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) |  | 
| RemoveHousehold ( [`Household`](./Household.md) ) |  | 
| RemoveLot ( [`Lot`](./Lot.md) ) |  | 
| RemoveObject ( [`MapObject`](./../Objects/MapObject.md) ) |  | 
| RemoveRoof ( [`Roof`](./Roof.md) ) |  | 
| RemoveWall ( [`Wall`](./Wall.md) ) |  | 
| SetTile ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), [`Tile`](./Tile.md) ) |  | 
| Update ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan), [`GameSpeed`](./../GameSpeed.md) ) |  | 
| Validate (  ) |  | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| RoadRadius |  | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| LoadStaticMap ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String) ) |  | 


