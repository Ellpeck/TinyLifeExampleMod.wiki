#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionType](./ActionType.md 'TinyLife.Actions.ActionType').[ActionType.TypeSettings](./ActionType-TypeSettings.md 'TinyLife.Actions.ActionType.TypeSettings')
## ActionType.TypeSettings.CanExecute Field
A delegate that returns a [ActionType.CanExecuteResult](./ActionType-CanExecuteResult.md 'TinyLife.Actions.ActionType.CanExecuteResult') based on whether the given situation allows this action to be executed.  
This value is initialized always return [Valid](./ActionType-CanExecuteResult.md#ActionType-CanExecuteResult-Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid').  
```csharp
public CanExecuteDelegate CanExecute;
```
#### Field Value
[ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)](./ActionType-CanExecuteDelegate(ActionInfo_bool).md 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)')  
