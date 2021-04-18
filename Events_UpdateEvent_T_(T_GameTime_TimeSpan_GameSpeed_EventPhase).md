#### [Tiny Life](Home 'Home')
### [TinyLife.Mods](TinyLife_Mods 'TinyLife.Mods').[Events](Events 'TinyLife.Mods.Events')
## Events.UpdateEvent&lt;T&gt;(T, GameTime, TimeSpan, GameSpeed, EventPhase) Delegate
A delegate used by events that are invoked when something is updated  
```csharp
public delegate void Events.UpdateEvent<in T>(T obj, Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed, TinyLife.Mods.EventPhase phase);
```
#### Type parameters
<a name='TinyLife_Mods_Events_UpdateEvent_T_(T_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_TinyLife_Mods_EventPhase)_T'></a>
`T`  
The type of object that the event is being invoked for
  
#### Parameters
<a name='TinyLife_Mods_Events_UpdateEvent_T_(T_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_TinyLife_Mods_EventPhase)_obj'></a>
`obj` [T](Events_UpdateEvent_T_(T_GameTime_TimeSpan_GameSpeed_EventPhase)#TinyLife_Mods_Events_UpdateEvent_T_(T_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_TinyLife_Mods_EventPhase)_T 'TinyLife.Mods.Events.UpdateEvent&lt;T&gt;(T, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, TinyLife.Mods.EventPhase).T')  
The object being updated
  
<a name='TinyLife_Mods_Events_UpdateEvent_T_(T_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_TinyLife_Mods_EventPhase)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's current time
  
<a name='TinyLife_Mods_Events_UpdateEvent_T_(T_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_TinyLife_Mods_EventPhase)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in in-game time
  
<a name='TinyLife_Mods_Events_UpdateEvent_T_(T_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_TinyLife_Mods_EventPhase)_speed'></a>
`speed` [GameSpeed](GameSpeed 'TinyLife.GameSpeed')  
The game's current speed
  
<a name='TinyLife_Mods_Events_UpdateEvent_T_(T_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_TinyLife_Mods_EventPhase)_phase'></a>
`phase` [EventPhase](EventPhase 'TinyLife.Mods.EventPhase')  
The [EventPhase](EventPhase 'TinyLife.Mods.EventPhase') of this event
  
