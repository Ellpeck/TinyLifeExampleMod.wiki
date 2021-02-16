# [TalkAction](./TalkAction.md)

Namespace: [TinyLife]() > [Actions]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./TalkAction.md)

## Summary
TalkAction is a generic social action with a set of pre-defined parameters.  Things like [PersonalityType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/PersonalityType.md) and [Charisma](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/SkillType.md) automatically influence this interaction's [FriendshipGain](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/TalkAction/TalkSettings.md) and [GoBadlyChance](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/TalkAction/TalkSettings.md).  [TalkSettings)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/TalkAction/Create(System/String,System/Func{TinyLife/Objects/Person,System/Int32},TinyLife/Actions/TalkAction/TalkSettings).md) should be used to create a talk action.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| TalkAction ( [`ActionType`](./ActionType.md), [`ActionInfo`](./ActionInfo.md) ) |  | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| OnCompleted ( [`CompletionType`](./TalkAction.md) ) |  | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Create ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String), [`Func`](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2)\<[`Person`](./../Objects/Person.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)>, [`TalkSettings`](./TalkAction.md) ) |  | 


