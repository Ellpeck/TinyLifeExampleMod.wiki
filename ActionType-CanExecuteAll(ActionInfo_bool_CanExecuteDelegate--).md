#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionType](./ActionType.md 'TinyLife.Actions.ActionType')
## ActionType.CanExecuteAll(TinyLife.Actions.ActionInfo, bool, TinyLife.Actions.ActionType.CanExecuteDelegate[]) Method
A helper method intended to be used with [ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)](./ActionType-CanExecuteDelegate(ActionInfo_bool).md 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines if all of the passed [ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)](./ActionType-CanExecuteDelegate(ActionInfo_bool).md 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') checks pass.  
If one of the passed checks does not pass, its result is returned. If all of them pass, [Valid](./ActionType-CanExecuteResult.md#ActionType-CanExecuteResult-Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') is returned.  
This method is designed to be used with the other helper methods in this class, for example:  
```csharp

CanExecuteAll(info, automatic, HasChair, IsFunctional, IsEmptyHanded)

```  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult CanExecuteAll(TinyLife.Actions.ActionInfo info, bool automatic, params TinyLife.Actions.ActionType.CanExecuteDelegate[] conditions);
```
#### Parameters
<a name='TinyLife-Actions-ActionType-CanExecuteAll(TinyLife-Actions-ActionInfo_bool_TinyLife-Actions-ActionType-CanExecuteDelegate--)-info'></a>
`info` [ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')  
The action info  
  
<a name='TinyLife-Actions-ActionType-CanExecuteAll(TinyLife-Actions-ActionInfo_bool_TinyLife-Actions-ActionType-CanExecuteDelegate--)-automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic  
  
<a name='TinyLife-Actions-ActionType-CanExecuteAll(TinyLife-Actions-ActionInfo_bool_TinyLife-Actions-ActionType-CanExecuteDelegate--)-conditions'></a>
`conditions` [ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)](./ActionType-CanExecuteDelegate(ActionInfo_bool).md 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The conditions that should be checked  
  
#### Returns
[ActionType.CanExecuteResult](./ActionType-CanExecuteResult.md 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](./ActionType-CanExecuteResult.md#ActionType-CanExecuteResult-Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if all of the conditions are valid, else the first invalid result  
