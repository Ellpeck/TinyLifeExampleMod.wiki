#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## UpdateDelegate(GameTime, TimeSpan, GameSpeed, EventPhase) Delegate
A delegate used by events that are invoked when something is updated  
```csharp
public delegate void UpdateDelegate(Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed, TinyLife.Mods.EventPhase phase);
```
#### Parameters
<a name='TinyLife_World_UpdateDelegate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_TinyLife_Mods_EventPhase)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's current time
  
<a name='TinyLife_World_UpdateDelegate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_TinyLife_Mods_EventPhase)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in in-game time
  
<a name='TinyLife_World_UpdateDelegate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_TinyLife_Mods_EventPhase)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's current speed
  
<a name='TinyLife_World_UpdateDelegate(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_TinyLife_Mods_EventPhase)_phase'></a>
`phase` [EventPhase](EventPhase 'TinyLife.Mods.EventPhase')  
The [EventPhase](EventPhase 'TinyLife.Mods.EventPhase') of this event
  
