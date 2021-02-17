#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionType](./ActionType.md 'TinyLife.Actions.ActionType')
## ActionType.CanPlaceHeldItem(TinyLife.Actions.ActionInfo, bool) Method
A helper method intended to be used with [ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)](./ActionType-CanExecuteDelegate(ActionInfo_bool).md 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines whether or not the item that is currently held by the given person can be placed in an object spot on the given object.  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult CanPlaceHeldItem(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife-Actions-ActionType-CanPlaceHeldItem(TinyLife-Actions-ActionInfo_bool)-info'></a>
`info` [ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')  
The action info  
  
<a name='TinyLife-Actions-ActionType-CanPlaceHeldItem(TinyLife-Actions-ActionInfo_bool)-automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not this action is started automatically. This property is unused, but present for ease of use with [CanExecute](./ActionType-TypeSettings-CanExecute.md 'TinyLife.Actions.ActionType.TypeSettings.CanExecute')  
  
#### Returns
[ActionType.CanExecuteResult](./ActionType-CanExecuteResult.md 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](./ActionType-CanExecuteResult.md#ActionType-CanExecuteResult-Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if the object has a free object spot, otherwise [Hidden](./ActionType-CanExecuteResult.md#ActionType-CanExecuteResult-Hidden 'TinyLife.Actions.ActionType.CanExecuteResult.Hidden')  
