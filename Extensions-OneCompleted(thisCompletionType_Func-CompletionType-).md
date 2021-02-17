#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Utilities](./TinyLife-Utilities.md 'TinyLife.Utilities').[Extensions](./Extensions.md 'TinyLife.Utilities.Extensions')
## Extensions.OneCompleted(TinyLife.Actions.Action.CompletionType, System.Func&lt;TinyLife.Actions.Action.CompletionType&gt;) Method
A helper method to return [Active](./Action-CompletionType.md#Action-CompletionType-Active 'TinyLife.Actions.Action.CompletionType.Active') if both of the completion types are [Active](./Action-CompletionType.md#Action-CompletionType-Active 'TinyLife.Actions.Action.CompletionType.Active').  
If this is not the case, the first completion type that is different is returned.  
```csharp
public static TinyLife.Actions.Action.CompletionType OneCompleted(this TinyLife.Actions.Action.CompletionType type, System.Func<TinyLife.Actions.Action.CompletionType> other);
```
#### Parameters
<a name='TinyLife-Utilities-Extensions-OneCompleted(TinyLife-Actions-Action-CompletionType_System-Func-TinyLife-Actions-Action-CompletionType-)-type'></a>
`type` [Action.CompletionType](./Action-CompletionType.md 'TinyLife.Actions.Action.CompletionType')  
The first completion type  
  
<a name='TinyLife-Utilities-Extensions-OneCompleted(TinyLife-Actions-Action-CompletionType_System-Func-TinyLife-Actions-Action-CompletionType-)-other'></a>
`other` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[Action.CompletionType](./Action-CompletionType.md 'TinyLife.Actions.Action.CompletionType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')  
A function to gather the second completion type  
  
#### Returns
[Action.CompletionType](./Action-CompletionType.md 'TinyLife.Actions.Action.CompletionType')  
The first non-active completion type, or [Active](./Action-CompletionType.md#Action-CompletionType-Active 'TinyLife.Actions.Action.CompletionType.Active') if there is none  
