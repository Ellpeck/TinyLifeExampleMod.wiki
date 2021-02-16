# [ActionSpot](./ActionSpot.md)

Namespace: [TinyLife]() > [Objects]()

Assembly: Tiny Life.dll

## Summary
An action spot is a [AbstractSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/AbstractSpot.md) extension that is used by [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) to declare a location that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can interact with the furniture at

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| ActionSpot ( [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Direction2`](./ActionSpot.md)[] ) | Creates a new action spot with the given settings | 
| ActionSpot ( [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Direction2`](./ActionSpot.md)[] ) | Creates a new action spot with the given settings | 
| ActionSpot ( [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Direction2`](./ActionSpot.md)[] ) | Creates a new action spot with the given settings | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| CategoryRestriction | The categories that this [ActionSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ActionSpot.md) is restricted to.  This is used by things like [ModernBed](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md) to declare separate spots for sitting on and sleeping on.  By default, this is set to null. | 
| DrawLayer | The layer that a person slotted into this action spot using [Direction2})](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person/OccupyActionSpot(TinyLife/Objects/Furniture,TinyLife/Objects/ActionSpot,System/Boolean,System/Nullable{MLEM/Misc/Direction2}).md) is drawn on.  By default, this is set to 0, meaning it will be drawn on top of the first layer of this furniture. | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| GetFreeDirections ( [`Furniture`](./Furniture.md), [`Person`](./Person.md) ) | Returns a set of [Direction2](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Misc/Direction2.md) values that this spot can be accessed from.  Valid directions will have an empty space that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can stand in, but not necessarily walk to.  The returned value is used by [ObjectCategory)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture/GetFreeActionSpots(TinyLife/Objects/Person,TinyLife/Objects/ObjectCategory).md) and [ObjectCategory)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture/GetFreeActionSpotInfo(TinyLife/Objects/Person,TinyLife/Objects/ObjectCategory).md) to find a location adjacent to this action spot that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can walk to. | 
| GetOccupants ( [`Furniture`](./Furniture.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | Returns a set of the [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) instances that are currently occupying this action spot.  Note that an action spot is also marked as occupied if the person is currently on their way to it. | 


