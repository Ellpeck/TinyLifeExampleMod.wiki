#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## TellPeopleToLeaveRoomAction Class
An action is something that a [Person](Person 'TinyLife.Objects.Person') does.  
An action is always derived from an underlying [ActionType](ActionType 'TinyLife.Actions.ActionType') that contains various action settings.  
Actions can be queued up for a person ([ActionQueue](Person#TinyLife_Objects_Person_ActionQueue 'TinyLife.Objects.Person.ActionQueue')) or currently active ([CurrentActions](Person#TinyLife_Objects_Person_CurrentActions 'TinyLife.Objects.Person.CurrentActions')).  
To create a more complex action, it is best to extend [MultiAction](MultiAction 'TinyLife.Actions.MultiAction').  
```csharp
public class TellPeopleToLeaveRoomAction : TinyLife.Actions.Action
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; TellPeopleToLeaveRoomAction  
### Constructors
<a name='TinyLife_Actions_TellPeopleToLeaveRoomAction_TellPeopleToLeaveRoomAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)'></a>
## TellPeopleToLeaveRoomAction.TellPeopleToLeaveRoomAction(ActionType, ActionInfo) Constructor
Creates a new action from the given [ActionType](ActionType 'TinyLife.Actions.ActionType')
```csharp
public TellPeopleToLeaveRoomAction(TinyLife.Actions.ActionType type, TinyLife.Actions.ActionInfo info);
```
#### Parameters
<a name='TinyLife_Actions_TellPeopleToLeaveRoomAction_TellPeopleToLeaveRoomAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_type'></a>
`type` [ActionType](ActionType 'TinyLife.Actions.ActionType')  
The type to create this action from
  
<a name='TinyLife_Actions_TellPeopleToLeaveRoomAction_TellPeopleToLeaveRoomAction(TinyLife_Actions_ActionType_TinyLife_Actions_ActionInfo)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The information for this action
  
  
### Fields
<a name='TinyLife_Actions_TellPeopleToLeaveRoomAction_ExcludedPeople'></a>
## TellPeopleToLeaveRoomAction.ExcludedPeople Field
A list of [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid') ids of [Person](Person 'TinyLife.Objects.Person') objects that should not be asked to leave the room  
```csharp
public readonly List<Guid> ExcludedPeople;
```
#### Field Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
### Methods
<a name='TinyLife_Actions_TellPeopleToLeaveRoomAction_Initialize()'></a>
## TellPeopleToLeaveRoomAction.Initialize() Method
This method is called when the action is first started by a [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person').  
Note that it is not called when the action gets added to the [ActionQueue](Person#TinyLife_Objects_Person_ActionQueue 'TinyLife.Objects.Person.ActionQueue'), but when it is moved to [CurrentActions](Person#TinyLife_Objects_Person_CurrentActions 'TinyLife.Objects.Person.CurrentActions').  
```csharp
public override void Initialize();
```
  
<a name='TinyLife_Actions_TellPeopleToLeaveRoomAction_IsCompleted()'></a>
## TellPeopleToLeaveRoomAction.IsCompleted() Method
This method is called every update frame by a [Person](Action#TinyLife_Actions_Action_Person 'TinyLife.Actions.Action.Person') if this action [IsCurrent](Action#TinyLife_Actions_Action_IsCurrent 'TinyLife.Actions.Action.IsCurrent') to check if it should be stopped.  
If this returns a result other than [Completed](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Completed 'TinyLife.Actions.Action.CompletionType.Completed'), [OnCompleted(CompletionType)](Action#TinyLife_Actions_Action_OnCompleted(TinyLife_Actions_Action_CompletionType) 'TinyLife.Actions.Action.OnCompleted(TinyLife.Actions.Action.CompletionType)') will be called and the action is stopped.  
By default, only [ForceFail](Action#TinyLife_Actions_Action_ForceFail 'TinyLife.Actions.Action.ForceFail') modifies the completion type, otherwise [Active](Action_CompletionType#TinyLife_Actions_Action_CompletionType_Active 'TinyLife.Actions.Action.CompletionType.Active') is returned.  
```csharp
public override TinyLife.Actions.Action.CompletionType IsCompleted();
```
#### Returns
[CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The current completion type of this action
  
<a name='TinyLife_Actions_TellPeopleToLeaveRoomAction_OnCompleted(TinyLife_Actions_Action_CompletionType)'></a>
## TellPeopleToLeaveRoomAction.OnCompleted(CompletionType) Method
This method is called when this action [IsCompleted()](Action#TinyLife_Actions_Action_IsCompleted() 'TinyLife.Actions.Action.IsCompleted()'), or if it is canceled from an outside source.  
Note that, if this method is called as a result of [IsCompleted()](Action#TinyLife_Actions_Action_IsCompleted() 'TinyLife.Actions.Action.IsCompleted()'), the [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType') passed will be the same.  
```csharp
public override void OnCompleted(TinyLife.Actions.Action.CompletionType type);
```
#### Parameters
<a name='TinyLife_Actions_TellPeopleToLeaveRoomAction_OnCompleted(TinyLife_Actions_Action_CompletionType)_type'></a>
`type` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The type that this action completed with
  
  
