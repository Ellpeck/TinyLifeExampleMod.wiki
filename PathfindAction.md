#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions')
## PathfindAction Class
A pathfinding action is an action that first finds a path and then allows that path to be traversed.  
The pathfinding is done using [MLEM.Pathfinding.AStar2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Pathfinding.AStar2 'MLEM.Pathfinding.AStar2').  
```csharp
public abstract class PathfindAction : Action
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](./Action.md 'TinyLife.Actions.Action') &#129106; PathfindAction  

Derived  
&#8627; [DriveAction](./DriveAction.md 'TinyLife.Actions.DriveAction')  
&#8627; [WalkAction](./WalkAction.md 'TinyLife.Actions.WalkAction')  
### Constructors
- [PathfindAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)](./PathfindAction-PathfindAction(ActionType_ActionInfo).md 'TinyLife.Actions.PathfindAction.PathfindAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)')
### Properties
- [Path](./PathfindAction-Path.md 'TinyLife.Actions.PathfindAction.Path')
- [PathReady](./PathfindAction-PathReady.md 'TinyLife.Actions.PathfindAction.PathReady')
### Methods
- [FindPath(Microsoft.Xna.Framework.Point)](./PathfindAction-FindPath(Point).md 'TinyLife.Actions.PathfindAction.FindPath(Microsoft.Xna.Framework.Point)')
- [GetSpeed()](./PathfindAction-GetSpeed().md 'TinyLife.Actions.PathfindAction.GetSpeed()')
- [Initialize()](./PathfindAction-Initialize().md 'TinyLife.Actions.PathfindAction.Initialize()')
- [IsCompleted()](./PathfindAction-IsCompleted().md 'TinyLife.Actions.PathfindAction.IsCompleted()')
- [OnCompleted(TinyLife.Actions.Action.CompletionType)](./PathfindAction-OnCompleted(CompletionType).md 'TinyLife.Actions.PathfindAction.OnCompleted(TinyLife.Actions.Action.CompletionType)')
- [OnPathReady()](./PathfindAction-OnPathReady().md 'TinyLife.Actions.PathfindAction.OnPathReady()')
- [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./PathfindAction-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Actions.PathfindAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [Validate(TinyLife.Objects.Person)](./PathfindAction-Validate(Person).md 'TinyLife.Actions.PathfindAction.Validate(TinyLife.Objects.Person)')
