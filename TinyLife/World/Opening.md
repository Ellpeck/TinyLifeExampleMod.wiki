# [Opening](./Opening.md)

Namespace: [TinyLife]() > [World]()

Assembly: Tiny Life.dll

Implements [IPricedObject](./IPricedObject.md)

## Summary
An opening is some sort of extrusion in a [Wall](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md), like a window or a door.  Openings are created from their underlying [OpeningType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/OpeningType.md).

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Opening ( [`OpeningType`](./OpeningType.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32) ) | Creates a new opening from the given opening type and color | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Color | The index of the [OpeningType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/OpeningType.md)'s [ColorScheme](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/OpeningType.md) that this opening instance has | 
| Type | The [OpeningType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/OpeningType.md) that this opening has | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| CanWalkThrough (  ) | Returns whether a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) is able to walk through a [Wall](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) that has this opening.  This returns true for [Door](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Door.md) and false for [Opening](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Opening.md). | 
| GetPrice (  ) |  | 


