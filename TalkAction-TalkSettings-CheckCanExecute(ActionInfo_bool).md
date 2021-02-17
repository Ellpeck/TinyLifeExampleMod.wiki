#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[TalkAction](./TalkAction.md 'TinyLife.Actions.TalkAction').[TalkAction.TalkSettings](./TalkAction-TalkSettings.md 'TinyLife.Actions.TalkAction.TalkSettings')
## TalkAction.TalkSettings.CheckCanExecute(TinyLife.Actions.ActionInfo, bool) Method
Checks whether this [TalkAction.TalkSettings](./TalkAction-TalkSettings.md 'TinyLife.Actions.TalkAction.TalkSettings') instance is currently able to be executed.  
This takes into account all of the parameters, including [CanExecute](./TalkAction-TalkSettings-CanExecute.md 'TinyLife.Actions.TalkAction.TalkSettings.CanExecute'), [RequiredSkill](./TalkAction-TalkSettings-RequiredSkill.md 'TinyLife.Actions.TalkAction.TalkSettings.RequiredSkill') and [RequiredEmotion](./TalkAction-TalkSettings-RequiredEmotion.md 'TinyLife.Actions.TalkAction.TalkSettings.RequiredEmotion').  
```csharp
public TinyLife.Actions.ActionType.CanExecuteResult CheckCanExecute(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife-Actions-TalkAction-TalkSettings-CheckCanExecute(TinyLife-Actions-ActionInfo_bool)-info'></a>
`info` [ActionInfo](./ActionInfo.md 'TinyLife.Actions.ActionInfo')  
The action info  
  
<a name='TinyLife-Actions-TalkAction-TalkSettings-CheckCanExecute(TinyLife-Actions-ActionInfo_bool)-automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic  
  
#### Returns
[ActionType.CanExecuteResult](./ActionType-CanExecuteResult.md 'TinyLife.Actions.ActionType.CanExecuteResult')  
The execution validity result  
