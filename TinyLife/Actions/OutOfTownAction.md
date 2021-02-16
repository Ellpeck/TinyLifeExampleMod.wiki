# [OutOfTownAction](./OutOfTownAction.md)

Namespace: [TinyLife]() > [Actions]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./OutOfTownAction.md)

## Summary
An out-of-town action is an action where the [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) finds the closest exit road and then exits the city using that road.  Out-of-town actions are things like going to work, where the destination location isn't visible to the player.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| OutOfTownAction ( [`ActionType`](./ActionType.md), [`ActionInfo`](./ActionInfo.md), [`NeedType`](./OutOfTownAction.md)[] ) | Creates a new out-of-town action with the given settings.  Note that, since some data is not saved to disk, all of the information should be provided by a subclass constructor. | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| CausesExtremelyFastSpeed (  ) |  | 
| GetNextAction ( [`CompletionType`](./OutOfTownAction.md) ) |  | 


