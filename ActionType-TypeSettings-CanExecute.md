#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[ActionType](ActionType 'TinyLife.Actions.ActionType').[ActionType.TypeSettings](ActionType-TypeSettings 'TinyLife.Actions.ActionType.TypeSettings')
## ActionType.TypeSettings.CanExecute Field
A delegate that returns a [ActionType.CanExecuteResult](ActionType-CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult') based on whether the given situation allows this action to be executed.  
This value is initialized always return [Valid](ActionType-CanExecuteResult#ActionType-CanExecuteResult-Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid').  
```csharp
public CanExecuteDelegate CanExecute;
```
#### Field Value
[ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)](ActionType-CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)')  
