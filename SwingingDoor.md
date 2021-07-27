#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## SwingingDoor Class
An opening is some sort of extrusion in a [Wall](Wall 'TinyLife.World.Wall'), like a window or a door.  
Openings are created from their underlying [OpeningType](OpeningType 'TinyLife.World.OpeningType').  
```csharp
public class SwingingDoor : TinyLife.World.Door
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Opening](Opening 'TinyLife.World.Opening') &#129106; [Door](Door 'TinyLife.World.Door') &#129106; SwingingDoor  
### Constructors
<a name='TinyLife_World_SwingingDoor_SwingingDoor(TinyLife_World_OpeningType_int)'></a>
## SwingingDoor.SwingingDoor(OpeningType, int) Constructor
Creates a new opening from the given opening type and color  
```csharp
public SwingingDoor(TinyLife.World.OpeningType type, int color);
```
#### Parameters
<a name='TinyLife_World_SwingingDoor_SwingingDoor(TinyLife_World_OpeningType_int)_type'></a>
`type` [OpeningType](OpeningType 'TinyLife.World.OpeningType')  
The opening type
  
<a name='TinyLife_World_SwingingDoor_SwingingDoor(TinyLife_World_OpeningType_int)_color'></a>
`color` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The index of the color
  
  
### Fields
<a name='TinyLife_World_SwingingDoor_Lock'></a>
## SwingingDoor.Lock Field
The lock type that this door is locked with, or 0 if the door is not locked  
```csharp
public LockType Lock;
```
#### Field Value
[LockType](LockType 'TinyLife.World.LockType')
  
### Methods
<a name='TinyLife_World_SwingingDoor_CanWalkThrough(TinyLife_World_Wall_TinyLife_Objects_Person)'></a>
## SwingingDoor.CanWalkThrough(Wall, Person) Method
Returns whether a [Person](Person 'TinyLife.Objects.Person') is able to walk through a [Wall](Wall 'TinyLife.World.Wall') that has this opening.  
This returns true for [Door](Door 'TinyLife.World.Door') and [SwingingDoor](SwingingDoor 'TinyLife.World.SwingingDoor') and false for [Opening](Opening 'TinyLife.World.Opening').  
```csharp
public override bool CanWalkThrough(TinyLife.World.Wall wall, TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_World_SwingingDoor_CanWalkThrough(TinyLife_World_Wall_TinyLife_Objects_Person)_wall'></a>
`wall` [Wall](Wall 'TinyLife.World.Wall')  
  
<a name='TinyLife_World_SwingingDoor_CanWalkThrough(TinyLife_World_Wall_TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='TinyLife_World_SwingingDoor_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)'></a>
## SwingingDoor.Draw(GameTime, SpriteBatch, Map, Wall, Vector2, bool, float, float, Nullable&lt;Color&gt;) Method
Draws this opening in the world with the given settings  
```csharp
public override void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, TinyLife.World.Map map, TinyLife.World.Wall wall, Microsoft.Xna.Framework.Vector2 drawPos, bool vertical, float scale, float depth, System.Nullable<Microsoft.Xna.Framework.Color> overrideColor);
```
#### Parameters
<a name='TinyLife_World_SwingingDoor_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_World_SwingingDoor_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing
  
<a name='TinyLife_World_SwingingDoor_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map that the opening is on
  
<a name='TinyLife_World_SwingingDoor_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)_wall'></a>
`wall` [Wall](Wall 'TinyLife.World.Wall')  
The wall that the opening is in
  
<a name='TinyLife_World_SwingingDoor_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)_drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in screen space, to draw the opening on
  
<a name='TinyLife_World_SwingingDoor_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)_vertical'></a>
`vertical` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the wall that the opening is on is vertical
  
<a name='TinyLife_World_SwingingDoor_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale to draw the opening with
  
<a name='TinyLife_World_SwingingDoor_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)_depth'></a>
`depth` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The depth to use for drawing the opening
  
<a name='TinyLife_World_SwingingDoor_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)_overrideColor'></a>
`overrideColor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
A color that should be used instead of this opening's default color, or null to use the opening's default color
  
  
<a name='TinyLife_World_SwingingDoor_IsWindow()'></a>
## SwingingDoor.IsWindow() Method
Whether the opening is a window that objects with the [CanCoverWindow](ObjectCategory#TinyLife_Objects_ObjectCategory_CanCoverWindow 'TinyLife.Objects.ObjectCategory.CanCoverWindow') category can be attached to  
```csharp
public override bool IsWindow();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the opening is a window
  
