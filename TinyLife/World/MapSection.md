# [MapSection](./MapSection.md)

Namespace: [TinyLife]() > [World]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./MapSection.md)

## Summary
A map section is a small area in a [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/MapSection.md) that actually contains the area's objects.  A map section is always [Size](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/MapSection.md)x[Size](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/MapSection.md) tiles large.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| MapSection ( [`Map`](./Map.md), [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | Creates a new map section on the given map, with the given section position.  Also fills this map's tile array with the Grass tile. | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| SectionPos | The position, in section coordinates, of this section on the map. | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Pos | The position, in tile coordinates, of this section's top left corner. | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| RemoveOutdatedRooms (  ) | Removes all outdated rooms on this map.  This is called by [Boolean)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map/AddWall(TinyLife/World/Wall,System/Boolean).md) and a few other methods. | 
| Update ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan), [`GameSpeed`](./../GameSpeed.md) ) | Updates this map section and all of the objects on it | 
| Validate (  ) | This method is called when this object is loaded from disk.  When called on a map section, each of its [MapObject](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) instances is validated. | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Size | The constant size of each map section.  This value is set to 8. | 


