#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[MultiAction](./MultiAction.md 'TinyLife.Actions.MultiAction')
## MultiAction.OnBetweenActions(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType) Method
A method that is called after [ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType)](./MultiAction-ShouldFail(Action_CompletionType).md 'TinyLife.Actions.MultiAction.ShouldFail(TinyLife.Actions.Action, TinyLife.Actions.Action.CompletionType)') returns false and before the next action is started.  
If this method returns true, the next action is not started yet, meaning that this action can fulfil tasks inbetween sub-actions.  
```csharp
protected virtual bool OnBetweenActions(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed, TinyLife.Actions.Action completedAction, TinyLife.Actions.Action.CompletionType completion);
```
#### Parameters
<a name='TinyLife-Actions-MultiAction-OnBetweenActions(Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed_TinyLife-Actions-Action_TinyLife-Actions-Action-CompletionType)-time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time  
  
<a name='TinyLife-Actions-MultiAction-OnBetweenActions(Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed_TinyLife-Actions-Action_TinyLife-Actions-Action-CompletionType)-passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time  
  
<a name='TinyLife-Actions-MultiAction-OnBetweenActions(Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed_TinyLife-Actions-Action_TinyLife-Actions-Action-CompletionType)-speed'></a>
`speed` [GameSpeed](./GameSpeed.md 'TinyLife.GameSpeed')  
The game's current speed setting  
  
<a name='TinyLife-Actions-MultiAction-OnBetweenActions(Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed_TinyLife-Actions-Action_TinyLife-Actions-Action-CompletionType)-completedAction'></a>
`completedAction` [Action](./Action.md 'TinyLife.Actions.Action')  
The action that has completed  
  
<a name='TinyLife-Actions-MultiAction-OnBetweenActions(Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed_TinyLife-Actions-Action_TinyLife-Actions-Action-CompletionType)-completion'></a>
`completion` [Action.CompletionType](./Action-CompletionType.md 'TinyLife.Actions.Action.CompletionType')  
The completion type of the action that has completed  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false to start the next sub-action (or the main action), true to wait  
