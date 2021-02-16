# [PathfindAction](./PathfindAction.md)

Namespace: [TinyLife]() > [Actions]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./PathfindAction.md)

## Summary
A pathfinding action is an action that first finds a path and then allows that path to be traversed.  The pathfinding is done using [AStar2](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Pathfinding/AStar2.md).

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| PathfindAction ( [`ActionType`](./ActionType.md), [`ActionInfo`](./ActionInfo.md) ) |  | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Path | The path that this action has found.  WHen [OnPathReady](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/PathfindAction/OnPathReady.md) is called, this has a value. | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Initialize (  ) |  | 
| IsCompleted (  ) |  | 
| OnCompleted ( [`CompletionType`](./PathfindAction.md) ) |  | 
| Update ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan), [`GameSpeed`](./../GameSpeed.md) ) |  | 
| Validate ( [`Person`](./../Objects/Person.md) ) |  | 


