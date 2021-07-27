#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## Furniture Class
A furniture is an instance of a [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') which is placed in the world, or in a [Person](Person 'TinyLife.Objects.Person')'s hand.  
To register a custom furniture, use [Register(TypeSettings)](FurnitureType#TinyLife_Objects_FurnitureType_Register(TinyLife_Objects_FurnitureType_TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)').  
```csharp
public class Furniture : TinyLife.Objects.MapObject,
TinyLife.World.IPricedObject
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [MapObject](MapObject 'TinyLife.Objects.MapObject') &#129106; Furniture  

Derived  
&#8627; [BreakableFurniture](BreakableFurniture 'TinyLife.Objects.BreakableFurniture')  
&#8627; [CornerFurniture](CornerFurniture 'TinyLife.Objects.CornerFurniture')  
&#8627; [Fence](Fence 'TinyLife.Objects.Fence')  
&#8627; [FoodTypedItem](FoodTypedItem 'TinyLife.Objects.FoodTypedItem')  
&#8627; [Gravestone](Gravestone 'TinyLife.Objects.Gravestone')  
&#8627; [LightFurniture](LightFurniture 'TinyLife.Objects.LightFurniture')  
&#8627; [OverlayWallHanging](OverlayWallHanging 'TinyLife.Objects.OverlayWallHanging')  
&#8627; [Painting](Painting 'TinyLife.Objects.Painting')  
&#8627; [Puddle](Puddle 'TinyLife.Objects.Puddle')  

Implements [IPricedObject](IPricedObject 'TinyLife.World.IPricedObject')  
### Constructors
<a name='TinyLife_Objects_Furniture_Furniture(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)'></a>
## Furniture.Furniture(Guid, FurnitureType, int[], Map, Vector2) Constructor
Creates a new furniture instance.  
By default, this is done using [Construct(int[], Map, Vector2, Nullable&lt;Guid&gt;)](FurnitureType#TinyLife_Objects_FurnitureType_Construct(int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_System_Nullable_System_Guid_) 'TinyLife.Objects.FurnitureType.Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)').  
```csharp
public Furniture(System.Guid id, TinyLife.Objects.FurnitureType type, int[] colors, TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 pos);
```
#### Parameters
<a name='TinyLife_Objects_Furniture_Furniture(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_id'></a>
`id` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The id to apply to the created furniture instance
  
<a name='TinyLife_Objects_Furniture_Furniture(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_type'></a>
`type` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The type to create an instance of
  
<a name='TinyLife_Objects_Furniture_Furniture(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors to apply to the furniture
  
<a name='TinyLife_Objects_Furniture_Furniture(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to create the furniture on
  
<a name='TinyLife_Objects_Furniture_Furniture(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the furniture should have
  
  
### Fields
<a name='TinyLife_Objects_Furniture_Colors'></a>
## Furniture.Colors Field
The indices of the colors that this furniture has.  
Refer to [ColorSchemes](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_ColorSchemes 'TinyLife.Objects.FurnitureType.TypeSettings.ColorSchemes') for the actual colors that these indices represent.  
```csharp
public int[] Colors;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_Objects_Furniture_DevaluedThroughUse'></a>
## Furniture.DevaluedThroughUse Field
A field that gets set to true in [ActionUpdate(Action, GameTime, TimeSpan, GameSpeed, bool)](MapObject#TinyLife_Objects_MapObject_ActionUpdate(TinyLife_Actions_Action_Microsoft_Xna_Framework_GameTime_System_TimeSpan_TinyLife_GameSpeed_bool) 'TinyLife.Objects.MapObject.ActionUpdate(TinyLife.Actions.Action, Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed, bool)').  
If this value is true, the [GetPrice()](Furniture#TinyLife_Objects_Furniture_GetPrice() 'TinyLife.Objects.Furniture.GetPrice()') of this object is greatly reduced.  
```csharp
public bool DevaluedThroughUse;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Objects_Furniture_IsStatic'></a>
## Furniture.IsStatic Field
A field that is true for objects that are part of the exported base map that the current map is created from  
```csharp
public bool IsStatic;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Objects_Furniture_Rotation'></a>
## Furniture.Rotation Field
The current rotation of this furniture.  
Since furniture has a wide variety of looks, the specific value of the rotation doesn't necessarily have much practical meaning.  
```csharp
public Direction2 Rotation;
```
#### Field Value
[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')
  
<a name='TinyLife_Objects_Furniture_Type'></a>
## Furniture.Type Field
The [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType') that this furniture has  
```csharp
public readonly FurnitureType Type;
```
#### Field Value
[FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')
  
### Properties
<a name='TinyLife_Objects_Furniture_Area'></a>
## Furniture.Area Property
A [MLEM.Misc.RectangleF](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.RectangleF 'MLEM.Misc.RectangleF') that represents the area that this furniture piece is currently taking up, based on its [GetSize(Direction2)](FurnitureType#TinyLife_Objects_FurnitureType_GetSize(MLEM_Misc_Direction2) 'TinyLife.Objects.FurnitureType.GetSize(MLEM.Misc.Direction2)') and its [Position](MapObject#TinyLife_Objects_MapObject_Position 'TinyLife.Objects.MapObject.Position')
```csharp
public MLEM.Misc.RectangleF Area { get; }
```
#### Property Value
[MLEM.Misc.RectangleF](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.RectangleF 'MLEM.Misc.RectangleF')
  
<a name='TinyLife_Objects_Furniture_AreUtilitiesDisabled'></a>
## Furniture.AreUtilitiesDisabled Property
Returns whether utilities are disabled on the current lot.  
This is a shorthand for [AreUtilitiesDisabled(Nullable&lt;TimeSpan&gt;)](Household#TinyLife_World_Household_AreUtilitiesDisabled(System_Nullable_System_TimeSpan_) 'TinyLife.World.Household.AreUtilitiesDisabled(System.Nullable&lt;System.TimeSpan&gt;)').  
```csharp
public bool AreUtilitiesDisabled { get; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Objects_Furniture_HasParent'></a>
## Furniture.HasParent Property
Returns whether a [ParentFurniture](Furniture#TinyLife_Objects_Furniture_ParentFurniture 'TinyLife.Objects.Furniture.ParentFurniture') for this furniture exists.  
Note that, if this object is not in the world, or the [ParentFurniture](Furniture#TinyLife_Objects_Furniture_ParentFurniture 'TinyLife.Objects.Furniture.ParentFurniture') is not currently in the world, this property will still be true.  
```csharp
public bool HasParent { get; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_Objects_Furniture_ParentFurniture'></a>
## Furniture.ParentFurniture Property
The [Furniture](Furniture 'TinyLife.Objects.Furniture') that this furniture is currently latched on to.  
If this value is non-null, [ParentObjectSpot](Furniture#TinyLife_Objects_Furniture_ParentObjectSpot 'TinyLife.Objects.Furniture.ParentObjectSpot') returns the object spot that this furniture is in.  
```csharp
public TinyLife.Objects.Furniture ParentFurniture { get; }
```
#### Property Value
[Furniture](Furniture 'TinyLife.Objects.Furniture')
  
<a name='TinyLife_Objects_Furniture_ParentObjectSpot'></a>
## Furniture.ParentObjectSpot Property
The [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot') that this furniture is currently in.  
If this value is non-null, [ParentFurniture](Furniture#TinyLife_Objects_Furniture_ParentFurniture 'TinyLife.Objects.Furniture.ParentFurniture') returns the furniture that this object spot belongs to.  
```csharp
public TinyLife.Objects.ObjectSpot ParentObjectSpot { get; }
```
#### Property Value
[ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')
  
<a name='TinyLife_Objects_Furniture_VisualPosition'></a>
## Furniture.VisualPosition Property
The position (in world space) that this furniture is at.  
This only differs from this object's [Position](MapObject#TinyLife_Objects_MapObject_Position 'TinyLife.Objects.MapObject.Position') if the [ParentObjectSpot](Furniture#TinyLife_Objects_Furniture_ParentObjectSpot 'TinyLife.Objects.Furniture.ParentObjectSpot')'s [YOffset](AbstractSpot#TinyLife_Objects_AbstractSpot_YOffset 'TinyLife.Objects.AbstractSpot.YOffset') is non-zero.   
```csharp
public Microsoft.Xna.Framework.Vector2 VisualPosition { get; }
```
#### Property Value
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')
  
### Methods
<a name='TinyLife_Objects_Furniture_AddChild(TinyLife_Objects_Furniture_MLEM_Misc_Direction2_System_Nullable_Microsoft_Xna_Framework_Vector2_)'></a>
## Furniture.AddChild(Furniture, Direction2, Nullable&lt;Vector2&gt;) Method
Adds a child to this furniture, setting its parent ([SetParent(Furniture, ObjectSpot)](Furniture#TinyLife_Objects_Furniture_SetParent(TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot) 'TinyLife.Objects.Furniture.SetParent(TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot)')) to this furniture and adding it to this furniture's [Map](Map 'TinyLife.World.Map').  
The object spot selected is the first available object spot.  
```csharp
public bool AddChild(TinyLife.Objects.Furniture item, MLEM.Misc.Direction2 rotation, System.Nullable<Microsoft.Xna.Framework.Vector2> position=null);
```
#### Parameters
<a name='TinyLife_Objects_Furniture_AddChild(TinyLife_Objects_Furniture_MLEM_Misc_Direction2_System_Nullable_Microsoft_Xna_Framework_Vector2_)_item'></a>
`item` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The furniture to add as the child
  
<a name='TinyLife_Objects_Furniture_AddChild(TinyLife_Objects_Furniture_MLEM_Misc_Direction2_System_Nullable_Microsoft_Xna_Framework_Vector2_)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation that the furniture should have, can be the same as the previous rotation
  
<a name='TinyLife_Objects_Furniture_AddChild(TinyLife_Objects_Furniture_MLEM_Misc_Direction2_System_Nullable_Microsoft_Xna_Framework_Vector2_)_position'></a>
`position` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The position that the object spot to add this child to should be closest too. If null, no position will be preferred. Defaults to null.
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If there was a free object spot to add the furniture to
  
<a name='TinyLife_Objects_Furniture_AddChild_T_(TinyLife_Objects_FurnitureType_MLEM_Misc_Direction2_int___System_Nullable_System_Guid__System_Nullable_Microsoft_Xna_Framework_Vector2_)'></a>
## Furniture.AddChild&lt;T&gt;(FurnitureType, Direction2, int[], Nullable&lt;Guid&gt;, Nullable&lt;Vector2&gt;) Method
Adds a child to this furniture, setting its parent ([SetParent(Furniture, ObjectSpot)](Furniture#TinyLife_Objects_Furniture_SetParent(TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot) 'TinyLife.Objects.Furniture.SetParent(TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot)')) to this furniture.  
```csharp
public T AddChild<T>(TinyLife.Objects.FurnitureType type, MLEM.Misc.Direction2 rotation, int[] colors=null, System.Nullable<System.Guid> id=null, System.Nullable<Microsoft.Xna.Framework.Vector2> position=null)
    where T : TinyLife.Objects.Furniture;
```
#### Type parameters
<a name='TinyLife_Objects_Furniture_AddChild_T_(TinyLife_Objects_FurnitureType_MLEM_Misc_Direction2_int___System_Nullable_System_Guid__System_Nullable_Microsoft_Xna_Framework_Vector2_)_T'></a>
`T`  
The type of furniture that the child is
  
#### Parameters
<a name='TinyLife_Objects_Furniture_AddChild_T_(TinyLife_Objects_FurnitureType_MLEM_Misc_Direction2_int___System_Nullable_System_Guid__System_Nullable_Microsoft_Xna_Framework_Vector2_)_type'></a>
`type` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The type of furniture to construct as the child
  
<a name='TinyLife_Objects_Furniture_AddChild_T_(TinyLife_Objects_FurnitureType_MLEM_Misc_Direction2_int___System_Nullable_System_Guid__System_Nullable_Microsoft_Xna_Framework_Vector2_)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The desired rotation of the child furniture
  
<a name='TinyLife_Objects_Furniture_AddChild_T_(TinyLife_Objects_FurnitureType_MLEM_Misc_Direction2_int___System_Nullable_System_Guid__System_Nullable_Microsoft_Xna_Framework_Vector2_)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors that the child should have
  
<a name='TinyLife_Objects_Furniture_AddChild_T_(TinyLife_Objects_FurnitureType_MLEM_Misc_Direction2_int___System_Nullable_System_Guid__System_Nullable_Microsoft_Xna_Framework_Vector2_)_id'></a>
`id` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The id that the child should have, random by default
  
<a name='TinyLife_Objects_Furniture_AddChild_T_(TinyLife_Objects_FurnitureType_MLEM_Misc_Direction2_int___System_Nullable_System_Guid__System_Nullable_Microsoft_Xna_Framework_Vector2_)_position'></a>
`position` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The position that the object spot to add this child to should be closest too. If null, no position will be preferred. Defaults to null.
  
#### Returns
[T](Furniture#TinyLife_Objects_Furniture_AddChild_T_(TinyLife_Objects_FurnitureType_MLEM_Misc_Direction2_int___System_Nullable_System_Guid__System_Nullable_Microsoft_Xna_Framework_Vector2_)_T 'TinyLife.Objects.Furniture.AddChild&lt;T&gt;(TinyLife.Objects.FurnitureType, MLEM.Misc.Direction2, int[], System.Nullable&lt;System.Guid&gt;, System.Nullable&lt;Microsoft.Xna.Framework.Vector2&gt;).T')  
The child that was added, or null if it doesn't match the type specified
  
<a name='TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)'></a>
## Furniture.Draw(GameTime, SpriteBatch, Vector2, Vector2, Nullable&lt;Color&gt;, Direction2, int[], float, bool, Furniture, AbstractSpot, float, bool) Method
Draws this furniture in the world with the given settings.  
This is a more generalized version of [Draw(GameTime, SpriteBatch, Vector2, Nullable&lt;Color&gt;)](Furniture#TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_) 'TinyLife.Objects.Furniture.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)')
```csharp
public virtual void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 pos, Microsoft.Xna.Framework.Vector2 drawPos, System.Nullable<Microsoft.Xna.Framework.Color> overrideColor, MLEM.Misc.Direction2 rotation, int[] colors, float drawScale, bool pivot, TinyLife.Objects.Furniture parent, TinyLife.Objects.AbstractSpot parentSpot, float depthOffset, bool held);
```
#### Parameters
<a name='TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game time
  
<a name='TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to draw with
  
<a name='TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in world space, that the furniture is at
  
<a name='TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in draw space, to draw the furniture at
  
<a name='TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_overrideColor'></a>
`overrideColor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
An optional color to override the default colors of the furniture
  
<a name='TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation of the furniture
  
<a name='TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors to draw the furniture with
  
<a name='TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_drawScale'></a>
`drawScale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale to draw the furniture with
  
<a name='TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_pivot'></a>
`pivot` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not to move the furniture by its texture's pivot point
  
<a name='TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_parent'></a>
`parent` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The object that this furniture is latched on to, or null if there is none
  
<a name='TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_parentSpot'></a>
`parentSpot` [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot')  
The object spot that this furntiture is in, or null if there is none
  
<a name='TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_depthOffset'></a>
`depthOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
A value that is added onto the calculated depth of the object
  
<a name='TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_held'></a>
`held` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not this item is currently being held by a [Person](Person 'TinyLife.Objects.Person')
  
  
<a name='TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)'></a>
## Furniture.Draw(GameTime, SpriteBatch, Vector2, Nullable&lt;Color&gt;) Method
Draws this object on the current [Map](MapObject#TinyLife_Objects_MapObject_Map 'TinyLife.Objects.MapObject.Map'), at the current [Position](MapObject#TinyLife_Objects_MapObject_Position 'TinyLife.Objects.MapObject.Position').  
```csharp
public sealed override void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 drawPos, System.Nullable<Microsoft.Xna.Framework.Color> overrideColor);
```
#### Parameters
<a name='TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current time
  
<a name='TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing
  
<a name='TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in draw space, to draw this furniture at
  
<a name='TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_)_overrideColor'></a>
`overrideColor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The color that should be used instead of this object's actual color. If null, the object's regular color should be used.
  
  
<a name='TinyLife_Objects_Furniture_DrawUi(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Ui_Elements_Element_float_int__)'></a>
## Furniture.DrawUi(GameTime, SpriteBatch, Element, float, int[]) Method
Draws this furniture in a ui context, rather than a world context.  
Scale is determined based on the element that is passed.  
```csharp
public void DrawUi(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, MLEM.Ui.Elements.Element element, float drawScale, int[] colors);
```
#### Parameters
<a name='TinyLife_Objects_Furniture_DrawUi(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Ui_Elements_Element_float_int__)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The current game time
  
<a name='TinyLife_Objects_Furniture_DrawUi(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Ui_Elements_Element_float_int__)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to draw with
  
<a name='TinyLife_Objects_Furniture_DrawUi(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Ui_Elements_Element_float_int__)_element'></a>
`element` [MLEM.Ui.Elements.Element](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Element 'MLEM.Ui.Elements.Element')  
The element to calculate scaling based on
  
<a name='TinyLife_Objects_Furniture_DrawUi(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Ui_Elements_Element_float_int__)_drawScale'></a>
`drawScale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale to draw the furniture with
  
<a name='TinyLife_Objects_Furniture_DrawUi(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Ui_Elements_Element_float_int__)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors to draw the furniture with
  
  
<a name='TinyLife_Objects_Furniture_GetActionSpotInfo(TinyLife_Objects_Person_TinyLife_Objects_ActionSpot_MLEM_Misc_Direction2)'></a>
## Furniture.GetActionSpotInfo(Person, ActionSpot, Direction2) Method
Returns a [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo') that corresponds to the given [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot') and rotation  
```csharp
public TinyLife.Actions.ActionInfo GetActionSpotInfo(TinyLife.Objects.Person person, TinyLife.Objects.ActionSpot spot, MLEM.Misc.Direction2 direction=MLEM.Misc.Direction2.None);
```
#### Parameters
<a name='TinyLife_Objects_Furniture_GetActionSpotInfo(TinyLife_Objects_Person_TinyLife_Objects_ActionSpot_MLEM_Misc_Direction2)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to query free action spots for
  
<a name='TinyLife_Objects_Furniture_GetActionSpotInfo(TinyLife_Objects_Person_TinyLife_Objects_ActionSpot_MLEM_Misc_Direction2)_spot'></a>
`spot` [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')  
The action spot to return an info for
  
<a name='TinyLife_Objects_Furniture_GetActionSpotInfo(TinyLife_Objects_Person_TinyLife_Objects_ActionSpot_MLEM_Misc_Direction2)_direction'></a>
`direction` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The direction to offset the [ActionLocation](ActionInfo#TinyLife_Actions_ActionInfo_ActionLocation 'TinyLife.Actions.ActionInfo.ActionLocation') by. Defaults to [MLEM.Misc.Direction2.None](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2.None 'MLEM.Misc.Direction2.None').
  
#### Returns
[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
A new action info with the given settings
  
<a name='TinyLife_Objects_Furniture_GetAiPriority(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)'></a>
## Furniture.GetAiPriority(Person, ObjectCategory) Method
Returns an integer that represents a priority for the [PersonAi](PersonAi 'TinyLife.Objects.PersonAi')'s interaction with this object.  
A higher priority means that this object will be picked over other objects (with lower priority).  
The default return value is 0, meaning that no special priority is assigned to this object.  
For any [Furniture](Furniture 'TinyLife.Objects.Furniture') with the [Bed](ObjectCategory#TinyLife_Objects_ObjectCategory_Bed 'TinyLife.Objects.ObjectCategory.Bed') category that is the person's [LastBedSleptIn](Person#TinyLife_Objects_Person_LastBedSleptIn 'TinyLife.Objects.Person.LastBedSleptIn'), 10 is returned.  
```csharp
public override int GetAiPriority(TinyLife.Objects.Person person, TinyLife.Objects.ObjectCategory categories);
```
#### Parameters
<a name='TinyLife_Objects_Furniture_GetAiPriority(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person whose AI is attempting to interact with this object
  
<a name='TinyLife_Objects_Furniture_GetAiPriority(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)_categories'></a>
`categories` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The categories that are relevant for the ai interaction
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
This object's priority
  
<a name='TinyLife_Objects_Furniture_GetCategories(TinyLife_Objects_Person)'></a>
## Furniture.GetCategories(Person) Method
Returns a set of [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory') flags that this object has, based on the given [Person](Person 'TinyLife.Objects.Person').  
```csharp
public sealed override TinyLife.Objects.ObjectCategory GetCategories(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Objects_Furniture_GetCategories(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to query categories for
  
#### Returns
[ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
A set of categories that this object has
  
<a name='TinyLife_Objects_Furniture_GetChildren_T_()'></a>
## Furniture.GetChildren&lt;T&gt;() Method
Returns a list of all of the children of this furniture.  
Children are all furnitures in the world that have their [ParentFurniture](Furniture#TinyLife_Objects_Furniture_ParentFurniture 'TinyLife.Objects.Furniture.ParentFurniture') set to this furniture instance.  
```csharp
public System.Collections.Generic.IEnumerable<T> GetChildren<T>()
    where T : TinyLife.Objects.MapObject;
```
#### Type parameters
<a name='TinyLife_Objects_Furniture_GetChildren_T_()_T'></a>
`T`  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](Furniture#TinyLife_Objects_Furniture_GetChildren_T_()_T 'TinyLife.Objects.Furniture.GetChildren&lt;T&gt;().T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A list of this furniture's children
  
<a name='TinyLife_Objects_Furniture_GetDescription()'></a>
## Furniture.GetDescription() Method
Returns a set of lines that are displayed in build mode when this furniture is hovered over, either in the buy menu or in the [FurnitureStorage](Household#TinyLife_World_Household_FurnitureStorage 'TinyLife.World.Household.FurnitureStorage').  
By default, info about [Reliability](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_Reliability 'TinyLife.Objects.FurnitureType.TypeSettings.Reliability') and [ElectricityRating](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_ElectricityRating 'TinyLife.Objects.FurnitureType.TypeSettings.ElectricityRating') is returned.  
```csharp
public virtual System.Collections.Generic.IEnumerable<string> GetDescription();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of description lines for this furniture item
  
<a name='TinyLife_Objects_Furniture_GetFreeActionSpot(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)'></a>
## Furniture.GetFreeActionSpot(Person, ObjectCategory) Method
Returns the first free action spot from [GetFreeActionSpots(Person, ObjectCategory)](Furniture#TinyLife_Objects_Furniture_GetFreeActionSpots(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory) 'TinyLife.Objects.Furniture.GetFreeActionSpots(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory)').  
```csharp
public (TinyLife.Objects.ActionSpot,MLEM.Misc.Direction2) GetFreeActionSpot(TinyLife.Objects.Person person, TinyLife.Objects.ObjectCategory context=null);
```
#### Parameters
<a name='TinyLife_Objects_Furniture_GetFreeActionSpot(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to query free action spots for
  
<a name='TinyLife_Objects_Furniture_GetFreeActionSpot(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)_context'></a>
`context` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The object category that this action spot needs to have
  
#### Returns
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')  
A free action spot and the direction it's free in, or an empty tuple if there is no free action spot
  
<a name='TinyLife_Objects_Furniture_GetFreeActionSpotInfo(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)'></a>
## Furniture.GetFreeActionSpotInfo(Person, ObjectCategory) Method
Returns the first free action spot, packed into an [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo').  
```csharp
public override TinyLife.Actions.ActionInfo GetFreeActionSpotInfo(TinyLife.Objects.Person person, TinyLife.Objects.ObjectCategory context=null);
```
#### Parameters
<a name='TinyLife_Objects_Furniture_GetFreeActionSpotInfo(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to query free action spots for
  
<a name='TinyLife_Objects_Furniture_GetFreeActionSpotInfo(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)_context'></a>
`context` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The object category that this action spot needs to have
  
#### Returns
[ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')  
The first free action spot as an [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')
  
<a name='TinyLife_Objects_Furniture_GetFreeActionSpots(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)'></a>
## Furniture.GetFreeActionSpots(Person, ObjectCategory) Method
Returns a list of [ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot') instances that are part of this furniture, which are considered free.  
Free, in this instance, is any spot that has the given category and is not currently occupied by another person.  
```csharp
public System.Collections.Generic.IEnumerable<(TinyLife.Objects.ActionSpot,MLEM.Misc.Direction2)> GetFreeActionSpots(TinyLife.Objects.Person person, TinyLife.Objects.ObjectCategory context);
```
#### Parameters
<a name='TinyLife_Objects_Furniture_GetFreeActionSpots(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person to query free action spots for
  
<a name='TinyLife_Objects_Furniture_GetFreeActionSpots(TinyLife_Objects_Person_TinyLife_Objects_ObjectCategory)_context'></a>
`context` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The object category that this action spot needs to have
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[ActionSpot](ActionSpot 'TinyLife.Objects.ActionSpot')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of action spots and the directions which they're free in
  
<a name='TinyLife_Objects_Furniture_GetFreeObjectSpot(TinyLife_Objects_FurnitureType_System_Nullable_Microsoft_Xna_Framework_Vector2_)'></a>
## Furniture.GetFreeObjectSpot(FurnitureType, Nullable&lt;Vector2&gt;) Method
Returns the first free [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot') on this furniture.  
Free, in this case, is any object spot that isn't already occupied by a different furniture.  
```csharp
public TinyLife.Objects.ObjectSpot GetFreeObjectSpot(TinyLife.Objects.FurnitureType type, System.Nullable<Microsoft.Xna.Framework.Vector2> position=null);
```
#### Parameters
<a name='TinyLife_Objects_Furniture_GetFreeObjectSpot(TinyLife_Objects_FurnitureType_System_Nullable_Microsoft_Xna_Framework_Vector2_)_type'></a>
`type` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The furniture type to find a free object spot for
  
<a name='TinyLife_Objects_Furniture_GetFreeObjectSpot(TinyLife_Objects_FurnitureType_System_Nullable_Microsoft_Xna_Framework_Vector2_)_position'></a>
`position` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The position that the object spot should be closest too. If null, no position will be preferred. Defaults to null.
  
#### Returns
[ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')  
A free object spot, or null if there is none
  
<a name='TinyLife_Objects_Furniture_GetPrice()'></a>
## Furniture.GetPrice() Method
Returns the price that this object can be bought or sold for.  
Note that, like in the case of the [Painting](Painting 'TinyLife.Objects.Painting'), the returned price isn't necessarily the full price that the object can be sold for. Instead, the price returned here should be the price that this object has when bought or sold from the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool') or similar.  
```csharp
public virtual float GetPrice();
```
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The object's price

Implements [GetPrice()](IPricedObject#TinyLife_World_IPricedObject_GetPrice() 'TinyLife.World.IPricedObject.GetPrice()')  
  
<a name='TinyLife_Objects_Furniture_GetVisibility()'></a>
## Furniture.GetVisibility() Method
Returns the visibility settings of this object.  
By default, [WhenVisible](Visibility#TinyLife_Objects_Visibility_WhenVisible 'TinyLife.Objects.Visibility.WhenVisible') is returned.  
For [Furniture](Furniture 'TinyLife.Objects.Furniture'), its [Visibility](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_Visibility 'TinyLife.Objects.FurnitureType.TypeSettings.Visibility') is returned instead.  
```csharp
public override TinyLife.Objects.Visibility GetVisibility();
```
#### Returns
[Visibility](Visibility 'TinyLife.Objects.Visibility')  
This object's visibility settings
  
<a name='TinyLife_Objects_Furniture_Intersects(MLEM_Misc_RectangleF)'></a>
## Furniture.Intersects(RectangleF) Method
Returns whether this map object intersects with the given rectangle.  
This is used for [GetObjects&lt;T&gt;(RectangleF)](Map#TinyLife_World_Map_GetObjects_T_(MLEM_Misc_RectangleF) 'TinyLife.World.Map.GetObjects&lt;T&gt;(MLEM.Misc.RectangleF)')
```csharp
public override bool Intersects(MLEM.Misc.RectangleF rectangle);
```
#### Parameters
<a name='TinyLife_Objects_Furniture_Intersects(MLEM_Misc_RectangleF)_rectangle'></a>
`rectangle` [MLEM.Misc.RectangleF](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.RectangleF 'MLEM.Misc.RectangleF')  
The area that should be checked for
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if this object intersects with the given rectangle
  
<a name='TinyLife_Objects_Furniture_NotifyNeighbors()'></a>
## Furniture.NotifyNeighbors() Method
Notifies all of the neighboring [Furniture](Furniture 'TinyLife.Objects.Furniture') objects of a change by calling their [OnNeighborChanged(Furniture)](Furniture#TinyLife_Objects_Furniture_OnNeighborChanged(TinyLife_Objects_Furniture) 'TinyLife.Objects.Furniture.OnNeighborChanged(TinyLife.Objects.Furniture)') methods.  
This is used by things like fences, which change their orientation if their neighbors are added or removed.  
```csharp
public void NotifyNeighbors();
```
  
<a name='TinyLife_Objects_Furniture_OnActionCompleted(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType_bool)'></a>
## Furniture.OnActionCompleted(Action, CompletionType, bool) Method
This method is called when an [Action](Action 'TinyLife.Actions.Action') that this object is involved in is completed.  
This object counts as involved in the action if its [ActionInfo](ActionInfo 'TinyLife.Actions.ActionInfo')'s [GetInvolvedObjects&lt;T&gt;(ObjectCategory, bool)](ActionInfo#TinyLife_Actions_ActionInfo_GetInvolvedObjects_T_(TinyLife_Objects_ObjectCategory_bool) 'TinyLife.Actions.ActionInfo.GetInvolvedObjects&lt;T&gt;(TinyLife.Objects.ObjectCategory, bool)') includes this object.  
By default, this method does nothing.  
```csharp
public override void OnActionCompleted(TinyLife.Actions.Action action, TinyLife.Actions.Action.CompletionType type, bool isAuxiliary);
```
#### Parameters
<a name='TinyLife_Objects_Furniture_OnActionCompleted(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType_bool)_action'></a>
`action` [Action](Action 'TinyLife.Actions.Action')  
The action
  
<a name='TinyLife_Objects_Furniture_OnActionCompleted(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType_bool)_type'></a>
`type` [CompletionType](Action_CompletionType 'TinyLife.Actions.Action.CompletionType')  
The type of the action's completion
  
<a name='TinyLife_Objects_Furniture_OnActionCompleted(TinyLife_Actions_Action_TinyLife_Actions_Action_CompletionType_bool)_isAuxiliary'></a>
`isAuxiliary` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this object counts as an auxiliary object. If this value is false, the object is th e[GetActionObject&lt;T&gt;()](ActionInfo#TinyLife_Actions_ActionInfo_GetActionObject_T_() 'TinyLife.Actions.ActionInfo.GetActionObject&lt;T&gt;()')
  
  
<a name='TinyLife_Objects_Furniture_OnAdded()'></a>
## Furniture.OnAdded() Method
This method is called when this object is added to a [Map](MapObject#TinyLife_Objects_MapObject_Map 'TinyLife.Objects.MapObject.Map').  
By default, it does nothing.  
```csharp
public override void OnAdded();
```
  
<a name='TinyLife_Objects_Furniture_OnNeighborChanged(TinyLife_Objects_Furniture)'></a>
## Furniture.OnNeighborChanged(Furniture) Method
This method gets called when any neighboring furniture changes. The neighboring furniture is passed.  
By default, this method does nothing, so calling base is not necessary.  
```csharp
protected virtual void OnNeighborChanged(TinyLife.Objects.Furniture neighbor);
```
#### Parameters
<a name='TinyLife_Objects_Furniture_OnNeighborChanged(TinyLife_Objects_Furniture)_neighbor'></a>
`neighbor` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The neighbor furniture that changed
  
  
<a name='TinyLife_Objects_Furniture_OnRemoved()'></a>
## Furniture.OnRemoved() Method
This method is called when this object is removed from a [Map](MapObject#TinyLife_Objects_MapObject_Map 'TinyLife.Objects.MapObject.Map').  
By default, it does nothing.  
```csharp
public override void OnRemoved();
```
  
<a name='TinyLife_Objects_Furniture_RemoveChildren_T_(System_Predicate_T_)'></a>
## Furniture.RemoveChildren&lt;T&gt;(Predicate&lt;T&gt;) Method
Removes all of the children from this furniture that match the given predicate.  
Children are all furnitures in the world that have their [ParentFurniture](Furniture#TinyLife_Objects_Furniture_ParentFurniture 'TinyLife.Objects.Furniture.ParentFurniture') set to this furniture instance.  
```csharp
public System.Collections.Generic.IEnumerable<T> RemoveChildren<T>(System.Predicate<T> predicate=null)
    where T : TinyLife.Objects.Furniture;
```
#### Type parameters
<a name='TinyLife_Objects_Furniture_RemoveChildren_T_(System_Predicate_T_)_T'></a>
`T`  
The type of children to remove
  
#### Parameters
<a name='TinyLife_Objects_Furniture_RemoveChildren_T_(System_Predicate_T_)_predicate'></a>
`predicate` [System.Predicate&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')[T](Furniture#TinyLife_Objects_Furniture_RemoveChildren_T_(System_Predicate_T_)_T 'TinyLife.Objects.Furniture.RemoveChildren&lt;T&gt;(System.Predicate&lt;T&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Predicate-1 'System.Predicate`1')  
The predicate to check children against. If null, all children will be removed.
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](Furniture#TinyLife_Objects_Furniture_RemoveChildren_T_(System_Predicate_T_)_T 'TinyLife.Objects.Furniture.RemoveChildren&lt;T&gt;(System.Predicate&lt;T&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The children that were removed from this furniture
  
<a name='TinyLife_Objects_Furniture_SetChild(TinyLife_Objects_ObjectSpot_TinyLife_Objects_Furniture_MLEM_Misc_Direction2)'></a>
## Furniture.SetChild(ObjectSpot, Furniture, Direction2) Method
Sets the child element in the given object spot to the given furniture and adds it to this furniture's [Map](Map 'TinyLife.World.Map').  
If there are already children in the given object spot, those are removed prior to adding the new child.  
```csharp
public void SetChild(TinyLife.Objects.ObjectSpot spot, TinyLife.Objects.Furniture item, MLEM.Misc.Direction2 rotation);
```
#### Parameters
<a name='TinyLife_Objects_Furniture_SetChild(TinyLife_Objects_ObjectSpot_TinyLife_Objects_Furniture_MLEM_Misc_Direction2)_spot'></a>
`spot` [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')  
The spot to add the child to
  
<a name='TinyLife_Objects_Furniture_SetChild(TinyLife_Objects_ObjectSpot_TinyLife_Objects_Furniture_MLEM_Misc_Direction2)_item'></a>
`item` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The furniture to add to the spot
  
<a name='TinyLife_Objects_Furniture_SetChild(TinyLife_Objects_ObjectSpot_TinyLife_Objects_Furniture_MLEM_Misc_Direction2)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The desired rotation of the child furniture
  
  
<a name='TinyLife_Objects_Furniture_SetChild(TinyLife_Objects_ObjectSpot_TinyLife_Objects_FurnitureType_MLEM_Misc_Direction2_int___System_Nullable_System_Guid_)'></a>
## Furniture.SetChild(ObjectSpot, FurnitureType, Direction2, int[], Nullable&lt;Guid&gt;) Method
Sets the child element in the given object spot to the given furniture and adds it to this furniture's [Map](Map 'TinyLife.World.Map').  
If there are already children in the given object spot, those are removed prior to adding the new child.  
```csharp
public void SetChild(TinyLife.Objects.ObjectSpot spot, TinyLife.Objects.FurnitureType type, MLEM.Misc.Direction2 rotation, int[] colors=null, System.Nullable<System.Guid> id=null);
```
#### Parameters
<a name='TinyLife_Objects_Furniture_SetChild(TinyLife_Objects_ObjectSpot_TinyLife_Objects_FurnitureType_MLEM_Misc_Direction2_int___System_Nullable_System_Guid_)_spot'></a>
`spot` [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')  
The spot to add the child to
  
<a name='TinyLife_Objects_Furniture_SetChild(TinyLife_Objects_ObjectSpot_TinyLife_Objects_FurnitureType_MLEM_Misc_Direction2_int___System_Nullable_System_Guid_)_type'></a>
`type` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The type of furniture to construct as the child
  
<a name='TinyLife_Objects_Furniture_SetChild(TinyLife_Objects_ObjectSpot_TinyLife_Objects_FurnitureType_MLEM_Misc_Direction2_int___System_Nullable_System_Guid_)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The desired rotation of the child furniture
  
<a name='TinyLife_Objects_Furniture_SetChild(TinyLife_Objects_ObjectSpot_TinyLife_Objects_FurnitureType_MLEM_Misc_Direction2_int___System_Nullable_System_Guid_)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors that the child should have
  
<a name='TinyLife_Objects_Furniture_SetChild(TinyLife_Objects_ObjectSpot_TinyLife_Objects_FurnitureType_MLEM_Misc_Direction2_int___System_Nullable_System_Guid_)_id'></a>
`id` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The id that the child should have, random by default
  
  
<a name='TinyLife_Objects_Furniture_SetParent(TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot)'></a>
## Furniture.SetParent(Furniture, ObjectSpot) Method
Sets the parent of this furniture, changing its [Position](MapObject#TinyLife_Objects_MapObject_Position 'TinyLife.Objects.MapObject.Position') and settings its [ParentObjectSpot](Furniture#TinyLife_Objects_Furniture_ParentObjectSpot 'TinyLife.Objects.Furniture.ParentObjectSpot') value.  
Note that this does not add the object to the map ([AddObject(MapObject)](Map#TinyLife_World_Map_AddObject(TinyLife_Objects_MapObject) 'TinyLife.World.Map.AddObject(TinyLife.Objects.MapObject)')).  
When modifying furniture in the world, it is preferred to use [SetChild(ObjectSpot, Furniture, Direction2)](Furniture#TinyLife_Objects_Furniture_SetChild(TinyLife_Objects_ObjectSpot_TinyLife_Objects_Furniture_MLEM_Misc_Direction2) 'TinyLife.Objects.Furniture.SetChild(TinyLife.Objects.ObjectSpot, TinyLife.Objects.Furniture, MLEM.Misc.Direction2)') on the parent furniture instead.  
```csharp
public void SetParent(TinyLife.Objects.Furniture parent, TinyLife.Objects.ObjectSpot spot);
```
#### Parameters
<a name='TinyLife_Objects_Furniture_SetParent(TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot)_parent'></a>
`parent` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The parent furniture to slot into
  
<a name='TinyLife_Objects_Furniture_SetParent(TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot)_spot'></a>
`spot` [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')  
The object spot to slot into
  
  
<a name='TinyLife_Objects_Furniture_Validate()'></a>
## Furniture.Validate() Method
This method is called when this object is loaded from disk.  
Returning false on this method causes the object to be removed from the map.  
By default, this method invokes [OnValidated](MapObject#TinyLife_Objects_MapObject_OnValidated 'TinyLife.Objects.MapObject.OnValidated') and [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public override bool Validate();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false if the object is not valid, true otherwise
  
