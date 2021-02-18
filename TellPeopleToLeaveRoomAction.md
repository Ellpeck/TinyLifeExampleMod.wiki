#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions')
## TellPeopleToLeaveRoomAction Class
An action is something that a [Person](Person 'TinyLife.Objects.Person') does.  
An action is always derived from an underlying [ActionType](ActionType 'TinyLife.Actions.ActionType') that contains various action settings.  
Actions can be queued up for a person ([ActionQueue](Person-ActionQueue 'TinyLife.Objects.Person.ActionQueue')) or currently active ([CurrentActions](Person-CurrentActions 'TinyLife.Objects.Person.CurrentActions')).  
To create a more complex action, it is best to extend [MultiAction](MultiAction 'TinyLife.Actions.MultiAction').  
```csharp
public class TellPeopleToLeaveRoomAction : TinyLife.Actions.Action
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [Action](Action 'TinyLife.Actions.Action') &#129106; TellPeopleToLeaveRoomAction  
### Constructors
- [TellPeopleToLeaveRoomAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)](TellPeopleToLeaveRoomAction-TellPeopleToLeaveRoomAction(ActionType_ActionInfo) 'TinyLife.Actions.TellPeopleToLeaveRoomAction.TellPeopleToLeaveRoomAction(TinyLife.Actions.ActionType, TinyLife.Actions.ActionInfo)')
### Fields
- [ExcludedPeople](TellPeopleToLeaveRoomAction-ExcludedPeople 'TinyLife.Actions.TellPeopleToLeaveRoomAction.ExcludedPeople')
### Methods
- [Initialize()](TellPeopleToLeaveRoomAction-Initialize() 'TinyLife.Actions.TellPeopleToLeaveRoomAction.Initialize()')
- [IsCompleted()](TellPeopleToLeaveRoomAction-IsCompleted() 'TinyLife.Actions.TellPeopleToLeaveRoomAction.IsCompleted()')
- [OnCompleted(TinyLife.Actions.Action.CompletionType)](TellPeopleToLeaveRoomAction-OnCompleted(CompletionType) 'TinyLife.Actions.TellPeopleToLeaveRoomAction.OnCompleted(TinyLife.Actions.Action.CompletionType)')
