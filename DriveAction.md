#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## DriveAction Class
A pathfinding action is an action that first finds a path and then allows that path to be traversed.  
The pathfinding is done using [MLEM.Pathfinding.AStar2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Pathfinding.AStar2 'MLEM.Pathfinding.AStar2').  
```csharp
public class DriveAction : TinyLife.Actions.PathfindAction
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [PathfindAction](PathfindAction 'TinyLife.Actions.PathfindAction') &#129106; DriveAction  
### Constructors
<a name='TinyLife_Actions_DriveAction_DriveAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)'></a>
## DriveAction.DriveAction(ActionType, ActionInfo) Constructor
Creates a new action from the given [ActionType](ActionType 'TinyLife.Actions.ActionType')
```csharp
public DriveAction(TinyLife.Actions.ActionType type, TinyLife.Actions.ActionInfo info);
```
#### Parameters
<a name='TinyLife_Actions_DriveAction_DriveAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type to create this action from
  
<a name='TinyLife_Actions_DriveAction_DriveAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The information for this action
  
  
### Methods
<a name='TinyLife_Actions_DriveAction_FindPath(Microsoft_Xna_Framework_Point)'></a>
## DriveAction.FindPath(Point) Method
A method called by [Initialize()](PathfindAction#TinyLife_Actions_PathfindAction_Initialize() 'TinyLife.Actions.PathfindAction.Initialize()') to start finding a path to the given goal location.  
```csharp
protected override System.Threading.Tasks.Task<System.Collections.Generic.Stack<Microsoft.Xna.Framework.Point>> FindPath(Microsoft.Xna.Framework.Point goal);
```
#### Parameters
<a name='TinyLife_Actions_DriveAction_FindPath(Microsoft_Xna_Framework_Point)_goal'></a>
`goal` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The goal location
  
#### Returns
[System.Threading.Tasks.Task&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')[System.Collections.Generic.Stack&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Stack-1 'System.Collections.Generic.Stack`1')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Stack-1 'System.Collections.Generic.Stack`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Threading.Tasks.Task-1 'System.Threading.Tasks.Task`1')  
A task that, when finished, returns a path
  
<a name='TinyLife_Actions_DriveAction_GetSpeed()'></a>
## DriveAction.GetSpeed() Method
Returns the speed that the [Person](Person 'TinyLife.Objects.Person') should traverse with.  
```csharp
protected override float GetSpeed();
```
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The speed
  
<a name='TinyLife_Actions_DriveAction_OnCompleted(TinyLife_Actions_Action_CompletionType)'></a>
## DriveAction.OnCompleted(CompletionType) Method
This method is called when this action [IsCompleted()](Action#TinyLife_Actions_Action_IsCompleted() 'TinyLife.Actions.Action.IsCompleted()'), or if it is canceled from an outside source.  
Note that, if this method is called as a result of [IsCompleted()](Action#TinyLife_Actions_Action_IsCompleted() 'TinyLife.Actions.Action.IsCompleted()'), the [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType') passed will be the same.  
```csharp
public override void OnCompleted(TinyLife.Actions.Action.CompletionType type);
```
#### Parameters
<a name='TinyLife_Actions_DriveAction_OnCompleted(TinyLife_Actions_Action_CompletionType)_type'></a>
`type` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The type that this action completed with
  
  
<a name='TinyLife_Actions_DriveAction_OnPathReady()'></a>
## DriveAction.OnPathReady() Method
This method is called when the [PathReady](PathfindAction#TinyLife_Actions_PathfindAction_PathReady 'TinyLife.Actions.PathfindAction.PathReady') variable is set to true.  
At the point of this method being claled, [Path](PathfindAction#TinyLife_Actions_PathfindAction_Path 'TinyLife.Actions.PathfindAction.Path') will have a value.  
```csharp
protected override void OnPathReady();
```
  
<a name='TinyLife_Actions_DriveAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## DriveAction.Update(GameTime, TimeSpan, GameSpeed) Method
This method is called every update frame if this action [IsCurrent](Action#TinyLife_Actions_Action_IsCurrent 'TinyLife.Actions.Action.IsCurrent').  
By default, only the [ElapsedTime](Action#TinyLife_Actions_Action_ElapsedTime 'TinyLife.Actions.Action.ElapsedTime') is modified in this method and [ActionUpdate(Action, GameTime, TimeSpan, GameSpeed, bool)](MapObject#TinyLife_Objects_MapObject_ActionUpdate(TinyLife_Actions_Action_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_bool) 'TinyLife.Objects.MapObject.ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool)') is called.  
```csharp
public override void Update(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Actions_DriveAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time
  
<a name='TinyLife_Actions_DriveAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time
  
<a name='TinyLife_Actions_DriveAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's current speed setting
  
  
