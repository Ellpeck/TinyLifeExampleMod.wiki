#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[ActionType](ActionType 'TinyLife.Actions.ActionType')
## ActionType.CanWorkAtComputer(TinyLife.Actions.ActionInfo, bool) Method
A helper method intended to be used with [ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)](ActionType-CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines if the action object (which is expected to be a computer) meets all of the criteria for working at it  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult CanWorkAtComputer(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife-Actions-ActionType-CanWorkAtComputer(TinyLife-Actions-ActionInfo_bool)-info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info  
  
<a name='TinyLife-Actions-ActionType-CanWorkAtComputer(TinyLife-Actions-ActionInfo_bool)-automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic (unused)  
  
#### Returns
[ActionType.CanExecuteResult](ActionType-CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](ActionType-CanExecuteResult#ActionType-CanExecuteResult-Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if the computer can be worked at, several possible results like [NoChair](ActionType-CanExecuteResult#ActionType-CanExecuteResult-NoChair 'TinyLife.Actions.ActionType.CanExecuteResult.NoChair') and [HoldingItem](ActionType-CanExecuteResult#ActionType-CanExecuteResult-HoldingItem 'TinyLife.Actions.ActionType.CanExecuteResult.HoldingItem') otherwise  
