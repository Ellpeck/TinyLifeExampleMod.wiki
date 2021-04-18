#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## OutOfTownAction Class
An out-of-town action is an action where the [Person](Person 'TinyLife.Objects.Person') finds the closest exit road and then exits the city using that road.  
Out-of-town actions are things like going to work, where the destination location isn't visible to the player.  
```csharp
public abstract class OutOfTownAction : TinyLife.Actions.MultiAction
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') &#129106; OutOfTownAction  
### Constructors
<a name='TinyLife_Actions_OutOfTownAction_OutOfTownAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_TinyLife_NeedType__)'></a>
## OutOfTownAction.OutOfTownAction(ActionType, ActionInfo, bool, NeedType[]) Constructor
Creates a new out-of-town action with the given settings.  
Note that, since some data is not saved to disk, all of the information should be provided by a subclass constructor.  
```csharp
public OutOfTownAction(TinyLife.Actions.ActionType type, TinyLife.Actions.ActionInfo info, bool restoreNeedsEqually, params TinyLife.NeedType[] needsToTakeCareOf);
```
#### Parameters
<a name='TinyLife_Actions_OutOfTownAction_OutOfTownAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_TinyLife_NeedType__)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The action type
  
<a name='TinyLife_Actions_OutOfTownAction_OutOfTownAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_TinyLife_NeedType__)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_OutOfTownAction_OutOfTownAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_TinyLife_NeedType__)_restoreNeedsEqually'></a>
`restoreNeedsEqually` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether all needs should be restored equally. If this is true, all specified needs will be restored perpetually instead of just low ones.
  
<a name='TinyLife_Actions_OutOfTownAction_OutOfTownAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo_bool_TinyLife_NeedType__)_needsToTakeCareOf'></a>
`needsToTakeCareOf` [NeedType](NeedType 'TinyLife.NeedType')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The needs that should automatically be taken care of
  
  
### Fields
<a name='TinyLife_Actions_OutOfTownAction_NeedsToTakeCareOf'></a>
## OutOfTownAction.NeedsToTakeCareOf Field
The needs that should automatically be taken care of while the person is out of town.  
A need gets taken care of in [AndThenUpdate(GameTime, TimeSpan, GameSpeed)](OutOfTownAction#TinyLife_Actions_OutOfTownAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Actions.OutOfTownAction.AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)') if it is below 35%.  
Note that this value is not saved to disk, and should be provided by a subclass constructor.  
```csharp
protected readonly NeedType[] NeedsToTakeCareOf;
```
#### Field Value
[NeedType](NeedType 'TinyLife.NeedType')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
### Methods
<a name='TinyLife_Actions_OutOfTownAction_AndThenInitialize()'></a>
## OutOfTownAction.AndThenInitialize() Method
Initializes the main action.  
This method is called after [FirstActions](MultiAction#TinyLife_Actions_MultiAction_FirstActions 'TinyLife.Actions.MultiAction.FirstActions') have all completed.  
```csharp
protected override void AndThenInitialize();
```
  
<a name='TinyLife_Actions_OutOfTownAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## OutOfTownAction.AndThenUpdate(GameTime, TimeSpan, GameSpeed) Method
MultiAction version of [Update(GameTime, TimeSpan, GameSpeed)](MultiAction#TinyLife_Actions_MultiAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Actions.MultiAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)').  
This method is called every update frame while the main action is active.  
By default, only [MainElapsedTime](MultiAction#TinyLife_Actions_MultiAction_MainElapsedTime 'TinyLife.Actions.MultiAction.MainElapsedTime') is increased.  
```csharp
protected override void AndThenUpdate(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Actions_OutOfTownAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time
  
<a name='TinyLife_Actions_OutOfTownAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time
  
<a name='TinyLife_Actions_OutOfTownAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's speed
  
  
<a name='TinyLife_Actions_OutOfTownAction_CanEnqueueConversation(TinyLife_Objects_Person_TinyLife_Actions_ActionType)'></a>
## OutOfTownAction.CanEnqueueConversation(Person, ActionType) Method
Returns true if the given [person](OutOfTownAction#TinyLife_Actions_OutOfTownAction_CanEnqueueConversation(TinyLife_Objects_Person_TinyLife_Actions_ActionType)_person 'TinyLife.Actions.OutOfTownAction.CanEnqueueConversation(TinyLife.Objects.Person, TinyLife.Actions.ActionType).person') can (automatically) enqueue a social action with the [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person') that is executing this action.  
Note that enqueueing a social action manually is still possible even if this method returns false.  
By default, only [TinyLife.Actions.SleepAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.SleepAction 'TinyLife.Actions.SleepAction') returns false on this method.  
```csharp
protected override bool CanEnqueueConversation(TinyLife.Objects.Person person, TinyLife.Actions.ActionType type);
```
#### Parameters
<a name='TinyLife_Actions_OutOfTownAction_CanEnqueueConversation(TinyLife_Objects_Person_TinyLife_Actions_ActionType)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that wants to converse with us
  
<a name='TinyLife_Actions_OutOfTownAction_CanEnqueueConversation(TinyLife_Objects_Person_TinyLife_Actions_ActionType)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type of action that should be enqueued
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not enqueueing a social action is possible
  
<a name='TinyLife_Actions_OutOfTownAction_CausesExtremelyFastSpeed()'></a>
## OutOfTownAction.CausesExtremelyFastSpeed() Method
Returns true if this action, while it [IsCurrent](Action#TinyLife_Actions_Action_IsCurrent 'TinyLife.Actions.Action.IsCurrent'), should cause the [ExtremelyFast](GameSpeed#TinyLife_GameSpeed_ExtremelyFast 'TinyLife.GameSpeed.ExtremelyFast') speed to be available.  
By default, this method returns false.  
```csharp
public override bool CausesExtremelyFastSpeed();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the extremely fast speed should be available
  
<a name='TinyLife_Actions_OutOfTownAction_CreateFirstActions()'></a>
## OutOfTownAction.CreateFirstActions() Method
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
  
<a name='TinyLife_Actions_OutOfTownAction_GetClosestExitRoad()'></a>
## OutOfTownAction.GetClosestExitRoad() Method
Returns the point of the road that is at the edge of the map and the [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2') that the map border is in, and is also closest to the [Person](Person 'TinyLife.Objects.Person').  
Since every map is expected to have at least one exit road, no checking is done to ensure that one exists.  
```csharp
protected (Microsoft.Xna.Framework.Point,MLEM.Misc.Direction2) GetClosestExitRoad();
```
#### Returns
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')  
The closest exit road
  
<a name='TinyLife_Actions_OutOfTownAction_GetNextAction(TinyLife_Actions_Action_CompletionType)'></a>
## OutOfTownAction.GetNextAction(CompletionType) Method
Returns an action that should be queued up immediately after this action completes.  
The queued up action is immediately started in the slot that this action occupied.  
Can be null, and is null by default.  
```csharp
public override TinyLife.Actions.Action GetNextAction(TinyLife.Actions.Action.CompletionType completion);
```
#### Parameters
<a name='TinyLife_Actions_OutOfTownAction_GetNextAction(TinyLife_Actions_Action_CompletionType)_completion'></a>
`completion` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The type that this action completed with
  
#### Returns
[Action](Action 'TinyLife.Actions.Action')  
The follow-up action
  
