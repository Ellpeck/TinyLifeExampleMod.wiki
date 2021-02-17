#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Utilities](./TinyLife-Utilities.md 'TinyLife.Utilities').[Extensions](./Extensions.md 'TinyLife.Utilities.Extensions')
## Extensions.BothCompleted(TinyLife.Actions.Action.CompletionType, System.Func&lt;TinyLife.Actions.Action.CompletionType&gt;) Method
A helper method to return [Active](./Action-CompletionType.md#Action-CompletionType-Active 'TinyLife.Actions.Action.CompletionType.Active') if one of the completion types is [Active](./Action-CompletionType.md#Action-CompletionType-Active 'TinyLife.Actions.Action.CompletionType.Active').  
If this is not the case, the first completion type that is different is returned.  
```csharp
public static TinyLife.Actions.Action.CompletionType BothCompleted(this TinyLife.Actions.Action.CompletionType type, System.Func<TinyLife.Actions.Action.CompletionType> other);
```
#### Parameters
<a name='TinyLife-Utilities-Extensions-BothCompleted(TinyLife-Actions-Action-CompletionType_System-Func-TinyLife-Actions-Action-CompletionType-)-type'></a>
`type` [Action.CompletionType](./Action-CompletionType.md 'TinyLife.Actions.Action.CompletionType')  
The first completion type  
  
<a name='TinyLife-Utilities-Extensions-BothCompleted(TinyLife-Actions-Action-CompletionType_System-Func-TinyLife-Actions-Action-CompletionType-)-other'></a>
`other` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[Action.CompletionType](./Action-CompletionType.md 'TinyLife.Actions.Action.CompletionType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')  
A function to gather the second completion type  
  
#### Returns
[Action.CompletionType](./Action-CompletionType.md 'TinyLife.Actions.Action.CompletionType')  
[Active](./Action-CompletionType.md#Action-CompletionType-Active 'TinyLife.Actions.Action.CompletionType.Active') if one of the completion types is [Active](./Action-CompletionType.md#Action-CompletionType-Active 'TinyLife.Actions.Action.CompletionType.Active'), or the [other](#TinyLife-Utilities-Extensions-BothCompleted(TinyLife-Actions-Action-CompletionType_System-Func-TinyLife-Actions-Action-CompletionType-)-other 'TinyLife.Utilities.Extensions.BothCompleted(TinyLife.Actions.Action.CompletionType, System.Func&lt;TinyLife.Actions.Action.CompletionType&gt;).other')'s completion type  
