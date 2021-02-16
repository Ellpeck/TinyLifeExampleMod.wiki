# [LotType](./LotType.md)

Namespace: [TinyLife]() > [World]()

Assembly: Tiny Life.dll

## Summary
A lot type is data for a [Lot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md) that determines the required furniture on the lot as well as whether the lot is residential or not.  Additionally, custom lot types can define different reasons and interactions for [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) objects to visit lots of the type.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| LotType ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [Func](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3)\<[`Lot`](./Lot.md), [`Person`](./../Objects/Person.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)>, [`ValueTuple`](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple-2)[]\<[`FurnitureType`](./../Objects/FurnitureType.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)> ) |  | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| GetVisitPriority | A function that returns, for a [Lot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Lot.md) with this lot type, and a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) trying ot visit the lot, how likely it is for the lot to be chosen.  The higher the return value is, the more likely it is for this lot to be chosen.  For reference, the "Park" lot type always returns 200. | 
| IsResidential | Whether this lot is residential.  A residential lot is one that [Household](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Household.md)s can move into. | 
| Name | The name of this lot type | 
| RequiredFurniture | A set of furniture that is required on the lot.  Each entry determines the [FurnitureType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md) required, as well as the amount of that item that is required on the lot. | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Types | A registry for all [LotType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/LotType.md) objects that the game and mods define | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Register ( [`LotType`](./LotType.md) ) | Registers a new lot type to the [Types](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/LotType.md) registry | 


