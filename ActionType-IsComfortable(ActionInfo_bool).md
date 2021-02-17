#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[ActionType](./ActionType.md 'TinyLife.Actions.ActionType')
## ActionType.IsComfortable(TinyLife.Actions.ActionInfo, bool) Method
A helper method intended to be used with [ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)](./ActionType-CanExecuteDelegate(ActionInfo_bool).md 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)') that determines if the person is comfortable enough to execute an action.  
A comfortable person is one that doesn't have the [TinyLife.Emotions.EmotionType.Uncomfortable](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Uncomfortable 'TinyLife.Emotions.EmotionType.Uncomfortable') or [TinyLife.Emotions.EmotionType.Sad](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Sad 'TinyLife.Emotions.EmotionType.Sad') emotions.  
```csharp
public static TinyLife.Actions.ActionType.CanExecuteResult IsComfortable(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife-Actions-ActionType-IsComfortable(TinyLife-Actions-ActionInfo_bool)-info'></a>
`info` [ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')  
The action info  
  
<a name='TinyLife-Actions-ActionType-IsComfortable(TinyLife-Actions-ActionInfo_bool)-automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic (unused)  
  
#### Returns
[ActionType.CanExecuteResult](./ActionType-CanExecuteResult.md 'TinyLife.Actions.ActionType.CanExecuteResult')  
[Valid](./ActionType-CanExecuteResult.md#ActionType-CanExecuteResult-Valid 'TinyLife.Actions.ActionType.CanExecuteResult.Valid') if the person is comfortable, [TooUncomfortable](./ActionType-CanExecuteResult.md#ActionType-CanExecuteResult-TooUncomfortable 'TinyLife.Actions.ActionType.CanExecuteResult.TooUncomfortable') otherwise  
