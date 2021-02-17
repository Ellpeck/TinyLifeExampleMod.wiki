#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionType](./ActionType.md 'TinyLife.Actions.ActionType')
## ActionType.IsNotEmbarrassed(TinyLife.Actions.ActionInfo, bool) Method
A helper method intended to be used with [ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)](./ActionType-CanExecuteDelegate(ActionInfo_bool).md 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines if the person is [TinyLife.Emotions.EmotionType.Embarrassed](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Embarrassed 'TinyLife.Emotions.EmotionType.Embarrassed') or not  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult IsNotEmbarrassed(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife-Actions-ActionType-IsNotEmbarrassed(TinyLife-Actions-ActionInfo_bool)-info'></a>
`info` [ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')  
The action info  
  
<a name='TinyLife-Actions-ActionType-IsNotEmbarrassed(TinyLife-Actions-ActionInfo_bool)-automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic (unused)  
  
#### Returns
[ActionType.CanExecuteResult](./ActionType-CanExecuteResult.md 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](./ActionType-CanExecuteResult.md#ActionType-CanExecuteResult-Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if the person is not embarrassed, [TooEmbarrassed](./ActionType-CanExecuteResult.md#ActionType-CanExecuteResult-TooEmbarrassed 'TinyLife.Actions.ActionType.CanExecuteResult.TooEmbarrassed') otherwise  
