#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## SinkAction Class
An action that is invoked at a [Sink](ObjectCategory#TinyLife_Objects_ObjectCategory_Sink 'TinyLife.Objects.ObjectCategory.Sink').  
If the sink is not the main [GetActionObject&lt;T&gt;()](ActionInfo#TinyLife_Actions_ActionInfo_GetActionObject_T_() 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()'), it should be added as an auxiliary object using [AddAuxiliaryObject(MapObject, ActionSpot)](ActionInfo#TinyLife_Actions_ActionInfo_AddAuxiliaryObject(TinyLife_Objects_MapObject_TinyLife_Objects_ActionSpot) 'TinyLife.Actions.ActionInfo.AddAuxiliaryObject(TinyLife.Objects.MapObject, TinyLife.Objects.ActionSpot)') in [AndThenInitialize()](SinkAction#TinyLife_Actions_SinkAction_AndThenInitialize() 'TinyLife.Actions.SinkAction.AndThenInitialize()').  
This action automatically displays a running water sound and sets the active person's pose to a working version using [ToWorking(Pose)](Extensions#TinyLife_Utilities_Extensions_ToWorking(TinyLife_Objects_Person_Pose) 'TinyLife.Utilities.Extensions.ToWorking(TinyLife.Objects.Person.Pose)').  
```csharp
public abstract class SinkAction : TinyLife.Actions.MultiAction
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') &#129106; SinkAction  
### Constructors
<a name='TinyLife_Actions_SinkAction_SinkAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)'></a>
## SinkAction.SinkAction(ActionType, ActionInfo) Constructor
Creates a new action from the given [ActionType](ActionType 'TinyLife.Actions.ActionType')
```csharp
public SinkAction(TinyLife.Actions.ActionType type, TinyLife.Actions.ActionInfo info);
```
#### Parameters
<a name='TinyLife_Actions_SinkAction_SinkAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type to create this action from
  
<a name='TinyLife_Actions_SinkAction_SinkAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The information for this action
  
  
### Methods
<a name='TinyLife_Actions_SinkAction_AndThenInitialize()'></a>
## SinkAction.AndThenInitialize() Method
Initializes the main action.  
This method is called after [FirstActions](MultiAction#TinyLife_Actions_MultiAction_FirstActions 'TinyLife.Actions.MultiAction.FirstActions') have all completed.  
```csharp
protected override void AndThenInitialize();
```
  
<a name='TinyLife_Actions_SinkAction_AndThenOnCompleted(TinyLife_Actions_Action_CompletionType)'></a>
## SinkAction.AndThenOnCompleted(CompletionType) Method
MultiAction version of [OnCompleted(CompletionType)](MultiAction#TinyLife_Actions_MultiAction_OnCompleted(TinyLife_Actions_Action_CompletionType) 'TinyLife.Actions.MultiAction.OnCompleted(TinyLife.Actions.Action.CompletionType)').  
This method gets called when the main action completes.  
This is also called before [CreateNextActions(CompletionType)](MultiAction#TinyLife_Actions_MultiAction_CreateNextActions(TinyLife_Actions_Action_CompletionType) 'TinyLife.Actions.MultiAction.CreateNextActions(TinyLife.Actions.Action.CompletionType)') is called.  
```csharp
protected override void AndThenOnCompleted(TinyLife.Actions.Action.CompletionType type);
```
#### Parameters
<a name='TinyLife_Actions_SinkAction_AndThenOnCompleted(TinyLife_Actions_Action_CompletionType)_type'></a>
`type` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The completion of the main action
  
  
<a name='TinyLife_Actions_SinkAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## SinkAction.AndThenUpdate(GameTime, TimeSpan, GameSpeed) Method
MultiAction version of [Update(GameTime, TimeSpan, GameSpeed)](MultiAction#TinyLife_Actions_MultiAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Actions.MultiAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)').  
This method is called every update frame while the main action is active.  
By default, only [MainElapsedTime](MultiAction#TinyLife_Actions_MultiAction_MainElapsedTime 'TinyLife.Actions.MultiAction.MainElapsedTime') is increased.  
```csharp
protected override void AndThenUpdate(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Actions_SinkAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time
  
<a name='TinyLife_Actions_SinkAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time
  
<a name='TinyLife_Actions_SinkAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's speed
  
  
<a name='TinyLife_Actions_SinkAction_CreateFirstActions()'></a>
## SinkAction.CreateFirstActions() Method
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
  
