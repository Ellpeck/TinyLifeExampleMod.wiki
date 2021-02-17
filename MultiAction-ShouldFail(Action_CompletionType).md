#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[MultiAction](./MultiAction.md 'TinyLife.Actions.MultiAction')
## MultiAction.ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType) Method
A method that returns whether or not this main action should fail if the previous or next [completedAction](#TinyLife-Actions-MultiAction-ShouldFail(TinyLife-Actions-Action_TinyLife-Actions-Action-CompletionType)-completedAction 'TinyLife.Actions.MultiAction.ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType).completedAction') completed with the given [completion](#TinyLife-Actions-MultiAction-ShouldFail(TinyLife-Actions-Action_TinyLife-Actions-Action-CompletionType)-completion 'TinyLife.Actions.MultiAction.ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType).completion').  
By default, this method returns true only if [completion](#TinyLife-Actions-MultiAction-ShouldFail(TinyLife-Actions-Action_TinyLife-Actions-Action-CompletionType)-completion 'TinyLife.Actions.MultiAction.ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType).completion') is not [Completed](./Action-CompletionType.md#Action-CompletionType-Completed 'TinyLife.Actions.Action.CompletionType.Completed').  
```csharp
protected virtual bool ShouldFail(TinyLife.Actions.Action completedAction, TinyLife.Actions.Action.CompletionType completion);
```
#### Parameters
<a name='TinyLife-Actions-MultiAction-ShouldFail(TinyLife-Actions-Action_TinyLife-Actions-Action-CompletionType)-completedAction'></a>
`completedAction` [Action](./Action.md 'TinyLife.Actions.Action')  
The action that has completed  
  
<a name='TinyLife-Actions-MultiAction-ShouldFail(TinyLife-Actions-Action_TinyLife-Actions-Action-CompletionType)-completion'></a>
`completion` [Action.CompletionType](./Action-CompletionType.md 'TinyLife.Actions.Action.CompletionType')  
The completion type of the action  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if we should fail due to this completion  
