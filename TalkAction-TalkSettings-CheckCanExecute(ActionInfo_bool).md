#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[TalkAction](TalkAction 'TinyLife.Actions.TalkAction').[TalkAction.TalkSettings](TalkAction-TalkSettings 'TinyLife.Actions.TalkAction.TalkSettings')
## TalkAction.TalkSettings.CheckCanExecute(TinyLife.Actions.ActionInfo, bool) Method
Checks whether this [TalkAction.TalkSettings](TalkAction-TalkSettings 'TinyLife.Actions.TalkAction.TalkSettings') instance is currently able to be executed.  
This takes into account all of the parameters, including [CanExecute](TalkAction-TalkSettings-CanExecute 'TinyLife.Actions.TalkAction.TalkSettings.CanExecute'), [RequiredSkill](TalkAction-TalkSettings-RequiredSkill 'TinyLife.Actions.TalkAction.TalkSettings.RequiredSkill') and [RequiredEmotion](TalkAction-TalkSettings-RequiredEmotion 'TinyLife.Actions.TalkAction.TalkSettings.RequiredEmotion').  
```csharp
public TinyLife.Actions.ActionType.CanExecuteResult CheckCanExecute(TinyLife.Actions.ActionInfo info, bool automatic);
```
#### Parameters
<a name='TinyLife-Actions-TalkAction-TalkSettings-CheckCanExecute(TinyLife-Actions-ActionInfo_bool)-info'></a>
`info` [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The action info  
  
<a name='TinyLife-Actions-TalkAction-TalkSettings-CheckCanExecute(TinyLife-Actions-ActionInfo_bool)-automatic'></a>
`automatic` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this action is automatic  
  
#### Returns
[ActionType.CanExecuteResult](ActionType-CanExecuteResult 'TinyLife.Actions.ActionType.CanExecuteResult')  
The execution validity result  
