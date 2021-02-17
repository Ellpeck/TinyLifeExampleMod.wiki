#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Mods](./TinyLife-Mods.md 'TinyLife.Mods').[Events](./Events.md 'TinyLife.Mods.Events')
## Events.DrawEvent&lt;T&gt;(T, Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;) Delegate
A delegate used by events that are invoked when something is drawn.  
This event has no [EventPhase](./EventPhase.md 'TinyLife.Mods.EventPhase') attached to it, since drawing is done in a sorted fashion anyway.  
```csharp
public delegate void Events.DrawEvent<in T>(T obj, Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 drawPos, System.Nullable<Microsoft.Xna.Framework.Color> overrideColor);
```
#### Type parameters
<a name='TinyLife-Mods-Events-DrawEvent-T-(T_Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-)-T'></a>
`T`  
The type of object that the event is being invoked for  
  
#### Parameters
<a name='TinyLife-Mods-Events-DrawEvent-T-(T_Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-)-obj'></a>
`obj` [T](#TinyLife-Mods-Events-DrawEvent-T-(T_Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-)-T 'TinyLife.Mods.Events.DrawEvent&lt;T&gt;(T, Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;).T')  
The object being updated  
  
<a name='TinyLife-Mods-Events-DrawEvent-T-(T_Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-)-time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's current time  
  
<a name='TinyLife-Mods-Events-DrawEvent-T-(T_Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-)-batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing  
  
<a name='TinyLife-Mods-Events-DrawEvent-T-(T_Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-)-drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the object is drawn at  
  
<a name='TinyLife-Mods-Events-DrawEvent-T-(T_Microsoft-Xna-Framework-GameTime_Microsoft-Xna-Framework-Graphics-SpriteBatch_Microsoft-Xna-Framework-Vector2_System-Nullable-Microsoft-Xna-Framework-Color-)-overrideColor'></a>
`overrideColor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
An override color to draw the object with, or null to draw it with the default color  
  
