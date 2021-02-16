# [NeedType](./NeedType.md)

Namespace: [TinyLife]()

Assembly: Tiny Life.dll

## Summary
A need is a desire that a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) can have to a given extent.  To register a custom need type, use [NeedType)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/NeedType/Register(TinyLife/NeedType).md).

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| NeedType ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Func`](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2)\<[`Person`](./Objects/Person.md), [`ActionType`](./Actions/ActionType.md)>, [`Func`](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2)\<[`Person`](./Objects/Person.md), [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan)>, [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single) ) | Instantiates a new need type with the given settings | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Name | The name of this need.  Used for [Localization](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Localization.md) purposes and saving to disk. | 
| NeedLowAction | The [ActionType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionType.md) that is constructed and executed when this need type's [Value](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Need.md) is very low | 
| NeedLowTime | The amount of in-game time that needs to pass until [NeedLowAction](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/NeedType.md) is constructed and enqueued | 
| PassiveReduction | The amount that a need instance's [Value](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Need.md) is reduced by automatically every update frame | 
| SolveImportance | The priority for solving this need over other needs, where higher numbers represent a more urgent need.  This value defaults to 0, meaning it has no special importance. | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Energy |  | 
| Entertainment |  | 
| Hunger |  | 
| Hygiene |  | 
| Social |  | 
| Toilet |  | 
| Types | A list of all of the need types that are currently registered.  Register custom need types using [NeedType)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/NeedType/Register(TinyLife/NeedType).md). | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Register ( [`NeedType`](./NeedType.md) ) | Register the [NeedType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/NeedType.md) specified to the [Types](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/NeedType.md) dictionary | 


