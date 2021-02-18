#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[ActionType](ActionType 'TinyLife.Actions.ActionType')
## ActionType.HasChair(TinyLife.Actions.ActionInfo, bool) Method
A helper method intended to be used with [ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)](ActionType-CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines if the given object is sat on a table or desk that has a chair.  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult HasChair(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife-Actions-ActionType-HasChair(TinyLife-Actions-ActionInfo_bool)-info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info  
  
<a name='TinyLife-Actions-ActionType-HasChair(TinyLife-Actions-ActionInfo_bool)-automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not this action is started automatically. This property is unused, but present for ease of use with [CanExecute](ActionType-TypeSettings-CanExecute 'TinyLife.Actions.ActionType.TypeSettings.CanExecute')  
  
#### Returns
[ActionType.CanExecuteResult](ActionType-CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](ActionType-CanExecuteResult#ActionType-CanExecuteResult-Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if there is a chair, [NoChair](ActionType-CanExecuteResult#ActionType-CanExecuteResult-NoChair 'TinyLife.Actions.ActionType.CanExecuteResult.NoChair') if there is no valid chair  
