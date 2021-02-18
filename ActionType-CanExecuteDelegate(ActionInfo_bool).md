#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[ActionType](ActionType 'TinyLife.Actions.ActionType')
## ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool) Delegate
A delegate method used for [CanExecute](ActionType-TypeSettings-CanExecute 'TinyLife.Actions.ActionType.TypeSettings.CanExecute')  
```csharp
public delegate TinyLife.Actions.ActionType.CanExecuteResult ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife-Actions-ActionType-CanExecuteDelegate(TinyLife-Actions-ActionInfo_bool)-info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info  
  
<a name='TinyLife-Actions-ActionType-CanExecuteDelegate(TinyLife-Actions-ActionInfo_bool)-automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the action was started by a [PersonAi](PersonAi 'TinyLife.Objects.PersonAi') rather than manually  
  
#### Returns
[ActionType.CanExecuteResult](ActionType-CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
