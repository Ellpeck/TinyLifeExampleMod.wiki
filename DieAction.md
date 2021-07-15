#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## DieAction Class
An action that is invoked when a [Person](Person 'TinyLife.Objects.Person') should [Die(DeathReason, bool)](Person#TinyLife_Objects_Person_Die(TinyLife_Objects_Person_DeathReason_bool) 'TinyLife.Objects.Person.Die(TinyLife.Objects.Person.DeathReason, bool)').  
All default [DeathReason](Person_DeathReason 'TinyLife.Objects.Person.DeathReason') values are handled by this action.  
To enqueue this action efficiently, use [Enqueue(Person, DeathReason)](DieAction#TinyLife_Actions_DieAction_Enqueue(TinyLife_Objects_Person_TinyLife_Objects_Person_DeathReason) 'TinyLife.Actions.DieAction.Enqueue(TinyLife.Objects.Person, TinyLife.Objects.Person.DeathReason)').  
```csharp
public class DieAction : TinyLife.Actions.Action
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; DieAction  
### Constructors
<a name='TinyLife_Actions_DieAction_DieAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)'></a>
## DieAction.DieAction(ActionType, ActionInfo) Constructor
Creates a new action from the given [ActionType](ActionType 'TinyLife.Actions.ActionType')
```csharp
public DieAction(TinyLife.Actions.ActionType type, TinyLife.Actions.ActionInfo info);
```
#### Parameters
<a name='TinyLife_Actions_DieAction_DieAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type to create this action from
  
<a name='TinyLife_Actions_DieAction_DieAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The information for this action
  
  
### Fields
<a name='TinyLife_Actions_DieAction_Reason'></a>
## DieAction.Reason Field
The reason of death  
```csharp
public DeathReason Reason;
```
#### Field Value
[DeathReason](Person_DeathReason 'TinyLife.Objects.Person.DeathReason')
  
### Methods
<a name='TinyLife_Actions_DieAction_CanCancel(TinyLife_Actions_Action)'></a>
## DieAction.CanCancel(Action) Method
Returns whether or not this action can be canceled by the given outside source.  
Note that the outside source can be null, and if it is, it means that the player canceled the action manually.  
By default, actions can only be canceled if the [cancelSource](DieAction#TinyLife_Actions_DieAction_CanCancel(TinyLife_Actions_Action)_cancelSource 'TinyLife.Actions.DieAction.CanCancel(TinyLife.Actions.Action).cancelSource') is null.  
```csharp
public override bool CanCancel(TinyLife.Actions.Action cancelSource);
```
#### Parameters
<a name='TinyLife_Actions_DieAction_CanCancel(TinyLife_Actions_Action)_cancelSource'></a>
`cancelSource` [Action](Action 'TinyLife.Actions.Action')  
The source of the cancelation, or null if the player canceled it
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the action can be canceled
  
<a name='TinyLife_Actions_DieAction_CanEnqueueConversation(TinyLife_Objects_Person_TinyLife_Actions_ActionType)'></a>
## DieAction.CanEnqueueConversation(Person, ActionType) Method
Returns true if the given [person](DieAction#TinyLife_Actions_DieAction_CanEnqueueConversation(TinyLife_Objects_Person_TinyLife_Actions_ActionType)_person 'TinyLife.Actions.DieAction.CanEnqueueConversation(TinyLife.Objects.Person, TinyLife.Actions.ActionType).person') can (automatically) enqueue a social action with the [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person') that is executing this action.  
Note that enqueueing a social action manually is still possible even if this method returns false.  
By default, only [TinyLife.Actions.SleepAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.SleepAction 'TinyLife.Actions.SleepAction') returns false on this method.  
```csharp
protected override bool CanEnqueueConversation(TinyLife.Objects.Person person, TinyLife.Actions.ActionType type);
```
#### Parameters
<a name='TinyLife_Actions_DieAction_CanEnqueueConversation(TinyLife_Objects_Person_TinyLife_Actions_ActionType)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that wants to converse with us
  
<a name='TinyLife_Actions_DieAction_CanEnqueueConversation(TinyLife_Objects_Person_TinyLife_Actions_ActionType)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type of action that should be enqueued
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not enqueueing a social action is possible
  
<a name='TinyLife_Actions_DieAction_Enqueue(TinyLife_Objects_Person_TinyLife_Objects_Person_DeathReason)'></a>
## DieAction.Enqueue(Person, DeathReason) Method
Enqueues a [DieAction](DieAction 'TinyLife.Actions.DieAction') for the given [Person](Person 'TinyLife.Objects.Person').  
The enqueued action receives priority, and all other current actions are canceled.  
```csharp
public static void Enqueue(TinyLife.Objects.Person person, TinyLife.Objects.Person.DeathReason reason);
```
#### Parameters
<a name='TinyLife_Actions_DieAction_Enqueue(TinyLife_Objects_Person_TinyLife_Objects_Person_DeathReason)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that should die
  
<a name='TinyLife_Actions_DieAction_Enqueue(TinyLife_Objects_Person_TinyLife_Objects_Person_DeathReason)_reason'></a>
`reason` [DeathReason](Person_DeathReason 'TinyLife.Objects.Person.DeathReason')  
The reason for their death
  
  
<a name='TinyLife_Actions_DieAction_GetDisplayName()'></a>
## DieAction.GetDisplayName() Method
Returns a localized string that explains this action in short.  
By default, this method returns [GetDisplayName(ActionInfo, bool)](ActionType#TinyLife_Actions_ActionType_GetDisplayName(TinyLife_Actions_ActionInfo_bool) 'TinyLife.Actions.ActionType.GetDisplayName(TinyLife.Actions.ActionInfo, bool)').  
```csharp
public override string GetDisplayName();
```
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
This action's display name
  
<a name='TinyLife_Actions_DieAction_Initialize()'></a>
## DieAction.Initialize() Method
This method is called when the action is first started by a [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person').  
Note that it is not called when the action gets added to the [ActionQueue](Person#TinyLife_Objects_Person_ActionQueue 'TinyLife.Objects.Person.ActionQueue'), but when it is moved to [CurrentActions](Person#TinyLife_Objects_Person_CurrentActions 'TinyLife.Objects.Person.CurrentActions').  
```csharp
public override void Initialize();
```
  
<a name='TinyLife_Actions_DieAction_IsCompleted()'></a>
## DieAction.IsCompleted() Method
This method is called every update frame by a [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person') if this action [IsCurrent](Action#TinyLife_Actions_Action_IsCurrent 'TinyLife.Actions.Action.IsCurrent') to check if it should be stopped.  
If this returns a result other than [Completed](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Completed 'TinyLife.Actions.Action.CompletionType.Completed'), [OnCompleted(CompletionType)](Action#TinyLife_Actions_Action_OnCompleted(TinyLife_Actions_Action_CompletionType) 'TinyLife.Actions.Action.OnCompleted(TinyLife.Actions.Action.CompletionType)') will be called and the action is stopped.  
By default, only [ForceFail](Action#TinyLife_Actions_Action_ForceFail 'TinyLife.Actions.Action.ForceFail') modifies the completion type, otherwise [Active](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Active 'TinyLife.Actions.Action.CompletionType.Active') is returned.  
```csharp
public override TinyLife.Actions.Action.CompletionType IsCompleted();
```
#### Returns
[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The current completion type of this action
  
<a name='TinyLife_Actions_DieAction_OnCompleted(TinyLife_Actions_Action_CompletionType)'></a>
## DieAction.OnCompleted(CompletionType) Method
This method is called when this action [IsCompleted()](Action#TinyLife_Actions_Action_IsCompleted() 'TinyLife.Actions.Action.IsCompleted()'), or if it is canceled from an outside source.  
Note that, if this method is called as a result of [IsCompleted()](Action#TinyLife_Actions_Action_IsCompleted() 'TinyLife.Actions.Action.IsCompleted()'), the [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType') passed will be the same.  
```csharp
public override void OnCompleted(TinyLife.Actions.Action.CompletionType type);
```
#### Parameters
<a name='TinyLife_Actions_DieAction_OnCompleted(TinyLife_Actions_Action_CompletionType)_type'></a>
`type` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The type that this action completed with
  
  
<a name='TinyLife_Actions_DieAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)'></a>
## DieAction.Update(GameTime, TimeSpan, GameSpeed) Method
This method is called every update frame if this action [IsCurrent](Action#TinyLife_Actions_Action_IsCurrent 'TinyLife.Actions.Action.IsCurrent').  
By default, only the [ElapsedTime](Action#TinyLife_Actions_Action_ElapsedTime 'TinyLife.Actions.Action.ElapsedTime') is modified in this method and [ActionUpdate(Action, GameTime, TimeSpan, GameSpeed, bool)](MapObject#TinyLife_Objects_MapObject_ActionUpdate(TinyLife_Actions_Action_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_bool) 'TinyLife.Objects.MapObject.ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool)') is called.  
```csharp
public override void Update(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife_Actions_DieAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time
  
<a name='TinyLife_Actions_DieAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time
  
<a name='TinyLife_Actions_DieAction_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's current speed setting
  
  
