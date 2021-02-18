#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[MultiAction](MultiAction 'TinyLife.Actions.MultiAction')
## MultiAction.CreateNextActions(TinyLife.Actions.Action.CompletionType) Method
Return a set of actions that should be executed after this action.  
Can be empty.  
```csharp
protected virtual System.Collections.Generic.IEnumerable<TinyLife.Actions.Action> CreateNextActions(TinyLife.Actions.Action.CompletionType type);
```
#### Parameters
<a name='TinyLife-Actions-MultiAction-CreateNextActions(TinyLife-Actions-Action-CompletionType)-type'></a>
`type` [Action.CompletionType](Action-CompletionType 'TinyLife.Actions.Action.CompletionType')  
The completion of the main action  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Action](Action 'TinyLife.Actions.Action')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of actions after this action  
