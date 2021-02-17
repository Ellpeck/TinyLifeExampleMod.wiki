#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionType](./ActionType.md 'TinyLife.Actions.ActionType')
## ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool) Delegate
A delegate method used for [CanExecute](./ActionType-TypeSettings-CanExecute.md 'TinyLife.Actions.ActionType.TypeSettings.CanExecute')  
```csharp
public delegate TinyLife.Actions.ActionType.CanExecuteResult ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife-Actions-ActionType-CanExecuteDelegate(TinyLife-Actions-ActionInfo_bool)-info'></a>
`info` [ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')  
The action info  
  
<a name='TinyLife-Actions-ActionType-CanExecuteDelegate(TinyLife-Actions-ActionInfo_bool)-automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the action was started by a [PersonAi](./PersonAi.md 'TinyLife.Objects.PersonAi') rather than manually  
  
#### Returns
[ActionType.CanExecuteResult](./ActionType-CanExecuteResult.md 'TinyLife.Actions.ActionType.CanExecuteResult')  
