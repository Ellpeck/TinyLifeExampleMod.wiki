#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[TellPeopleToLeaveRoomAction](TellPeopleToLeaveRoomAction 'TinyLife.Actions.TellPeopleToLeaveRoomAction')
## TellPeopleToLeaveRoomAction.IsCompleted() Method
This method is called every update frame by a [Person](Action-Person 'TinyLife.Actions.Action.Person') if this action [IsCurrent](Action-IsCurrent 'TinyLife.Actions.Action.IsCurrent') to check if it should be stopped.  
If this returns a result other than [Completed](Action-CompletionType#Action-CompletionType-Completed 'TinyLife.Actions.Action.CompletionType.Completed'), [OnCompleted(TinyLife.Actions.Action.CompletionType)](Action-OnCompleted(CompletionType) 'TinyLife.Actions.Action.OnCompleted(TinyLife.Actions.Action.CompletionType)') will be called and the action is stopped.  
By default, only [ForceFail](Action-ForceFail 'TinyLife.Actions.Action.ForceFail') modifies the completion type, otherwise [Active](Action-CompletionType#Action-CompletionType-Active 'TinyLife.Actions.Action.CompletionType.Active') is returned.  
```csharp
public override TinyLife.Actions.Action.CompletionType IsCompleted();
```
#### Returns
[Action.CompletionType](Action-CompletionType 'TinyLife.Actions.Action.CompletionType')  
The current completion type of this action  
