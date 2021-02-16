# [ObjectSpot](./ObjectSpot.md)

Namespace: [TinyLife]() > [Objects]()

Assembly: Tiny Life.dll

## Summary
An object spot is a [AbstractSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/AbstractSpot.md) extension that is used by [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) to declare a location that another [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) object can be slotted into.  This behavior is used for things like plates on counters, flower pots on bedside tables etc.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| ObjectSpot ( [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Predicate`](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1)\<[`FurnitureType`](./FurnitureType.md)>, [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Direction2`](./ObjectSpot.md)[] ) | Creates a new object spot with the given settings | 
| ObjectSpot ( [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Predicate`](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1)\<[`FurnitureType`](./FurnitureType.md)>, [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Direction2`](./ObjectSpot.md)[] ) | Creates a new object spot with the given settings | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| IsFurnitureAllowed | A predicate that determines if the given [FurnitureType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md) is allowed to be put into this object spot | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| GetContents ( [`Furniture`](./Furniture.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | Returns the [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) objects that are currently slotted into this spot | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| CounterSpots ( [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | A helper method to create a set of [ObjectSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ObjectSpot.md) instnaces for counters and stoves.  The resulting set contains a single object spot for [SmallObject](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ObjectCategory.md) and [CounterObject](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ObjectCategory.md) object, or [PreparedFood](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md) and [Pot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md) if `stove` is true. | 
| TableSpots ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point) ) | A helper method to create a set of [ObjectSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ObjectSpot.md) instances for a table of the given size.  The resulting set of object spots will have spots for [Chair](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ObjectCategory.md) objects on each side as well as [SmallObject](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ObjectCategory.md) objects on each tile position. | 


