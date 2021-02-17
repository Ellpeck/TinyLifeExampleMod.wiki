#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[Action](./Action.md 'TinyLife.Actions.Action')
## Action.IsCompleted() Method
This method is called every update frame by a [Person](./Action-Person.md 'TinyLife.Actions.Action.Person') if this action [IsCurrent](./Action-IsCurrent.md 'TinyLife.Actions.Action.IsCurrent') to check if it should be stopped.  
If this returns a result other than [Completed](./Action-CompletionType.md#Action-CompletionType-Completed 'TinyLife.Actions.Action.CompletionType.Completed'), [OnCompleted(TinyLife.Actions.Action.CompletionType)](./Action-OnCompleted(CompletionType).md 'TinyLife.Actions.Action.OnCompleted(TinyLife.Actions.Action.CompletionType)') will be called and the action is stopped.  
By default, only [ForceFail](./Action-ForceFail.md 'TinyLife.Actions.Action.ForceFail') modifies the completion type, otherwise [Active](./Action-CompletionType.md#Action-CompletionType-Active 'TinyLife.Actions.Action.CompletionType.Active') is returned.  
```csharp
public virtual TinyLife.Actions.Action.CompletionType IsCompleted();
```
#### Returns
[Action.CompletionType](./Action-CompletionType.md 'TinyLife.Actions.Action.CompletionType')  
The current completion type of this action  
