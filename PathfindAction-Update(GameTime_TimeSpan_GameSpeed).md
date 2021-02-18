#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife-Actions 'TinyLife.Actions').[PathfindAction](PathfindAction 'TinyLife.Actions.PathfindAction')
## PathfindAction.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed) Method
This method is called every update frame if this action [IsCurrent](Action-IsCurrent 'TinyLife.Actions.Action.IsCurrent').  
By default, only the [ElapsedTime](Action-ElapsedTime 'TinyLife.Actions.Action.ElapsedTime') is modified in this method and [ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool)](MapObject-ActionUpdate(Action_GameTime_TimeSpan_GameSpeed_bool) 'TinyLife.Objects.MapObject.ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool)') is called.  
```csharp
public override void Update(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed);
```
#### Parameters
<a name='TinyLife-Actions-PathfindAction-Update(Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed)-time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time  
  
<a name='TinyLife-Actions-PathfindAction-Update(Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed)-passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in game time  
  
<a name='TinyLife-Actions-PathfindAction-Update(Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed)-speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's current speed setting  
  
