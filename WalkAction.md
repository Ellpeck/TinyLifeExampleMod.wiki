#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions')
## WalkAction Class
A pathfinding action is an action that first finds a path and then allows that path to be traversed.  
The pathfinding is done using [MLEM.Pathfinding.AStar2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Pathfinding.AStar2 'MLEM.Pathfinding.AStar2').  
```csharp
public class WalkAction : TinyLife.Actions.PathfindAction
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [PathfindAction](PathfindAction 'TinyLife.Actions.PathfindAction') &#129106; WalkAction  
### Constructors
- [WalkAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)](WalkAction-WalkAction(ActionType_ActionInfo) 'TinyLife.Actions.WalkAction.WalkAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)')
### Methods
- [FindPath(Microsoft.Xna.Framework.Point)](WalkAction-FindPath(Point) 'TinyLife.Actions.WalkAction.FindPath(Microsoft.Xna.Framework.Point)')
- [GetSpeed()](WalkAction-GetSpeed() 'TinyLife.Actions.WalkAction.GetSpeed()')
- [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](WalkAction-Update(GameTime_TimeSpan_GameSpeed) 'TinyLife.Actions.WalkAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
