#### [Tiny Life](Home 'Home')
## TinyLife.Mods Namespace
### Classes

***
[Events](Events 'TinyLife.Mods.Events')

A set of events that can be subscribed to by mods to allow for special handling of certain situations.  
To have more events added to this list if they're required by your mods, please reach out to Ellpeck.  
Note that, for events that use an [EventPhase](EventPhase 'TinyLife.Mods.EventPhase'), the subscriber needs to make sure that the code only runs for one of the phases, and not both, by checking the current phase.  

***
[Mod](Mod 'TinyLife.Mods.Mod')

The base class for all Tiny Life mods.  
For an example mod, see [https://github.com/Ellpeck/TinyLifeExampleMod](https://github.com/Ellpeck/TinyLifeExampleMod 'https://github.com/Ellpeck/TinyLifeExampleMod').  
Mods are uniquely identified by their ID. The id is the name of the class that extends [Mod](Mod 'TinyLife.Mods.Mod').  

***
[ModInfo](ModInfo 'TinyLife.Mods.ModInfo')

A mod info is a set of properties that every [Mod](ModInfo#TinyLife_Mods_ModInfo_Mod 'TinyLife.Mods.ModInfo.Mod') instance is assigned  

***
[ModLoader](ModLoader 'TinyLife.Mods.ModLoader')

The mod loader loads [Mod](Mod 'TinyLife.Mods.Mod') instances from the [GetModsFolder()](ModLoader#TinyLife_Mods_ModLoader_GetModsFolder() 'TinyLife.Mods.ModLoader.GetModsFolder()').  
### Enums

***
[EventPhase](EventPhase 'TinyLife.Mods.EventPhase')

An enumeration that represents the phases that an [Events](Events 'TinyLife.Mods.Events') event can be invoked in  
### Delegates

***
[Events.DrawEvent&lt;T&gt;(T, GameTime, SpriteBatch, Vector2, Nullable&lt;Color&gt;)](Events_DrawEvent_T_(T_GameTime_SpriteBatch_Vector2_Nullable_Color_) 'TinyLife.Mods.Events.DrawEvent&lt;T&gt;(T, Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)')

A delegate used by events that are invoked when something is drawn.  
This event has no [EventPhase](EventPhase 'TinyLife.Mods.EventPhase') attached to it, since drawing is done in a sorted fashion anyway.  

***
[Events.UpdateEvent&lt;T&gt;(T, GameTime, TimeSpan, GameSpeed, EventPhase)](Events_UpdateEvent_T_(T_GameTime_TimeSpan_GameSpeed_EventPhase) 'TinyLife.Mods.Events.UpdateEvent&lt;T&gt;(T, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, TinyLife.Mods.EventPhase)')

A delegate used by events that are invoked when something is updated  
