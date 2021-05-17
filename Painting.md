#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## Painting Class
A furniture is an instance of a [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') which is placed in the world, or in a [Person](Person 'TinyLife.Objects.Person')'s hand.  
To register a custom furniture, use [Register(TypeSettings)](FurnitureType#TinyLife_Objects_FurnitureType_Register(TinyLife_Objects_FurnitureType_TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)').  
```csharp
public class Painting : TinyLife.Objects.Furniture
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [MapObject](MapObject 'TinyLife.Objects.MapObject') &#129106; [Furniture](Furniture 'TinyLife.Objects.Furniture') &#129106; Painting  
### Constructors
<a name='TinyLife_Objects_Painting_Painting(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)'></a>
## Painting.Painting(Guid, FurnitureType, int[], Map, Vector2) Constructor
Creates a new furniture instance.  
By default, this is done using [Construct(int[], Map, Vector2, Nullable&lt;Guid&gt;)](FurnitureType#TinyLife_Objects_FurnitureType_Construct(int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_System_Nullable_System_Guid_) 'TinyLife.Objects.FurnitureType.Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)').  
```csharp
public Painting(System.Guid id, TinyLife.Objects.FurnitureType type, int[] colors, TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 pos);
```
#### Parameters
<a name='TinyLife_Objects_Painting_Painting(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_id'></a>
`id` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The id to apply to the created furniture instance
  
<a name='TinyLife_Objects_Painting_Painting(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_type'></a>
`type` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The type to create an instance of
  
<a name='TinyLife_Objects_Painting_Painting(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors to apply to the furniture
  
<a name='TinyLife_Objects_Painting_Painting(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to create the furniture on
  
<a name='TinyLife_Objects_Painting_Painting(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the furniture should have
  
  
### Fields
<a name='TinyLife_Objects_Painting_Creator'></a>
## Painting.Creator Field
The [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid') of the [Person](Person 'TinyLife.Objects.Person') that created, and is painting this painting.  
This value defaults to [System.Guid.Empty](https://docs.microsoft.com/en-us/dotnet/api/System.Guid.Empty 'System.Guid.Empty'), meaning no creator.  
```csharp
public Guid Creator;
```
#### Field Value
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')
  
<a name='TinyLife_Objects_Painting_PaintingType'></a>
## Painting.PaintingType Field
The type of painting that this object displays  
```csharp
public PaintingType PaintingType;
```
#### Field Value
[PaintingType](PaintingType 'TinyLife.Skills.PaintingType')
  
<a name='TinyLife_Objects_Painting_Progress'></a>
## Painting.Progress Field
The progress that has been done on this painting by the [Creator](Painting#TinyLife_Objects_Painting_Creator 'TinyLife.Objects.Painting.Creator') so far.  
This value defaults to 1, which is 100%.  
```csharp
public float Progress;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Objects_Painting_Quality'></a>
## Painting.Quality Field
The [Quality](Painting#TinyLife_Objects_Painting_Quality 'TinyLife.Objects.Painting.Quality') that this painting has.  
This value default to [Average](Quality#TinyLife_Skills_Quality_Average 'TinyLife.Skills.Quality.Average'), but may be different if there is a [Creator](Painting#TinyLife_Objects_Painting_Creator 'TinyLife.Objects.Painting.Creator').  
```csharp
public Quality Quality;
```
#### Field Value
[Quality](Quality 'TinyLife.Skills.Quality')
  
### Methods
<a name='TinyLife_Objects_Painting_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)'></a>
## Painting.Draw(GameTime, SpriteBatch, Vector2, Vector2, Nullable&lt;Color&gt;, Direction2, int[], float, bool, Furniture, AbstractSpot, float, bool) Method
Draws this furniture in the world with the given settings.  
This is a more generalized version of [Draw(GameTime, SpriteBatch, Vector2, Nullable&lt;Color&gt;)](Furniture#TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_) 'TinyLife.Objects.Furniture.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)')
```csharp
public override void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 pos, Microsoft.Xna.Framework.Vector2 drawPos, System.Nullable<Microsoft.Xna.Framework.Color> overrideColor, MLEM.Misc.Direction2 rotation, int[] colors, float drawScale, bool pivot, TinyLife.Objects.Furniture parent, TinyLife.Objects.AbstractSpot parentSpot, float depthOffset, bool held);
```
#### Parameters
<a name='TinyLife_Objects_Painting_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game time
  
<a name='TinyLife_Objects_Painting_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to draw with
  
<a name='TinyLife_Objects_Painting_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in world space, that the furniture is at
  
<a name='TinyLife_Objects_Painting_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in draw space, to draw the furniture at
  
<a name='TinyLife_Objects_Painting_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_overrideColor'></a>
`overrideColor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
An optional color to override the default colors of the furniture
  
<a name='TinyLife_Objects_Painting_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation of the furniture
  
<a name='TinyLife_Objects_Painting_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors to draw the furniture with
  
<a name='TinyLife_Objects_Painting_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_drawScale'></a>
`drawScale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale to draw the furniture with
  
<a name='TinyLife_Objects_Painting_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_pivot'></a>
`pivot` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not to move the furniture by its texture's pivot point
  
<a name='TinyLife_Objects_Painting_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_parent'></a>
`parent` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The object that this furniture is latched on to, or null if there is none
  
<a name='TinyLife_Objects_Painting_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_parentSpot'></a>
`parentSpot` [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot')  
The object spot that this furntiture is in, or null if there is none
  
<a name='TinyLife_Objects_Painting_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_depthOffset'></a>
`depthOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
A value that is added onto the calculated depth of the object
  
<a name='TinyLife_Objects_Painting_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_held'></a>
`held` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not this item is currently being held by a [Person](Person 'TinyLife.Objects.Person')
  
  
<a name='TinyLife_Objects_Painting_GetHoverInfo()'></a>
## Painting.GetHoverInfo() Method
Returns a [MLEM.Ui.Elements.Tooltip](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Tooltip 'MLEM.Ui.Elements.Tooltip') object that is displayed whenever the mouse is hovered over this object in the world.  
By default, this method returns null, which will cause no tooltip to be displayed.  
```csharp
public override MLEM.Ui.Elements.Tooltip GetHoverInfo();
```
#### Returns
[MLEM.Ui.Elements.Tooltip](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Tooltip 'MLEM.Ui.Elements.Tooltip')  
The tooltip to display
  
<a name='TinyLife_Objects_Painting_Validate()'></a>
## Painting.Validate() Method
This method is called when this object is loaded from disk.  
Returning false on this method causes the object to be removed from the map.  
By default, this method invokes [OnValidated](MapObject#TinyLife_Objects_MapObject_OnValidated 'TinyLife.Objects.MapObject.OnValidated') and [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public override bool Validate();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false if the object is not valid, true otherwise
  
