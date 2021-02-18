#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[GoHereAction](GoHereAction 'TinyLife.Actions.GoHereAction')
## GoHereAction.ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType) Method
A method that returns whether or not this main action should fail if the previous or next [completedAction](#TinyLife-Actions-GoHereAction-ShouldFail(TinyLife-Actions-Action_TinyLife-Actions-Action-CompletionType)-completedAction 'TinyLife.Actions.GoHereAction.ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType).completedAction') completed with the given [completion](#TinyLife-Actions-GoHereAction-ShouldFail(TinyLife-Actions-Action_TinyLife-Actions-Action-CompletionType)-completion 'TinyLife.Actions.GoHereAction.ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType).completion').  
By default, this method returns true only if [completion](#TinyLife-Actions-GoHereAction-ShouldFail(TinyLife-Actions-Action_TinyLife-Actions-Action-CompletionType)-completion 'TinyLife.Actions.GoHereAction.ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType).completion') is not [Completed](Action-CompletionType#Action-CompletionType-Completed 'TinyLife.Actions.Action.CompletionType.Completed').  
```csharp
protected override bool ShouldFail(TinyLife.Actions.Action completedAction, TinyLife.Actions.Action.CompletionType completion);
```
#### Parameters
<a name='TinyLife-Actions-GoHereAction-ShouldFail(TinyLife-Actions-Action_TinyLife-Actions-Action-CompletionType)-completedAction'></a>
`completedAction` [Action](Action 'TinyLife.Actions.Action')  
The action that has completed  
  
<a name='TinyLife-Actions-GoHereAction-ShouldFail(TinyLife-Actions-Action_TinyLife-Actions-Action-CompletionType)-completion'></a>
`completion` [Action.CompletionType](Action-CompletionType 'TinyLife.Actions.Action.CompletionType')  
The completion type of the action  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if we should fail due to this completion  
