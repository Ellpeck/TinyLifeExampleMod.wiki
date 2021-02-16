# [AbstractSpot](./AbstractSpot.md)

Namespace: [TinyLife]() > [Objects]()

Assembly: Tiny Life.dll

## Summary
An [AbstractSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/AbstractSpot.md) is a base class for [ObjectSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ObjectSpot.md) and [ActionSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ActionSpot.md).

## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Group | The groups that this spot has, which is interpreted as a bit flag.  Two action spots with overlapping groups ((g1 AND g2) != 0) cannot both be occupied by two different people.  This is used by things lke [ModernBed](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md) to stop people from sitting on a side there someone is already sleeping.  By default, this is set to 0, meaning there is no group set. | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| YOffset | The offset on the visual y axis that the [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) or [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) slotted into this spot should render with | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| DoGroupsOverlap ( [`AbstractSpot`](./AbstractSpot.md) ) | Returns whether the passed [AbstractSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/AbstractSpot.md)'s [Group](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/AbstractSpot.md) and this spot's Group overlap.  Two overlapping groups are groups for which (g1 AND g2) != 0. | 
| GetLocation ( [`Furniture`](./Furniture.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | Returns the location that this spot has in world space, based on the given [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) and its position and rotation. | 
| GetValidDirections ( [`Direction2`](./AbstractSpot.md) ) | Returns the [ValidDirections](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/AbstractSpot.md) of this spot, but rotated by the given [Direction2](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Misc/Direction2.md). | 


