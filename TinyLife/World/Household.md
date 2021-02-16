# [Household](./Household.md)

Namespace: [TinyLife]() > [World]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./Household.md)

## Summary
A household is a set of [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) instances that live together on the same [Lot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Household.md)

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Household ( [`Map`](./Map.md), [`Lot`](./Lot.md) ) | Creates a new household on the given map and lot | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| ClothesStorage | This household's clothing storage, which is a set of [WornClothes](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/WornClothes.md) that are not currently being worn by any members, but that are owned by this household | 
| FurnitureStorage | This household's furniture storage, which is a set of [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) items that are not placed, but owned by this household | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| IsCurrent | A property that indicates whether or not this household is the same as [CurrentHousehold](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GameImpl.md) | 
| Lot | The [Lot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Household.md) that this household lives on.  For exported households, this might be null. | 
| Members | The [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) instances that are members of this household | 
| Money | The money that this household has, rounded by two digits after the decimal point | 
| Name | The name of this household.  The name of a household is the [LastName](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) that most people in this household have. | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Add ( [`Person`](./../Objects/Person.md) ) | Adds the given person to this household | 
| Export (  ) | Exports this household's data into an [ExportedHousehold](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/ExportedHousehold.md), which can be saved to disk independently of the [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map.md) that this household is on. | 
| GetAverageFriendshipTo ( [`Person`](./../Objects/Person.md) ) | Returns the average friendship level that the given [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) has with members of this lot.  This method returns an averaged value of the [FriendLevel](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md) that this person has towards each member of this lot. | 
| HasMember ( [`Person`](./../Objects/Person.md) ) | Returns whether the given person is a part of this household | 
| HasMember ( [`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid) ) | Returns whether the given person [Id](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) is a part of this household | 
| Import ( [`ExportedHousehold`](./ExportedHousehold.md) ) | Imports the given [ExportedHousehold](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/ExportedHousehold.md) into this household.  Note that existing [Members](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Household.md) are not removed or replaced beforehand. | 
| IsLotVisible ( [`Lot`](./Lot.md) ) | Returns whether the given lot is considered visible to this household  Note that passing this household's [Lot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Household.md) will always cause this method to return true. | 
| MarkLotNonVisible ( [`Lot`](./Lot.md) ) | Marks a lot non-visible if it's currently visible. | 
| MarkLotVisible ( [`Lot`](./Lot.md) ) | Marks the given lot as visible for members of this household.  [Lot)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person/VisitLot(TinyLife/World/Lot).md) should be used in favor of this method in most cases.  By default, visibility lasts for 30 seconds of real time. | 
| Remove ( [`Person`](./../Objects/Person.md) ) | Removes the given person from this household, if they're part of it | 
| Update ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan), [`GameSpeed`](./../GameSpeed.md) ) | Updates this household, ticking down the lot visibility times | 
| Validate ( [`Map`](./Map.md) ) |  | 


