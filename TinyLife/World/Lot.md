# [Lot](./Lot.md)

Namespace: [TinyLife]() > [World]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./Lot.md), [IPricedObject](./IPricedObject.md)

## Summary
A lot is a designated area in the world (created using the [LotTool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/LotTool.md)).  In the way it works, it acts similarly to a small [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map.md), allowing the retrieval of various object types only in its designated area.  A lot has a [LotType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/LotType.md), which determines what things can be done on the lot.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Lot ( [`Map`](./Map.md), [`Rectangle`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Rectangle) ) | Creates a new lot on the given map with the given area | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Area | The area in the world that this lot occupies | 
| Id | The unique id of this lot.  This is randomly generated when the lot is first added to the world, and then persists across savings to disk. | 
| Name | The name of this lot, as set by the player in build mode | 
| Type | The [LotType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/LotType.md) that this lot has.  This value defaults to the "Residential" lot type. | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Household | The household that is currently occupying this [Lot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md).  This can only be non-null if the [Type](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md) has [IsResidential](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/LotType.md) set to true. | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| AreRequirementsMet (  ) | Returns whether this lot [Type](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md)'s [RequiredFurniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/LotType.md) requirements are currently met | 
| CanImport ( [`ExportedLot`](./ExportedLot.md) ) | A method that calculates whether the given [ExportedLot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/ExportedLot.md) can be imported.  A lot can be imported if the [Household](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md) has enough money, and if this lot's [Area](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md) is greater than or equal to the exported lot's area. | 
| CanMove ( [`Direction2`](./Lot.md) ) | Returns whether or not the entire lot can be moved in the given direction.  The decision is based on this lot's [GetCoveredArea](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot/GetCoveredArea.md) and its [Area](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md). | 
| Export (  ) | Exports this lot's data, including all of its [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md), [Wall](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) and [Roof](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Roof.md) obejects and its [Tile](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Tile.md) ground.  Note that this does not change the lot itself, as it doesn't remove or add anything to it. | 
| GetCoveredArea (  ) | Returns a [RectangleF](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Misc/RectangleF.md) that represents the area that this lot actually covers.  The area covered by this lot is always bounded by its [Area](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md), but will be smaller if there are fewer objects on the lot. | 
| GetFrontDoor (  ) | Returns the [Wall](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) that this lot's front door is located in.  The front door is the door that is closest to this lot's [Mailbox](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md) that also connects a non-room (the outside) to a room (the inside). | 
| GetHomeLocation ( [`Person`](./../Objects/Person.md) ) | Returns the home location of the given [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) on this lot.  The home position is the position of the front door on a residential lot ([IsResidential](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/LotType.md)) or the closest border position to the passed [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) otherwise. | 
| GetObjects (  ) | Returns the set of all of the [MapObject](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) instances on this lot's map that are contained in this lot's [Area](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md). | 
| GetPrice (  ) |  | 
| GetRoofs (  ) | Returns a set of all of the [Roof](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Roof.md) instances on this lot's map that are contained in this lot's [Area](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md) | 
| GetWalls (  ) | Returns a set of all of the [Wall](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) instances on this lot's map that are contained in this lot's [Area](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md) | 
| Import ( [`ExportedLot`](./ExportedLot.md) ) | Imports the given [ExportedLot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/ExportedLot.md) onto this lot.  Note that everything that was previously on this lot will be removed (and the money will be returned to this lot's [Household](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md)).  Also note that the [Household](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md) stays the same, and all tiles outside of the exported lot's area (if it is smaller) are replaced with Grass. | 
| Move ( [`Direction2`](./Lot.md) ) | Move the entire lot in the given direction (by one tile).  Note that [Direction2)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot/CanMove(MLEM/Misc/Direction2).md) is not called internally. | 
| Validate ( [`Map`](./Map.md) ) |  | 


