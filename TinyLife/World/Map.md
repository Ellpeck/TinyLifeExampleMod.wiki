# [Map](./Map.md)

Namespace: [TinyLife]() > [World]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./Map.md)

## Summary
A map holds all of the data about a city, like its tiles, its objects and its roads.  A map is split into [MapSection](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/MapSection.md) objects which allows faster retrieval of objects in an area.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Map ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String), [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | Creates a new map with the given name and size | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Name | The name of this map | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Size | The size in tiles that this map has.  This is always [SizeInSections](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map.md) multiplied by [Size](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/MapSection.md). | 
| SizeInSections | The size, in sections (not tiles) that this map has | 
| StaticVersion | The static version of this map.  When a new save file is created, a static version of each map is loaded and used as the save file's basis.  If the static version of the save file is newer, their save file is updated to the new static map version, which causes all non-lot objects to be copied to the saved map. | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| AddHousehold ( [`Lot`](./Lot.md), [`Person`](./Map.md)[] ) | Adds a new household to this map by calling the [Household](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Household.md) constructor. | 
| AddLot ( [`Rectangle`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Rectangle) ) | Adds a new lot with the given area to this map's lots | 
| AddObject ( [`MapObject`](./../Objects/MapObject.md) ) | Adds the given object to this map.  Note that, if the object's [Id](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) is already present on this map, this method will cause an exception. | 
| AddRoad ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | Adds a road to the map at the given position.  This doesn't actually add the road tiles, but it notifies the pathfinder that there is a road center at this location. | 
| AddRoof ( [`Roof`](./Roof.md) ) | Adds the given roof to this map | 
| AddWall ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | Adds the given wall to the given position. | 
| AddWall ( [`Wall`](./Wall.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | Adds the given wall to the given position.  Optionally, the [Room](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Room.md) related to that wall is re-calculated. | 
| Draw ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | Draws this map and all of its objects.  Note that drawing in this manner uses multiple [RenderTarget2D](https://github.com/hargitomi97/sigstat/blob/master/docs/md/Microsoft/Xna/Framework/Graphics/RenderTarget2D.md) objects, for things like the ground and the lightmaps. | 
| GetClosestEmptyTile ( [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | Returns the position of the closest tile that is empty.  An empty tile is a tile that has no [MapObject](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) instances on it. | 
| GetClosestRoad ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32) ) | Returns the clost road marker to the given position, keeping the given radius in mind. | 
| GetClosestSidewalk ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2) ) | Returns the closest sidewalk position to the given road position.  A sidewalk is a tile whose name starts with "Concrete" that is [RoadRadius](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map.md)+1 tiles away from the road marker.  Note that the road position must have [Point)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map/IsRoad(Microsoft/Xna/Framework/Point).md) return true for it. | 
| GetDeadPerson ( [`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid) ) | Returns a dead [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) with the given [Guid](https://github.com/hargitomi97/sigstat/blob/master/docs/md/System/Guid.md) id | 
| GetDepth ( [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | Gets the depth that should be used for drawing an object at the given tile position | 
| GetHousehold ( [`Person`](./../Objects/Person.md) ) | Returns the household that the given [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) lives in | 
| GetHousehold ( [`Lot`](./Lot.md) ) | Returns the household that lives on the given [Lot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md) | 
| GetHouseholds (  ) | Returns a set of all of the [Household](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Household.md) instances that live on this map | 
| GetLot ( [`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid) ) | Returns the lot with the given id on this map.  The returned lot's [Id](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md) will equal the given id. | 
| GetLot ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | Returns the lot that is present at the given position.  The lot returned will always have its [Area](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md) contain the passed position. | 
| GetLots (  ) | Returns a set of all of the [Lot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md) objects on this map | 
| GetObject ( [`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid) ) | Returns the object with the given id of the given type.  If there is no object with that id, or its type does not match, null is returned. | 
| GetObjects ( [`RectangleF`](./Map.md) ) | Returns a set of objects that are present in the given area. | 
| GetPathCost ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | Returns the cost to pathfind from the given current position to the given next position.  Note that, for this method to return a proper result, `nextPos` has to be directly or diagonally adjacent to `currPos`. | 
| GetPeople (  ) | Returns all of the [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) objects that are on this map | 
| GetRoads (  ) | Returns a set of all of the road markers on this map | 
| GetRoof ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | Gets a [Roof](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Roof.md) whose area contains the given position | 
| GetRoom ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | Returns the room that the given position is contained in | 
| GetSection ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | Returns the [MapSection](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/MapSection.md) at the given tile position | 
| GetSections ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32) ) | Returns a set of sections that are contained in (or intersect with) the given area | 
| GetSections ( [`RectangleF`](./Map.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32) ) | Returns a set of sections that are contained in (or intersect with) the given area | 
| GetTile ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | Returns the tile at the given position on this map | 
| GetWallBetween ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | Returns the wall between the `pos` and `secondPos`.  A wall is between two positions if its [Positions](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) are exactly those two positions, ignoring their order. | 
| IsFreeSpot ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | Returns whether or not the given position on the given map is free for a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) to stand in | 
| IsInBounds ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | Returns whether the given position is in bounds of this map's [Size](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map.md) | 
| IsInSectionBounds ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | Returns whether the given section position is in bounds of this map's [SizeInSections](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map.md). | 
| IsRoad ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | Returns whether the given position contains a road.  This doesn't query road tiles, but it queries for road markers added by [Point)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map/AddRoad(Microsoft/Xna/Framework/Point).md). | 
| MarkDirtyForPathfinding ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | Marks the given position dirty for pathfinding purposes.  When a path is found again close to this position, its cost ([Point)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map/GetPathCost(Microsoft/Xna/Framework/Point,Microsoft/Xna/Framework/Point).md)) will be re-calculated.  This method is called by [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) when it is placed for removed. | 
| PlaySound ( [`SoundEffect`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.SoundEffect), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | Plays a sound at the given location (in world space) statically.  If the sound should move while being played, use [Boolean)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map/PlaySound(Microsoft/Xna/Framework/Audio/SoundEffect,Microsoft/Xna/Framework/Audio/AudioEmitter,System/Single,System/Single,System/Boolean).md) instead.  Note that the returned [SoundEffectInstance](https://github.com/hargitomi97/sigstat/blob/master/docs/md/Microsoft/Xna/Framework/Audio/SoundEffectInstance.md) does not need to be disposed when it is finished playing. | 
| PlaySound ( [`SoundEffect`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.SoundEffect), [`AudioEmitter`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Audio.AudioEmitter), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | Plays a sound at the given location (in world space) with the given [AudioEmitter](https://github.com/hargitomi97/sigstat/blob/master/docs/md/Microsoft/Xna/Framework/Audio/AudioEmitter.md), whose [Position](https://github.com/hargitomi97/sigstat/blob/master/docs/md/Microsoft/Xna/Framework/Audio/AudioEmitter.md) can be updated by the caller (in screen space).  If the sound should move in a static locatdion, use [Boolean)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map/PlaySound(Microsoft/Xna/Framework/Audio/SoundEffect,Microsoft/Xna/Framework/Vector2,System/Single,System/Single,System/Boolean).md) instead.  Note that the returned [SoundEffectInstance](https://github.com/hargitomi97/sigstat/blob/master/docs/md/Microsoft/Xna/Framework/Audio/SoundEffectInstance.md) does not need to be disposed when it is finished playing. | 
| RemoveHousehold ( [`Household`](./Household.md) ) | Removes the given household from this map | 
| RemoveLot ( [`Lot`](./Lot.md) ) | Removes the given lot from this map's lots | 
| RemoveObject ( [`MapObject`](./../Objects/MapObject.md) ) | Removes the given object from this map and its underlying [MapSection](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/MapSection.md).  This also calls [OnRemoved](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject/OnRemoved.md). | 
| RemoveRoof ( [`Roof`](./Roof.md) ) | Removes the given [Roof](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Roof.md) from this map | 
| RemoveWall ( [`Wall`](./Wall.md) ) | Removes the given wall from the map | 
| SetTile ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point), [`Tile`](./Tile.md) ) | Sets the tile at the given position to the given tile | 
| Update ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan), [`GameSpeed`](./../GameSpeed.md) ) | Updates this map, its [MapSection](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/MapSection.md) objects and its [Household](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Household.md)s. | 
| Validate (  ) | This method is called when this object is loaded from disk.  When called on a map, each [MapSection](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/MapSection.md) is validated, and roads and rooms are generated. | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| RoadRadius | This field holds the radius that roads are required to have (in road tiles) excluding the center dotted line tiles.  It is set to 2. | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| LoadStaticMap ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String) ) | Loads a static map with the given name from the game's content directory.  Note that the map is not validated ([Validate](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map/Validate.md)). | 


