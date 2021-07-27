#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## Opening Class
An opening is some sort of extrusion in a [Wall](Wall 'TinyLife.World.Wall'), like a window or a door.  
Openings are created from their underlying [OpeningType](OpeningType 'TinyLife.World.OpeningType').  
```csharp
public class Opening :
TinyLife.World.IPricedObject
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Opening  

Derived  
&#8627; [Door](Door 'TinyLife.World.Door')  

Implements [IPricedObject](IPricedObject 'TinyLife.World.IPricedObject')  
### Constructors
<a name='TinyLife_World_Opening_Opening(TinyLife_World_OpeningType_int)'></a>
## Opening.Opening(OpeningType, int) Constructor
Creates a new opening from the given opening type and color  
```csharp
public Opening(TinyLife.World.OpeningType type, int color);
```
#### Parameters
<a name='TinyLife_World_Opening_Opening(TinyLife_World_OpeningType_int)_type'></a>
`type` [OpeningType](OpeningType 'TinyLife.World.OpeningType')  
The opening type
  
<a name='TinyLife_World_Opening_Opening(TinyLife_World_OpeningType_int)_color'></a>
`color` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The index of the color
  
  
### Fields
<a name='TinyLife_World_Opening_Color'></a>
## Opening.Color Field
The index of the [OpeningType](OpeningType 'TinyLife.World.OpeningType')'s [ColorScheme](OpeningType#TinyLife_World_OpeningType_ColorScheme 'TinyLife.World.OpeningType.ColorScheme') that this opening instance has  
```csharp
public readonly int Color;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_World_Opening_Type'></a>
## Opening.Type Field
The [OpeningType](OpeningType 'TinyLife.World.OpeningType') that this opening has  
```csharp
public readonly OpeningType Type;
```
#### Field Value
[OpeningType](OpeningType 'TinyLife.World.OpeningType')
  
### Methods
<a name='TinyLife_World_Opening_CanWalkThrough(TinyLife_World_Wall_TinyLife_Objects_Person)'></a>
## Opening.CanWalkThrough(Wall, Person) Method
Returns whether a [Person](Person 'TinyLife.Objects.Person') is able to walk through a [Wall](Wall 'TinyLife.World.Wall') that has this opening.  
This returns true for [Door](Door 'TinyLife.World.Door') and [SwingingDoor](SwingingDoor 'TinyLife.World.SwingingDoor') and false for [Opening](Opening 'TinyLife.World.Opening').  
```csharp
public virtual bool CanWalkThrough(TinyLife.World.Wall wall, TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_World_Opening_CanWalkThrough(TinyLife_World_Wall_TinyLife_Objects_Person)_wall'></a>
`wall` [Wall](Wall 'TinyLife.World.Wall')  
  
<a name='TinyLife_World_Opening_CanWalkThrough(TinyLife_World_Wall_TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='TinyLife_World_Opening_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)'></a>
## Opening.Draw(GameTime, SpriteBatch, Map, Wall, Vector2, bool, float, float, Nullable&lt;Color&gt;) Method
Draws this opening in the world with the given settings  
```csharp
public virtual void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, TinyLife.World.Map map, TinyLife.World.Wall wall, Microsoft.Xna.Framework.Vector2 drawPos, bool vertical, float scale, float depth, System.Nullable<Microsoft.Xna.Framework.Color> overrideColor);
```
#### Parameters
<a name='TinyLife_World_Opening_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_World_Opening_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing
  
<a name='TinyLife_World_Opening_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map that the opening is on
  
<a name='TinyLife_World_Opening_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)_wall'></a>
`wall` [Wall](Wall 'TinyLife.World.Wall')  
The wall that the opening is in
  
<a name='TinyLife_World_Opening_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)_drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in screen space, to draw the opening on
  
<a name='TinyLife_World_Opening_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)_vertical'></a>
`vertical` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the wall that the opening is on is vertical
  
<a name='TinyLife_World_Opening_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale to draw the opening with
  
<a name='TinyLife_World_Opening_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)_depth'></a>
`depth` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The depth to use for drawing the opening
  
<a name='TinyLife_World_Opening_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_Wall_Microsoft_Xna_Framework_Vector2_bool_float_float_System_Nullable_Microsoft_Xna_Framework_Color_)_overrideColor'></a>
`overrideColor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
A color that should be used instead of this opening's default color, or null to use the opening's default color
  
  
<a name='TinyLife_World_Opening_GetPrice()'></a>
## Opening.GetPrice() Method
Returns the price that this object can be bought or sold for.  
Note that, like in the case of the [Painting](Painting 'TinyLife.Objects.Painting'), the returned price isn't necessarily the full price that the object can be sold for. Instead, the price returned here should be the price that this object has when bought or sold from the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool') or similar.  
```csharp
public float GetPrice();
```
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The object's price

Implements [GetPrice()](IPricedObject#TinyLife_World_IPricedObject_GetPrice() 'TinyLife.World.IPricedObject.GetPrice()')  
  
<a name='TinyLife_World_Opening_IsWindow()'></a>
## Opening.IsWindow() Method
Whether the opening is a window that objects with the [CanCoverWindow](ObjectCategory#TinyLife_Objects_ObjectCategory_CanCoverWindow 'TinyLife.Objects.ObjectCategory.CanCoverWindow') category can be attached to  
```csharp
public virtual bool IsWindow();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the opening is a window
  
