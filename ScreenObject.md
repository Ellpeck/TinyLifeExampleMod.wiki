#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## ScreenObject Class
A furniture is an instance of a [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') which is placed in the world, or in a [Person](Person 'TinyLife.Objects.Person')'s hand.  
To register a custom furniture, use [Register(TypeSettings)](FurnitureType#TinyLife_Objects_FurnitureType_Register(TinyLife_Objects_FurnitureType_TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)').  
```csharp
public class ScreenObject : TinyLife.Objects.BreakableFurniture
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [MapObject](MapObject 'TinyLife.Objects.MapObject') &#129106; [Furniture](Furniture 'TinyLife.Objects.Furniture') &#129106; [BreakableFurniture](BreakableFurniture 'TinyLife.Objects.BreakableFurniture') &#129106; ScreenObject  
### Constructors
<a name='TinyLife_Objects_ScreenObject_ScreenObject(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)'></a>
## ScreenObject.ScreenObject(Guid, FurnitureType, int[], Map, Vector2) Constructor
Creates a new furniture instance.  
By default, this is done using [Construct(int[], Map, Vector2, Nullable&lt;Guid&gt;)](FurnitureType#TinyLife_Objects_FurnitureType_Construct(int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_System_Nullable_System_Guid_) 'TinyLife.Objects.FurnitureType.Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)').  
```csharp
public ScreenObject(System.Guid id, TinyLife.Objects.FurnitureType type, int[] colors, TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 pos);
```
#### Parameters
<a name='TinyLife_Objects_ScreenObject_ScreenObject(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_id'></a>
`id` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The id to apply to the created furniture instance
  
<a name='TinyLife_Objects_ScreenObject_ScreenObject(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_type'></a>
`type` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The type to create an instance of
  
<a name='TinyLife_Objects_ScreenObject_ScreenObject(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors to apply to the furniture
  
<a name='TinyLife_Objects_ScreenObject_ScreenObject(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to create the furniture on
  
<a name='TinyLife_Objects_ScreenObject_ScreenObject(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the furniture should have
  
  
### Properties
<a name='TinyLife_Objects_ScreenObject_IsOn'></a>
## ScreenObject.IsOn Property
A property that determines whether this screen object is currently on.  
A screen object is on if it has a current [ScreenContent](ScreenObject#TinyLife_Objects_ScreenObject_ScreenContent 'TinyLife.Objects.ScreenObject.ScreenContent').  
```csharp
public bool IsOn { get; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Objects_ScreenObject_ScreenContent'></a>
## ScreenObject.ScreenContent Property
The current content of this screen object's screen.  
The screen content set here determines the texture to display on this screen object's screen.  
To set this value, use [TurnOn(string)](ScreenObject#TinyLife_Objects_ScreenObject_TurnOn(string) 'TinyLife.Objects.ScreenObject.TurnOn(string)') and [TurnOff()](ScreenObject#TinyLife_Objects_ScreenObject_TurnOff() 'TinyLife.Objects.ScreenObject.TurnOff()').  
```csharp
public string ScreenContent { get; set; }
```
#### Property Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
### Methods
<a name='TinyLife_Objects_ScreenObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)'></a>
## ScreenObject.Draw(GameTime, SpriteBatch, Vector2, Vector2, Nullable&lt;Color&gt;, Direction2, int[], float, bool, Furniture, AbstractSpot, float, bool) Method
Draws this furniture in the world with the given settings.  
This is a more generalized version of [Draw(GameTime, SpriteBatch, Vector2, Nullable&lt;Color&gt;)](Furniture#TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_) 'TinyLife.Objects.Furniture.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)')
```csharp
public override void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 pos, Microsoft.Xna.Framework.Vector2 drawPos, System.Nullable<Microsoft.Xna.Framework.Color> overrideColor, MLEM.Misc.Direction2 rotation, int[] colors, float drawScale, bool pivot, TinyLife.Objects.Furniture parent, TinyLife.Objects.AbstractSpot parentSpot, float depthOffset, bool held);
```
#### Parameters
<a name='TinyLife_Objects_ScreenObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game time
  
<a name='TinyLife_Objects_ScreenObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to draw with
  
<a name='TinyLife_Objects_ScreenObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in world space, that the furniture is at
  
<a name='TinyLife_Objects_ScreenObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in draw space, to draw the furniture at
  
<a name='TinyLife_Objects_ScreenObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_overrideColor'></a>
`overrideColor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
An optional color to override the default colors of the furniture
  
<a name='TinyLife_Objects_ScreenObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation of the furniture
  
<a name='TinyLife_Objects_ScreenObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors to draw the furniture with
  
<a name='TinyLife_Objects_ScreenObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_drawScale'></a>
`drawScale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale to draw the furniture with
  
<a name='TinyLife_Objects_ScreenObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_pivot'></a>
`pivot` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not to move the furniture by its texture's pivot point
  
<a name='TinyLife_Objects_ScreenObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_parent'></a>
`parent` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The object that this furniture is latched on to, or null if there is none
  
<a name='TinyLife_Objects_ScreenObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_parentSpot'></a>
`parentSpot` [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot')  
The object spot that this furntiture is in, or null if there is none
  
<a name='TinyLife_Objects_ScreenObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_depthOffset'></a>
`depthOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
A value that is added onto the calculated depth of the object
  
<a name='TinyLife_Objects_ScreenObject_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_held'></a>
`held` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not this item is currently being held by a [Person](Person 'TinyLife.Objects.Person')
  
  
<a name='TinyLife_Objects_ScreenObject_TurnOff()'></a>
## ScreenObject.TurnOff() Method
Turns this screen object off  
```csharp
public void TurnOff();
```
  
<a name='TinyLife_Objects_ScreenObject_TurnOn(string)'></a>
## ScreenObject.TurnOn(string) Method
Turns this screen object on, setting its [ScreenContent](ScreenObject#TinyLife_Objects_ScreenObject_ScreenContent 'TinyLife.Objects.ScreenObject.ScreenContent') to the given content.  
The screen content set here determines the texture to display on this screen object's screen.  
```csharp
public void TurnOn(string screenContent);
```
#### Parameters
<a name='TinyLife_Objects_ScreenObject_TurnOn(string)_screenContent'></a>
`screenContent` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
  
