#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Utilities](./TinyLife-Utilities.md 'TinyLife.Utilities').[Extensions](./Extensions.md 'TinyLife.Utilities.Extensions')
## Extensions.BothValid(TinyLife.Actions.ActionType.CanExecuteResult, System.Func&lt;TinyLife.Actions.ActionType.CanExecuteResult&gt;) Method
A helper method to return [Valid](./ActionType-CanExecuteResult.md#ActionType-CanExecuteResult-Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') only if both passed [ActionType.CanExecuteResult](./ActionType-CanExecuteResult.md 'TinyLife.Actions.ActionType.CanExecuteResult') values are [Valid](./ActionType-CanExecuteResult.md#ActionType-CanExecuteResult-Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid').  
If this is not the case, the validity of the [result](#TinyLife-Utilities-Extensions-BothValid(TinyLife-Actions-ActionType-CanExecuteResult_System-Func-TinyLife-Actions-ActionType-CanExecuteResult-)-result 'TinyLife.Utilities.Extensions.BothValid(TinyLife.Actions.ActionType.CanExecuteResult, System.Func&lt;TinyLife.Actions.ActionType.CanExecuteResult&gt;).result') is returned if it is not [Valid](./ActionType-CanExecuteResult.md#ActionType-CanExecuteResult-Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid'), and otherwise, the validity of the [other](#TinyLife-Utilities-Extensions-BothValid(TinyLife-Actions-ActionType-CanExecuteResult_System-Func-TinyLife-Actions-ActionType-CanExecuteResult-)-other 'TinyLife.Utilities.Extensions.BothValid(TinyLife.Actions.ActionType.CanExecuteResult, System.Func&lt;TinyLife.Actions.ActionType.CanExecuteResult&gt;).other') is returned.  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult BothValid(this TinyLife.Actions.ActionType.CanExecuteResult result, System.Func<TinyLife.Actions.ActionType.CanExecuteResult> other);
```
#### Parameters
<a name='TinyLife-Utilities-Extensions-BothValid(TinyLife-Actions-ActionType-CanExecuteResult_System-Func-TinyLife-Actions-ActionType-CanExecuteResult-)-result'></a>
`result` [ActionType.CanExecuteResult](./ActionType-CanExecuteResult.md 'TinyLife.Actions.ActionType.CanExecuteResult')  
The first result  
  
<a name='TinyLife-Utilities-Extensions-BothValid(TinyLife-Actions-ActionType-CanExecuteResult_System-Func-TinyLife-Actions-ActionType-CanExecuteResult-)-other'></a>
`other` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[ActionType.CanExecuteResult](./ActionType-CanExecuteResult.md 'TinyLife.Actions.ActionType.CanExecuteResult')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')  
The second result  
  
#### Returns
[ActionType.CanExecuteResult](./ActionType-CanExecuteResult.md 'TinyLife.Actions.ActionType.CanExecuteResult')  
The validity of both results  
