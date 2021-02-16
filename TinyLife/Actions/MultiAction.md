# [MultiAction](./MultiAction.md)

Namespace: [TinyLife]() > [Actions]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./MultiAction.md)

## Summary
A multi action is an action that can have different actions executed before and/or after itself.  This is quite useful if an action requires a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) to go somewhere to pick up an item etc.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| MultiAction ( [`ActionType`](./ActionType.md), [`ActionInfo`](./ActionInfo.md) ) |  | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| FirstActions | The actions that should be executed beore this action | 
| MainElapsedTime | The amount of time that has elapsed of this action, excluding the time that [FirstActions](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/MultiAction.md) took. | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| CanCancel ( [`Action`](./Action.md) ) |  | 
| Initialize (  ) |  | 
| IsCompleted (  ) |  | 
| OnCompleted ( [`CompletionType`](./MultiAction.md) ) |  | 
| Update ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan), [`GameSpeed`](./../GameSpeed.md) ) |  | 
| Validate ( [`Person`](./../Objects/Person.md) ) |  | 


