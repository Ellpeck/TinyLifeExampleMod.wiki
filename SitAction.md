#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## SitAction Class
A sit action is an action in which someone perpetually sits on an object while the action is being executed.  
This action is the base class used for [TinyLife.Actions.ActionType.SitToilet](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.SitToilet 'TinyLife.Actions.ActionType.SitToilet')'s action class.  
Note that, for desk object interactions and interactions with movable held items, [WorkAtDeskObjectAction](WorkAtDeskObjectAction 'TinyLife.Actions.WorkAtDeskObjectAction') or [GetAndSitDownAction](GetAndSitDownAction 'TinyLife.Actions.GetAndSitDownAction') should be used instead.  
```csharp
public class SitAction : TinyLife.Actions.MultiAction
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') &#129106; SitAction  
### Constructors
<a name='TinyLife_Actions_SitAction_SitAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)'></a>
## SitAction.SitAction(ActionType, ActionInfo) Constructor
Creates a new action from the given [ActionType](ActionType 'TinyLife.Actions.ActionType')
```csharp
public SitAction(TinyLife.Actions.ActionType type, TinyLife.Actions.ActionInfo info);
```
#### Parameters
<a name='TinyLife_Actions_SitAction_SitAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type to create this action from
  
<a name='TinyLife_Actions_SitAction_SitAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The information for this action
  
  
### Methods
<a name='TinyLife_Actions_SitAction_AndThenInitialize()'></a>
## SitAction.AndThenInitialize() Method
Initializes the main action.  
This method is called after [FirstActions](MultiAction#TinyLife_Actions_MultiAction_FirstActions 'TinyLife.Actions.MultiAction.FirstActions') have all completed.  
```csharp
protected override void AndThenInitialize();
```
  
<a name='TinyLife_Actions_SitAction_AndThenIsCompleted()'></a>
## SitAction.AndThenIsCompleted() Method
MultiAction version of [IsCompleted()](MultiAction#TinyLife_Actions_MultiAction_IsCompleted() 'TinyLife.Actions.MultiAction.IsCompleted()').  
This method returns whether or not the main action is completed.  
```csharp
protected override TinyLife.Actions.Action.CompletionType AndThenIsCompleted();
```
#### Returns
[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
Whether the main action is completed
  
<a name='TinyLife_Actions_SitAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## SitAction.AndThenUpdate(GameTime, TimeSpan, GameSpeed) Method
MultiAction version of [Update(GameTime, TimeSpan, GameSpeed)](MultiAction#TinyLife_Actions_MultiAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Actions.MultiAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)').  
This method is called every update frame while the main action is active.  
By default, only [MainElapsedTime](MultiAction#TinyLife_Actions_MultiAction_MainElapsedTime 'TinyLife.Actions.MultiAction.MainElapsedTime') is increased.  
```csharp
protected override void AndThenUpdate(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Actions_SitAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time
  
<a name='TinyLife_Actions_SitAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time
  
<a name='TinyLife_Actions_SitAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's speed
  
  
<a name='TinyLife_Actions_SitAction_CanMultitask(TinyLife_Actions_Action)'></a>
## SitAction.CanMultitask(Action) Method
Return true on this method if this action can be multi-tasked along with the passed [Action](Action 'TinyLife.Actions.Action').  
To actually check this property, [CanMultitask(Action, Action)](Action#TinyLife_Actions_Action_CanMultitask(TinyLife_Actions_Action_TinyLife_Actions_Action) 'TinyLife.Actions.Action.CanMultitask(TinyLife.Actions.Action, TinyLife.Actions.Action)') should be used as it compares both objects.  
A multi-tasking is an action that [IsCurrent](Action#TinyLife_Actions_Action_IsCurrent 'TinyLife.Actions.Action.IsCurrent') along with another action.  
By default, multi-tasking is disallowed for any action.  
```csharp
public override bool CanMultitask(TinyLife.Actions.Action other);
```
#### Parameters
<a name='TinyLife_Actions_SitAction_CanMultitask(TinyLife_Actions_Action)_other'></a>
`other` [Action](Action 'TinyLife.Actions.Action')  
The action to multi-task with
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action can be multi-tasked
  
<a name='TinyLife_Actions_SitAction_CreateFirstActions()'></a>
## SitAction.CreateFirstActions() Method
Return a set of actions that should be executed before this action.  
Even if the yield statement is used, all actions will be collected into a list at the start of this action's invocation.  
If no action gets returned in this function, this action fails.  
If a null action is returned as the first item, no first actions will be executed.  
```csharp
protected override System.Collections.Generic.IEnumerable<TinyLife.Actions.Action> CreateFirstActions();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Action](Action 'TinyLife.Actions.Action')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of actions that sohuld run before this action
  
