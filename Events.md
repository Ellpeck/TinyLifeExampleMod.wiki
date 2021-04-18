#### [Tiny Life](Home 'Home')
### [TinyLife.Mods](TinyLife_Mods 'TinyLife.Mods')
## Events Class
A set of events that can be subscribed to by mods to allow for special handling of certain situations.  
To have more events added to this list if they're required by your mods, please reach out to Ellpeck.  
Note that, for events that use an [EventPhase](EventPhase 'TinyLife.Mods.EventPhase'), the subscriber needs to make sure that the code only runs for one of the phases, and not both, by checking the current phase.  
```csharp
public static class Events
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Events  
### Events
<a name='TinyLife_Mods_Events_MapObjectDraw'></a>
## Events.MapObjectDraw Event
An event that is invoked when a [MapObject](MapObject 'TinyLife.Objects.MapObject') is being drawn (in [Draw(GameTime, SpriteBatch, bool)](Map#TinyLife_World_Map_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_bool) 'TinyLife.World.Map.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, bool)'))  
```csharp
public static event MapObjectDraw;
```
#### Event Type
[TinyLife.Mods.Events.DrawEvent&lt;](Events_DrawEvent_T_(T_GameTime_SpriteBatch_Vector2_Nullable_Color_) 'TinyLife.Mods.Events.DrawEvent&lt;T&gt;(T, Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)')[MapObject](MapObject 'TinyLife.Objects.MapObject')[&gt;](Events_DrawEvent_T_(T_GameTime_SpriteBatch_Vector2_Nullable_Color_) 'TinyLife.Mods.Events.DrawEvent&lt;T&gt;(T, Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)')
  
<a name='TinyLife_Mods_Events_MapObjectUpdate'></a>
## Events.MapObjectUpdate Event
An event that is invoked when a [MapObject](MapObject 'TinyLife.Objects.MapObject') is updated (in [Update(GameTime, TimeSpan, GameSpeed)](MapSection#TinyLife_World_MapSection_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.World.MapSection.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)'))  
```csharp
public static event MapObjectUpdate;
```
#### Event Type
[TinyLife.Mods.Events.UpdateEvent&lt;](Events_UpdateEvent_T_(T_GameTime_TimeSpan_GameSpeed_EventPhase) 'TinyLife.Mods.Events.UpdateEvent&lt;T&gt;(T, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, TinyLife.Mods.EventPhase)')[MapObject](MapObject 'TinyLife.Objects.MapObject')[&gt;](Events_UpdateEvent_T_(T_GameTime_TimeSpan_GameSpeed_EventPhase) 'TinyLife.Mods.Events.UpdateEvent&lt;T&gt;(T, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, TinyLife.Mods.EventPhase)')
  
<a name='TinyLife_Mods_Events_MapUpdate'></a>
## Events.MapUpdate Event
An event that is invoked when a [Map](Map 'TinyLife.World.Map') is updated (in [Update(GameTime, TimeSpan, GameSpeed)](Map#TinyLife_World_Map_Update(Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed) 'TinyLife.World.Map.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)'))  
```csharp
public static event MapUpdate;
```
#### Event Type
[TinyLife.Mods.Events.UpdateEvent&lt;](Events_UpdateEvent_T_(T_GameTime_TimeSpan_GameSpeed_EventPhase) 'TinyLife.Mods.Events.UpdateEvent&lt;T&gt;(T, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, TinyLife.Mods.EventPhase)')[Map](Map 'TinyLife.World.Map')[&gt;](Events_UpdateEvent_T_(T_GameTime_TimeSpan_GameSpeed_EventPhase) 'TinyLife.Mods.Events.UpdateEvent&lt;T&gt;(T, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, TinyLife.Mods.EventPhase)')
  
