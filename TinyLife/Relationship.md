# [Relationship](./Relationship.md)

Namespace: [TinyLife]()

Assembly: Tiny Life.dll

## Summary
A relationship is a connection between two [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) objects.  It should be noted that a relationship is not always the same between a person and the linked [OtherPerson](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md).  What this means is that A can have a good relationship to B, but B can have a less good relationship to A.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Relationship ( [`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid) ) | Creates a new relationship to the given other person | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Dating | This value is set to true if this relationship is a romantic relationship | 
| Genealogy | The [GenealogyType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GenealogyType.md) of this relationship.  Note that the genealogy's value works in the following direction: "I am the [Genealogy] of [OtherPerson]".  Note that [OtherPerson](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md) will always have the [GenealogyType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/GenealogyType.md)'s [GenealogyType)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Utilities/Extensions/GetOpposite(TinyLife/GenealogyType).md). | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| DisplayString | An (unlocalized) string that represents a written version of this relationship's status.  If [Dating](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md) is true, the string "Dating" will be returned. Otherwise, [Type](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md) is returned as a string. | 
| FriendLevel | The current amount of friendship points (out of [Max](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md)) that this relationship has.  This value is automatically clamped between -[Max](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md) and [Max](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md). | 
| FriendPercentage | The [FriendLevel](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md) of this relationship, divided by [Max](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md), yielding a percentage between -1 and 1 of how good this friendship is | 
| OtherPerson | The [Guid](https://github.com/hargitomi97/sigstat/blob/master/docs/md/System/Guid.md) of the person that this relationship is linked to | 
| RomanceLevel | The current amount of romance points (out of [Max](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md)) that this relationship has.  This value is automatically clamped between 0 and [Max](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md). | 
| RomancePercentage | The [RomanceLevel](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md) of this relationship, divided by [Max](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md), yielding a percentage between 0 and 1 of how good this relationship's romance level is | 
| Type | The [RelationshipType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/RelationshipType.md) that this relationship has, based on the current [FriendLevel](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md). | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Max | The maximum value that a relationship level can have | 
| PassiveFriendReduction | The amount of points (out of [Max](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md)) that are removed from each relationship's [FriendLevel](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md) each update frame | 
| PassiveRomanceReduction | The amount of points (out of [Max](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md)) that are removed from each relationship's [RomanceLevel](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Relationship.md) each update frame | 


