#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions').[ActionType](ActionType 'TinyLife.Actions.ActionType')
## ActionType.CanExecuteDelegate(ActionInfo, bool) Delegate
A delegate method used for [CanExecute](ActionType_TypeSettings#TinyLife_Actions_ActionType_TypeSettings_CanExecute 'TinyLife.Actions.ActionType.TypeSettings.CanExecute')
```csharp
public delegate TinyLife.Actions.ActionType.CanExecuteResult ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife_Actions_ActionType_CanExecuteDelegate(TinyLife_Actions_ActionInfo_bool)_info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info
  
<a name='TinyLife_Actions_ActionType_CanExecuteDelegate(TinyLife_Actions_ActionInfo_bool)_automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the action was started by a [PersonAi](PersonAi 'TinyLife.Objects.PersonAi') rather than manually
  
#### Returns
[CanExecuteResult](ActionType_CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
