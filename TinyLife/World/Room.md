# [Room](./Room.md)

Namespace: [TinyLife]() > [World]()

Assembly: Tiny Life.dll

## Summary
A room is an area on a [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Room.md) that is surrounded by [Wall](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) objects

## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Center | The position that is considered to be the center of this room.  This is the average of all of its covered [Tiles](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Room.md), and the [MapSection](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/MapSection.md) that this room is on is determined by this value. | 
| CoveredSections | A set of [MapSection](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/MapSection.md) instances that are covered by this room | 
| Map | The map that this room is on | 
| Tiles | A set of [Point](https://github.com/hargitomi97/sigstat/blob/master/docs/md/Microsoft/Xna/Framework/Point.md) positions on the [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Room.md) that are contained in this room | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| GetConnectedRooms (  ) | Returns a set of [Room](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Room.md) objects which are connected to this room.  A connected room is a room that is directly adjacent, and that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can walk into through an [Opening](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Opening.md). | 
| GetDecorativeRating (  ) | Returns the combined decorative rating of all of the [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) in this room.  This method uses the [DecorativeRating](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType/TypeSettings.md) function. | 
| GetObjects (  ) | Returns all of the [MapObject](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) instances that are contained in this room | 
| GetWalls ( [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | Returns all of the [Wall](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) instances that are border walls or internal walls of this room.  An internal wall is a wall for which both sides are contained in the room, rather than just one. | 
| IsFullyRoofed (  ) | Returns whether or not this room has a [Roof](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Roof.md) on all of its [Tiles](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Room.md) | 
| IsSameRoom ( [`ICollection`](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1)\<[`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point)> ) | Returns whether this room has the same covered [Tiles](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Room.md) as the given collection | 
| Validate (  ) | This method is called when this object is loaded from disk. | 


