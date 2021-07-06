#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## MultiAction Class
A multi action is an action that can have different actions executed before and/or after itself.  
This is quite useful if an action requires a [Person](Person 'TinyLife.Objects.Person') to go somewhere to pick up an item etc.  
```csharp
public abstract class MultiAction : TinyLife.Actions.Action
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; MultiAction  

Derived  
&#8627; [GetAndSitDownAction](GetAndSitDownAction 'TinyLife.Actions.GetAndSitDownAction')  
&#8627; [GoHereAction](GoHereAction 'TinyLife.Actions.GoHereAction')  
&#8627; [OutOfTownAction](OutOfTownAction 'TinyLife.Actions.OutOfTownAction')  
&#8627; [SellAction](SellAction 'TinyLife.Actions.SellAction')  
&#8627; [SinkAction](SinkAction 'TinyLife.Actions.SinkAction')  
&#8627; [SitAction](SitAction 'TinyLife.Actions.SitAction')  
&#8627; [WatchTvAction](WatchTvAction 'TinyLife.Actions.WatchTvAction')  
&#8627; [WorkAtDeskObjectAction](WorkAtDeskObjectAction 'TinyLife.Actions.WorkAtDeskObjectAction')  
### Constructors
<a name='TinyLife_Actions_MultiAction_MultiAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)'></a>
## MultiAction.MultiAction(ActionType, ActionInfo) Constructor
Creates a new action from the given [ActionType](ActionType 'TinyLife.Actions.ActionType')
```csharp
public MultiAction(TinyLife.Actions.ActionType type, TinyLife.Actions.ActionInfo info);
```
#### Parameters
<a name='TinyLife_Actions_MultiAction_MultiAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type to create this action from
  
<a name='TinyLife_Actions_MultiAction_MultiAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The information for this action
  
  
### Properties
<a name='TinyLife_Actions_MultiAction_FirstActions'></a>
## MultiAction.FirstActions Property
The actions that should be executed beore this action  
```csharp
public System.Collections.Generic.Queue<TinyLife.Actions.Action> FirstActions { get; set; }
```
#### Property Value
[System.Collections.Generic.Queue&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Queue-1 'System.Collections.Generic.Queue`1')[Action](Action 'TinyLife.Actions.Action')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Queue-1 'System.Collections.Generic.Queue`1')
  
<a name='TinyLife_Actions_MultiAction_MainElapsedTime'></a>
## MultiAction.MainElapsedTime Property
The amount of time that has elapsed of this action, excluding the time that [FirstActions](MultiAction#TinyLife_Actions_MultiAction_FirstActions 'TinyLife.Actions.MultiAction.FirstActions') took.  
```csharp
public System.TimeSpan MainElapsedTime { get; set; }
```
#### Property Value
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')
  
<a name='TinyLife_Actions_MultiAction_NextActions'></a>
## MultiAction.NextActions Property
The actions that should be executed after this action  
```csharp
protected System.Collections.Generic.Queue<TinyLife.Actions.Action> NextActions { get; set; }
```
#### Property Value
[System.Collections.Generic.Queue&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Queue-1 'System.Collections.Generic.Queue`1')[Action](Action 'TinyLife.Actions.Action')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Queue-1 'System.Collections.Generic.Queue`1')
  
### Methods
<a name='TinyLife_Actions_MultiAction_AndThenInitialize()'></a>
## MultiAction.AndThenInitialize() Method
Initializes the main action.  
This method is called after [FirstActions](MultiAction#TinyLife_Actions_MultiAction_FirstActions 'TinyLife.Actions.MultiAction.FirstActions') have all completed.  
```csharp
protected abstract void AndThenInitialize();
```
  
<a name='TinyLife_Actions_MultiAction_AndThenIsCompleted()'></a>
## MultiAction.AndThenIsCompleted() Method
MultiAction version of [IsCompleted()](MultiAction#TinyLife_Actions_MultiAction_IsCompleted() 'TinyLife.Actions.MultiAction.IsCompleted()').  
This method returns whether or not the main action is completed.  
```csharp
protected abstract TinyLife.Actions.Action.CompletionType AndThenIsCompleted();
```
#### Returns
[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
Whether the main action is completed
  
<a name='TinyLife_Actions_MultiAction_AndThenOnCompleted(TinyLife_Actions_Action_CompletionType)'></a>
## MultiAction.AndThenOnCompleted(CompletionType) Method
MultiAction version of [OnCompleted(CompletionType)](MultiAction#TinyLife_Actions_MultiAction_OnCompleted(TinyLife_Actions_Action_CompletionType) 'TinyLife.Actions.MultiAction.OnCompleted(TinyLife.Actions.Action.CompletionType)').  
This method gets called when the main action completes.  
This is also called before [CreateNextActions(CompletionType)](MultiAction#TinyLife_Actions_MultiAction_CreateNextActions(TinyLife_Actions_Action_CompletionType) 'TinyLife.Actions.MultiAction.CreateNextActions(TinyLife.Actions.Action.CompletionType)') is called.  
```csharp
protected virtual void AndThenOnCompleted(TinyLife.Actions.Action.CompletionType type);
```
#### Parameters
<a name='TinyLife_Actions_MultiAction_AndThenOnCompleted(TinyLife_Actions_Action_CompletionType)_type'></a>
`type` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The completion of the main action
  
  
<a name='TinyLife_Actions_MultiAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## MultiAction.AndThenUpdate(GameTime, TimeSpan, GameSpeed) Method
MultiAction version of [Update(GameTime, TimeSpan, GameSpeed)](MultiAction#TinyLife_Actions_MultiAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.Actions.MultiAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)').  
This method is called every update frame while the main action is active.  
By default, only [MainElapsedTime](MultiAction#TinyLife_Actions_MultiAction_MainElapsedTime 'TinyLife.Actions.MultiAction.MainElapsedTime') is increased.  
```csharp
protected virtual void AndThenUpdate(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Actions_MultiAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time
  
<a name='TinyLife_Actions_MultiAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time
  
<a name='TinyLife_Actions_MultiAction_AndThenUpdate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's speed
  
  
<a name='TinyLife_Actions_MultiAction_CanCancel(TinyLife_Actions_Action)'></a>
## MultiAction.CanCancel(Action) Method
Returns whether or not this action can be canceled by the given outside source.  
Note that the outside source can be null, and if it is, it means that the player canceled the action manually.  
By default, actions can only be canceled if the [cancelSource](MultiAction#TinyLife_Actions_MultiAction_CanCancel(TinyLife_Actions_Action)_cancelSource 'TinyLife.Actions.MultiAction.CanCancel(TinyLife.Actions.Action).cancelSource') is null.  
```csharp
public override bool CanCancel(TinyLife.Actions.Action cancelSource);
```
#### Parameters
<a name='TinyLife_Actions_MultiAction_CanCancel(TinyLife_Actions_Action)_cancelSource'></a>
`cancelSource` [Action](Action 'TinyLife.Actions.Action')  
The source of the cancelation, or null if the player canceled it
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the action can be canceled
  
<a name='TinyLife_Actions_MultiAction_CreateFirstActions()'></a>
## MultiAction.CreateFirstActions() Method
Return a set of actions that should be executed before this action.  
Even if the yield statement is used, all actions will be collected into a list at the start of this action's invocation.  
If no action gets returned in this function, this action fails.  
If a null action is returned as the first item, no first actions will be executed.  
```csharp
protected abstract System.Collections.Generic.IEnumerable<TinyLife.Actions.Action> CreateFirstActions();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Action](Action 'TinyLife.Actions.Action')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of actions that sohuld run before this action
  
<a name='TinyLife_Actions_MultiAction_CreateNextActions(TinyLife_Actions_Action_CompletionType)'></a>
## MultiAction.CreateNextActions(CompletionType) Method
Return a set of actions that should be executed after this action.  
Can be empty.  
```csharp
protected virtual System.Collections.Generic.IEnumerable<TinyLife.Actions.Action> CreateNextActions(TinyLife.Actions.Action.CompletionType type);
```
#### Parameters
<a name='TinyLife_Actions_MultiAction_CreateNextActions(TinyLife_Actions_Action_CompletionType)_type'></a>
`type` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The completion of the main action
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Action](Action 'TinyLife.Actions.Action')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of actions after this action
  
<a name='TinyLife_Actions_MultiAction_GetInProgressTime()'></a>
## MultiAction.GetInProgressTime() Method
Returns the amount of time that this action has "properly" been in progress for.  
This is used by [MultiAction](MultiAction 'TinyLife.Actions.MultiAction') and [SocialAction](SocialAction 'TinyLife.Actions.SocialAction') and returns true only once the first actions are completed or the conversation has started, respectively.  
By default, [ElapsedTime](Action#TinyLife_Actions_Action_ElapsedTime 'TinyLife.Actions.Action.ElapsedTime') is returned.  
```csharp
public override System.TimeSpan GetInProgressTime();
```
#### Returns
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that this action has properly been in progress for
  
<a name='TinyLife_Actions_MultiAction_GoToActionLocation(TinyLife_Objects_ObjectCategory)'></a>
## MultiAction.GoToActionLocation(ObjectCategory) Method
A helper method intended to be used with [CreateFirstActions()](MultiAction#TinyLife_Actions_MultiAction_CreateFirstActions() 'TinyLife.Actions.MultiAction.CreateFirstActions()') that only returns an instance of [TinyLife.Actions.ActionType.GoHere](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.ActionType.GoHere 'TinyLife.Actions.ActionType.GoHere') for a [ToFreeActionSpot(ObjectCategory)](ActionInfo#TinyLife_Actions_ActionInfo_ToFreeActionSpot(TinyLife_Objects_ObjectCategory) 'TinyLife.Actions.ActionInfo.ToFreeActionSpot(TinyLife.Objects.ObjectCategory)')
```csharp
protected System.Collections.Generic.IEnumerable<TinyLife.Actions.Action> GoToActionLocation(TinyLife.Objects.ObjectCategory context=null);
```
#### Parameters
<a name='TinyLife_Actions_MultiAction_GoToActionLocation(TinyLife_Objects_ObjectCategory)_context'></a>
`context` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The context that the action spot to go to needs to have. Defaults to [Nothing](ObjectCategory#TinyLife_Objects_ObjectCategory_Nothing 'TinyLife.Objects.ObjectCategory.Nothing').
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Action](Action 'TinyLife.Actions.Action')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set containinng a "go here" action if there is a free action spot, or an empty set if there is not
  
<a name='TinyLife_Actions_MultiAction_Initialize()'></a>
## MultiAction.Initialize() Method
This method is called when the action is first started by a [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person').  
Note that it is not called when the action gets added to the [ActionQueue](Person#TinyLife_Objects_Person_ActionQueue 'TinyLife.Objects.Person.ActionQueue'), but when it is moved to [CurrentActions](Person#TinyLife_Objects_Person_CurrentActions 'TinyLife.Objects.Person.CurrentActions').  
```csharp
public sealed override void Initialize();
```
  
<a name='TinyLife_Actions_MultiAction_IsCompleted()'></a>
## MultiAction.IsCompleted() Method
This method is called every update frame by a [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person') if this action [IsCurrent](Action#TinyLife_Actions_Action_IsCurrent 'TinyLife.Actions.Action.IsCurrent') to check if it should be stopped.  
If this returns a result other than [Completed](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Completed 'TinyLife.Actions.Action.CompletionType.Completed'), [OnCompleted(CompletionType)](Action#TinyLife_Actions_Action_OnCompleted(TinyLife_Actions_Action_CompletionType) 'TinyLife.Actions.Action.OnCompleted(TinyLife.Actions.Action.CompletionType)') will be called and the action is stopped.  
By default, only [ForceFail](Action#TinyLife_Actions_Action_ForceFail 'TinyLife.Actions.Action.ForceFail') modifies the completion type, otherwise [Active](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Active 'TinyLife.Actions.Action.CompletionType.Active') is returned.  
```csharp
public sealed override TinyLife.Actions.Action.CompletionType IsCompleted();
```
#### Returns
[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The current completion type of this action
  
<a name='TinyLife_Actions_MultiAction_OnBetweenActions(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType)'></a>
## MultiAction.OnBetweenActions(GameTime, TimeSpan, GameSpeed, Action, CompletionType) Method
A method that is called after [ShouldFail(Action, CompletionType)](MultiAction#TinyLife_Actions_MultiAction_ShouldFail(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType) 'TinyLife.Actions.MultiAction.ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType)') returns false and before the next action is started.  
If this method returns true, the next action is not started yet, meaning that this action can fulfil tasks inbetween sub-actions.  
```csharp
protected virtual bool OnBetweenActions(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed, TinyLife.Actions.Action completedAction, TinyLife.Actions.Action.CompletionType completion);
```
#### Parameters
<a name='TinyLife_Actions_MultiAction_OnBetweenActions(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time
  
<a name='TinyLife_Actions_MultiAction_OnBetweenActions(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time
  
<a name='TinyLife_Actions_MultiAction_OnBetweenActions(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's current speed setting
  
<a name='TinyLife_Actions_MultiAction_OnBetweenActions(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType)_completedAction'></a>
`completedAction` [Action](Action 'TinyLife.Actions.Action')  
The action that has completed
  
<a name='TinyLife_Actions_MultiAction_OnBetweenActions(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType)_completion'></a>
`completion` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The completion type of the action that has completed
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false to start the next sub-action (or the main action), true to wait
  
<a name='TinyLife_Actions_MultiAction_OnCompleted(TinyLife_Actions_Action_CompletionType)'></a>
## MultiAction.OnCompleted(CompletionType) Method
This method is called when this action [IsCompleted()](Action#TinyLife_Actions_Action_IsCompleted() 'TinyLife.Actions.Action.IsCompleted()'), or if it is canceled from an outside source.  
Note that, if this method is called as a result of [IsCompleted()](Action#TinyLife_Actions_Action_IsCompleted() 'TinyLife.Actions.Action.IsCompleted()'), the [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType') passed will be the same.  
```csharp
public sealed override void OnCompleted(TinyLife.Actions.Action.CompletionType type);
```
#### Parameters
<a name='TinyLife_Actions_MultiAction_OnCompleted(TinyLife_Actions_Action_CompletionType)_type'></a>
`type` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The type that this action completed with
  
  
<a name='TinyLife_Actions_MultiAction_ShouldFail(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType)'></a>
## MultiAction.ShouldFail(Action, CompletionType) Method
A method that returns whether or not this main action should fail if the previous or next [completedAction](MultiAction#TinyLife_Actions_MultiAction_ShouldFail(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType)_completedAction 'TinyLife.Actions.MultiAction.ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType).completedAction') completed with the given [completion](MultiAction#TinyLife_Actions_MultiAction_ShouldFail(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType)_completion 'TinyLife.Actions.MultiAction.ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType).completion').  
By default, this method returns true only if [completion](MultiAction#TinyLife_Actions_MultiAction_ShouldFail(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType)_completion 'TinyLife.Actions.MultiAction.ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType).completion') is not [Completed](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Completed 'TinyLife.Actions.Action.CompletionType.Completed').  
```csharp
protected virtual bool ShouldFail(TinyLife.Actions.Action completedAction, TinyLife.Actions.Action.CompletionType completion);
```
#### Parameters
<a name='TinyLife_Actions_MultiAction_ShouldFail(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType)_completedAction'></a>
`completedAction` [Action](Action 'TinyLife.Actions.Action')  
The action that has completed
  
<a name='TinyLife_Actions_MultiAction_ShouldFail(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType)_completion'></a>
`completion` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The completion type of the action
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if we should fail due to this completion
  
<a name='TinyLife_Actions_MultiAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## MultiAction.Update(GameTime, TimeSpan, GameSpeed) Method
This method is called every update frame if this action [IsCurrent](Action#TinyLife_Actions_Action_IsCurrent 'TinyLife.Actions.Action.IsCurrent').  
By default, only the [ElapsedTime](Action#TinyLife_Actions_Action_ElapsedTime 'TinyLife.Actions.Action.ElapsedTime') is modified in this method and [ActionUpdate(Action, GameTime, TimeSpan, GameSpeed, bool)](MapObject#TinyLife_Objects_MapObject_ActionUpdate(TinyLife_Actions_Action_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_bool) 'TinyLife.Objects.MapObject.ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool)') is called.  
```csharp
public sealed override void Update(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Actions_MultiAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time
  
<a name='TinyLife_Actions_MultiAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time
  
<a name='TinyLife_Actions_MultiAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's current speed setting
  
  
<a name='TinyLife_Actions_MultiAction_Validate(TinyLife_Objects_Person)'></a>
## MultiAction.Validate(Person) Method
Validates this action's data.  
This is called when a map is loaded from disk.  
When returning false on this method, the action is removed from the [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person').  
```csharp
public override bool Validate(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Actions_MultiAction_Validate(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that this action belongs to
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the action is still valid (or if it has invalid data)
  
