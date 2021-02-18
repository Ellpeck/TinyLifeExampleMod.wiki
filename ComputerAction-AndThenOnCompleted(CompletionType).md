#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[ComputerAction](ComputerAction 'TinyLife.Actions.ComputerAction')
## ComputerAction.AndThenOnCompleted(TinyLife.Actions.Action.CompletionType) Method
MultiAction version of [OnCompleted(TinyLife.Actions.Action.CompletionType)](MultiAction-OnCompleted(CompletionType) 'TinyLife.Actions.MultiAction.OnCompleted(TinyLife.Actions.Action.CompletionType)').  
This method gets called when the main action completes.  
This is also called before [CreateNextActions(TinyLife.Actions.Action.CompletionType)](MultiAction-CreateNextActions(CompletionType) 'TinyLife.Actions.MultiAction.CreateNextActions(TinyLife.Actions.Action.CompletionType)') is called.  
```csharp
protected override void AndThenOnCompleted(TinyLife.Actions.Action.CompletionType type);
```
#### Parameters
<a name='TinyLife-Actions-ComputerAction-AndThenOnCompleted(TinyLife-Actions-Action-CompletionType)-type'></a>
`type` [Action.CompletionType](Action-CompletionType 'TinyLife.Actions.Action.CompletionType')  
The completion of the main action  
  
