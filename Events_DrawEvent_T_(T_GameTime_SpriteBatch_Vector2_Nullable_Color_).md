#### [Tiny Life](Home 'Home')
### [TinyLife.Mods](TinyLife_Mods 'TinyLife.Mods').[Events](Events 'TinyLife.Mods.Events')
## Events.DrawEvent&lt;T&gt;(T, GameTime, SpriteBatch, Vector2, Nullable&lt;Color&gt;) Delegate
A delegate used by events that are invoked when something is drawn.  
This event has no [EventPhase](EventPhase 'TinyLife.Mods.EventPhase') attached to it, since drawing is done in a sorted fashion anyway.  
```csharp
public delegate void Events.DrawEvent<in T>(T obj, Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 drawPos, System.Nullable<Microsoft.Xna.Framework.Color> overrideColor);
```
#### Type parameters
<a name='TinyLife_Mods_Events_DrawEvent_T_(T_Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_T'></a>
`T`  
The type of object that the event is being invoked for
  
#### Parameters
<a name='TinyLife_Mods_Events_DrawEvent_T_(T_Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_obj'></a>
`obj` [T](Events_DrawEvent_T_(T_GameTime_SpriteBatch_Vector2_Nullable_Color_)#TinyLife_Mods_Events_DrawEvent_T_(T_Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_T 'TinyLife.Mods.Events.DrawEvent&lt;T&gt;(T, Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;).T')  
The object being updated
  
<a name='TinyLife_Mods_Events_DrawEvent_T_(T_Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's current time
  
<a name='TinyLife_Mods_Events_DrawEvent_T_(T_Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing
  
<a name='TinyLife_Mods_Events_DrawEvent_T_(T_Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the object is drawn at
  
<a name='TinyLife_Mods_Events_DrawEvent_T_(T_Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_overrideColor'></a>
`overrideColor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
An override color to draw the object with, or null to draw it with the default color
  
