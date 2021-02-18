#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions')
## PathfindAction Class
A pathfinding action is an action that first finds a path and then allows that path to be traversed.  
The pathfinding is done using [MLEM.Pathfinding.AStar2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Pathfinding.AStar2 'MLEM.Pathfinding.AStar2').  
```csharp
public abstract class PathfindAction : TinyLife.Actions.Action
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; PathfindAction  

Derived  
&#8627; [DriveAction](DriveAction 'TinyLife.Actions.DriveAction')  
&#8627; [WalkAction](WalkAction 'TinyLife.Actions.WalkAction')  
### Constructors
- [PathfindAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)](PathfindAction-PathfindAction(ActionType_ActionInfo) 'TinyLife.Actions.PathfindAction.PathfindAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)')
### Properties
- [Path](PathfindAction-Path 'TinyLife.Actions.PathfindAction.Path')
- [PathReady](PathfindAction-PathReady 'TinyLife.Actions.PathfindAction.PathReady')
### Methods
- [FindPath(Microsoft.Xna.Framework.Point)](PathfindAction-FindPath(Point) 'TinyLife.Actions.PathfindAction.FindPath(Microsoft.Xna.Framework.Point)')
- [GetSpeed()](PathfindAction-GetSpeed() 'TinyLife.Actions.PathfindAction.GetSpeed()')
- [Initialize()](PathfindAction-Initialize() 'TinyLife.Actions.PathfindAction.Initialize()')
- [IsCompleted()](PathfindAction-IsCompleted() 'TinyLife.Actions.PathfindAction.IsCompleted()')
- [OnCompleted(TinyLife.Actions.Action.CompletionType)](PathfindAction-OnCompleted(CompletionType) 'TinyLife.Actions.PathfindAction.OnCompleted(TinyLife.Actions.Action.CompletionType)')
- [OnPathReady()](PathfindAction-OnPathReady() 'TinyLife.Actions.PathfindAction.OnPathReady()')
- [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](PathfindAction-Update(GameTime_TimeSpan_GameSpeed) 'TinyLife.Actions.PathfindAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [Validate(TinyLife.Objects.Person)](PathfindAction-Validate(Person) 'TinyLife.Actions.PathfindAction.Validate(TinyLife.Objects.Person)')
