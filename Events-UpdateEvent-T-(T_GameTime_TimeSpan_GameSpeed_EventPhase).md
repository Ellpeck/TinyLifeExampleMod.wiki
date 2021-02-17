#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Mods](./TinyLife-Mods.md 'TinyLife.Mods').[Events](./Events.md 'TinyLife.Mods.Events')
## Events.UpdateEvent&lt;T&gt;(T, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, TinyLife.Mods.EventPhase) Delegate
A delegate used by events that are invoked when something is updated  
```csharp
public delegate void Events.UpdateEvent<in T>(T obj, Microsoft.Xna.Framework.GameTime time, System.TimeSpan passedInGame, TinyLife.GameSpeed speed, TinyLife.Mods.EventPhase phase);
```
#### Type parameters
<a name='TinyLife-Mods-Events-UpdateEvent-T-(T_Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed_TinyLife-Mods-EventPhase)-T'></a>
`T`  
The type of object that the event is being invoked for  
  
#### Parameters
<a name='TinyLife-Mods-Events-UpdateEvent-T-(T_Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed_TinyLife-Mods-EventPhase)-obj'></a>
`obj` [T](#TinyLife-Mods-Events-UpdateEvent-T-(T_Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed_TinyLife-Mods-EventPhase)-T 'TinyLife.Mods.Events.UpdateEvent&lt;T&gt;(T, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, TinyLife.Mods.EventPhase).T')  
The object being updated  
  
<a name='TinyLife-Mods-Events-UpdateEvent-T-(T_Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed_TinyLife-Mods-EventPhase)-time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's current time  
  
<a name='TinyLife-Mods-Events-UpdateEvent-T-(T_Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed_TinyLife-Mods-EventPhase)-passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that has passed, in in-game time  
  
<a name='TinyLife-Mods-Events-UpdateEvent-T-(T_Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed_TinyLife-Mods-EventPhase)-speed'></a>
`speed` [GameSpeed](./GameSpeed.md 'TinyLife.GameSpeed')  
The game's current speed  
  
<a name='TinyLife-Mods-Events-UpdateEvent-T-(T_Microsoft-Xna-Framework-GameTime_System-TimeSpan_TinyLife-GameSpeed_TinyLife-Mods-EventPhase)-phase'></a>
`phase` [EventPhase](./EventPhase.md 'TinyLife.Mods.EventPhase')  
The [EventPhase](./EventPhase.md 'TinyLife.Mods.EventPhase') of this event  
  
