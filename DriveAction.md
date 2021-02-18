#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions')
## DriveAction Class
A pathfinding action is an action that first finds a path and then allows that path to be traversed.  
The pathfinding is done using [MLEM.Pathfinding.AStar2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Pathfinding.AStar2 'MLEM.Pathfinding.AStar2').  
```csharp
public class DriveAction : TinyLife.Actions.PathfindAction
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [PathfindAction](PathfindAction 'TinyLife.Actions.PathfindAction') &#129106; DriveAction  
### Constructors
- [DriveAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)](DriveAction-DriveAction(ActionType_ActionInfo) 'TinyLife.Actions.DriveAction.DriveAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)')
### Methods
- [FindPath(Microsoft.Xna.Framework.Point)](DriveAction-FindPath(Point) 'TinyLife.Actions.DriveAction.FindPath(Microsoft.Xna.Framework.Point)')
- [GetSpeed()](DriveAction-GetSpeed() 'TinyLife.Actions.DriveAction.GetSpeed()')
- [OnCompleted(TinyLife.Actions.Action.CompletionType)](DriveAction-OnCompleted(CompletionType) 'TinyLife.Actions.DriveAction.OnCompleted(TinyLife.Actions.Action.CompletionType)')
- [OnPathReady()](DriveAction-OnPathReady() 'TinyLife.Actions.DriveAction.OnPathReady()')
- [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](DriveAction-Update(GameTime_TimeSpan_GameSpeed) 'TinyLife.Actions.DriveAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
