#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[TalkAction](./TalkAction.md 'TinyLife.Actions.TalkAction').[TalkAction.TalkSettings](./TalkAction-TalkSettings.md 'TinyLife.Actions.TalkAction.TalkSettings')
## TalkAction.TalkSettings.CanExecute Field
A function that returns whether this action can currently be executed.  
If this is null, the action can always be executed (if the [RequiredSkill](./TalkAction-TalkSettings-RequiredSkill.md 'TinyLife.Actions.TalkAction.TalkSettings.RequiredSkill') is present).  
```csharp
public CanExecuteDelegate CanExecute;
```
#### Field Value
[ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)](./ActionType-CanExecuteDelegate(ActionInfo_bool).md 'TinyLife.Actions.ActionType.CanExecuteDelegate(TinyLife.Actions.ActionInfo, bool)')  
