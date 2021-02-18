#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[TalkAction](TalkAction 'TinyLife.Actions.TalkAction').[TalkAction.TalkSettings](TalkAction-TalkSettings 'TinyLife.Actions.TalkAction.TalkSettings')
## TalkAction.TalkSettings.CanExecute Field
A function that returns whether this action can currently be executed.  
If this is null, the action can always be executed (if the [RequiredSkill](TalkAction-TalkSettings-RequiredSkill 'TinyLife.Actions.TalkAction.TalkSettings.RequiredSkill') is present).  
```csharp
public CanExecuteDelegate CanExecute;
```
#### Field Value
[ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)](ActionType-CanExecuteDelegate(ActionInfo_bool) 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)')  
