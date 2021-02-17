#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Actions](./TinyLife-Actions.md 'TinyLife.Actions').[MultiAction](./MultiAction.md 'TinyLife.Actions.MultiAction')
## MultiAction.AndThenUpdate(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed) Method
MultiAction version of [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./MultiAction-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.Actions.MultiAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)').  
This method is called every update frame while the main action is active.  
By default, only [MainElapsedTime](./MultiAction-MainElapsedTime.md 'TinyLife.Actions.MultiAction.MainElapsedTime') is increased.  
```csharp
protected virtual void AndThenUpdate(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife-Actions-MultiAction-AndThenUpdate(Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed)-time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time  
  
<a name='TinyLife-Actions-MultiAction-AndThenUpdate(Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed)-passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time  
  
<a name='TinyLife-Actions-MultiAction-AndThenUpdate(Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed)-speed'></a>
`speed` [GameSpeed](./GameSpeed.md 'TinyLife.GameSpeed')  
The game's speed  
  
