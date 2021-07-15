#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## CornerFurniture Class
A corner furniture is a piece of furniture that has an additional set of corner textures that it can display in various conditions.  
The default [CornerFurniture](CornerFurniture 'TinyLife.Objects.CornerFurniture') class can be used for things like hedges, which only have a single vertical and horizontal rotation each.  
For objects like counters which have four distinct rotations, the subclass [Counter](CornerFurniture_Counter 'TinyLife.Objects.CornerFurniture.Counter') can be used.  
For objects with custom connection logic, you can override [ShouldConnectTo(Furniture)](CornerFurniture#TinyLife_Objects_CornerFurniture_ShouldConnectTo(TinyLife_Objects_Furniture) 'TinyLife.Objects.CornerFurniture.ShouldConnectTo(TinyLife.Objects.Furniture)') and [GetCornerStatus(Dictionary&lt;Direction2,Direction2&gt;)](CornerFurniture#TinyLife_Objects_CornerFurniture_GetCornerStatus(System_Collections_Generic_Dictionary_MLEM_Misc_Direction2_MLEM_Misc_Direction2_) 'TinyLife.Objects.CornerFurniture.GetCornerStatus(System.Collections.Generic.Dictionary&lt;MLEM.Misc.Direction2,MLEM.Misc.Direction2&gt;)').  
```csharp
public class CornerFurniture : TinyLife.Objects.Furniture
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; [MapObject](MapObject 'TinyLife.Objects.MapObject') &#129106; [Furniture](Furniture 'TinyLife.Objects.Furniture') &#129106; CornerFurniture  

Derived  
&#8627; [Counter](CornerFurniture_Counter 'TinyLife.Objects.CornerFurniture.Counter')  
### Constructors
<a name='TinyLife_Objects_CornerFurniture_CornerFurniture(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)'></a>
## CornerFurniture.CornerFurniture(Guid, FurnitureType, int[], Map, Vector2) Constructor
Creates a new furniture instance.  
By default, this is done using [Construct(int[], Map, Vector2, Nullable&lt;Guid&gt;)](FurnitureType#TinyLife_Objects_FurnitureType_Construct(int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_System_Nullable_System_Guid_) 'TinyLife.Objects.FurnitureType.Construct(int[], TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;System.Guid&gt;)').  
```csharp
public CornerFurniture(System.Guid id, TinyLife.Objects.FurnitureType type, int[] colors, TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 pos);
```
#### Parameters
<a name='TinyLife_Objects_CornerFurniture_CornerFurniture(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_id'></a>
`id` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The id to apply to the created furniture instance
  
<a name='TinyLife_Objects_CornerFurniture_CornerFurniture(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_type'></a>
`type` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The type to create an instance of
  
<a name='TinyLife_Objects_CornerFurniture_CornerFurniture(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors to apply to the furniture
  
<a name='TinyLife_Objects_CornerFurniture_CornerFurniture(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to create the furniture on
  
<a name='TinyLife_Objects_CornerFurniture_CornerFurniture(System_Guid_TinyLife_Objects_FurnitureType_int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the furniture should have
  
  
### Methods
<a name='TinyLife_Objects_CornerFurniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)'></a>
## CornerFurniture.Draw(GameTime, SpriteBatch, Vector2, Vector2, Nullable&lt;Color&gt;, Direction2, int[], float, bool, Furniture, AbstractSpot, float, bool) Method
Draws this furniture in the world with the given settings.  
This is a more generalized version of [Draw(GameTime, SpriteBatch, Vector2, Nullable&lt;Color&gt;)](Furniture#TinyLife_Objects_Furniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color_) 'TinyLife.Objects.Furniture.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;)')
```csharp
public override void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 pos, Microsoft.Xna.Framework.Vector2 drawPos, System.Nullable<Microsoft.Xna.Framework.Color> overrideColor, MLEM.Misc.Direction2 rotation, int[] colors, float drawScale, bool pivot, TinyLife.Objects.Furniture parent, TinyLife.Objects.AbstractSpot parentSpot, float depthOffset, bool held);
```
#### Parameters
<a name='TinyLife_Objects_CornerFurniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game time
  
<a name='TinyLife_Objects_CornerFurniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to draw with
  
<a name='TinyLife_Objects_CornerFurniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in world space, that the furniture is at
  
<a name='TinyLife_Objects_CornerFurniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in draw space, to draw the furniture at
  
<a name='TinyLife_Objects_CornerFurniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_overrideColor'></a>
`overrideColor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
An optional color to override the default colors of the furniture
  
<a name='TinyLife_Objects_CornerFurniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation of the furniture
  
<a name='TinyLife_Objects_CornerFurniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors to draw the furniture with
  
<a name='TinyLife_Objects_CornerFurniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_drawScale'></a>
`drawScale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale to draw the furniture with
  
<a name='TinyLife_Objects_CornerFurniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_pivot'></a>
`pivot` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not to move the furniture by its texture's pivot point
  
<a name='TinyLife_Objects_CornerFurniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_parent'></a>
`parent` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The object that this furniture is latched on to, or null if there is none
  
<a name='TinyLife_Objects_CornerFurniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_parentSpot'></a>
`parentSpot` [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot')  
The object spot that this furntiture is in, or null if there is none
  
<a name='TinyLife_Objects_CornerFurniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_depthOffset'></a>
`depthOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
A value that is added onto the calculated depth of the object
  
<a name='TinyLife_Objects_CornerFurniture_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Vector2_System_Nullable_Microsoft_Xna_Framework_Color__MLEM_Misc_Direction2_int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_float_bool)_held'></a>
`held` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not this item is currently being held by a [Person](Person 'TinyLife.Objects.Person')
  
  
<a name='TinyLife_Objects_CornerFurniture_GetCornerStatus(System_Collections_Generic_Dictionary_MLEM_Misc_Direction2_MLEM_Misc_Direction2_)'></a>
## CornerFurniture.GetCornerStatus(Dictionary&lt;Direction2,Direction2&gt;) Method
A method that is used to determine the corner status that this furniture should have, based on the given [neighborRotations](CornerFurniture#TinyLife_Objects_CornerFurniture_GetCornerStatus(System_Collections_Generic_Dictionary_MLEM_Misc_Direction2_MLEM_Misc_Direction2_)_neighborRotations 'TinyLife.Objects.CornerFurniture.GetCornerStatus(System.Collections.Generic.Dictionary&lt;MLEM.Misc.Direction2,MLEM.Misc.Direction2&gt;).neighborRotations').  
The neighbor rotations are previously gathered based on the information returned for each neighbor in [ShouldConnectTo(Furniture)](CornerFurniture#TinyLife_Objects_CornerFurniture_ShouldConnectTo(TinyLife_Objects_Furniture) 'TinyLife.Objects.CornerFurniture.ShouldConnectTo(TinyLife.Objects.Furniture)').  
```csharp
protected virtual MLEM.Misc.Direction2 GetCornerStatus(System.Collections.Generic.Dictionary<MLEM.Misc.Direction2,MLEM.Misc.Direction2> neighborRotations);
```
#### Parameters
<a name='TinyLife_Objects_CornerFurniture_GetCornerStatus(System_Collections_Generic_Dictionary_MLEM_Misc_Direction2_MLEM_Misc_Direction2_)_neighborRotations'></a>
`neighborRotations` [System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')  
The rotations of each neighbor, where the keys are the direction that the neighbor is in, and the values are the neighbor's [Rotation](Furniture#TinyLife_Objects_Furniture_Rotation 'TinyLife.Objects.Furniture.Rotation')
  
#### Returns
[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The direction of the texture that should be used for this corner, or [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2') for no connection
  
<a name='TinyLife_Objects_CornerFurniture_OnNeighborChanged(TinyLife_Objects_Furniture)'></a>
## CornerFurniture.OnNeighborChanged(Furniture) Method
This method gets called when any neighboring furniture changes. The neighboring furniture is passed.  
By default, this method does nothing, so calling base is not necessary.  
```csharp
protected override void OnNeighborChanged(TinyLife.Objects.Furniture neighbor);
```
#### Parameters
<a name='TinyLife_Objects_CornerFurniture_OnNeighborChanged(TinyLife_Objects_Furniture)_neighbor'></a>
`neighbor` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The neighbor furniture that changed
  
  
<a name='TinyLife_Objects_CornerFurniture_ShouldConnectTo(TinyLife_Objects_Furniture)'></a>
## CornerFurniture.ShouldConnectTo(Furniture) Method
A method that determines whether this corner furniture should connect to the given neighboring furniture.  
If this method returns true, the neighbor's rotation is passed to [GetCornerStatus(Dictionary&lt;Direction2,Direction2&gt;)](CornerFurniture#TinyLife_Objects_CornerFurniture_GetCornerStatus(System_Collections_Generic_Dictionary_MLEM_Misc_Direction2_MLEM_Misc_Direction2_) 'TinyLife.Objects.CornerFurniture.GetCornerStatus(System.Collections.Generic.Dictionary&lt;MLEM.Misc.Direction2,MLEM.Misc.Direction2&gt;)').  
```csharp
protected virtual bool ShouldConnectTo(TinyLife.Objects.Furniture neighbor);
```
#### Parameters
<a name='TinyLife_Objects_CornerFurniture_ShouldConnectTo(TinyLife_Objects_Furniture)_neighbor'></a>
`neighbor` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The neighbor to connect to
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this object should connect to the neighbor furniture
  
<a name='TinyLife_Objects_CornerFurniture_Validate()'></a>
## CornerFurniture.Validate() Method
This method is called when this object is loaded from disk.  
Returning false on this method causes the object to be removed from the map.  
By default, this method invokes [OnValidated](MapObject#TinyLife_Objects_MapObject_OnValidated 'TinyLife.Objects.MapObject.OnValidated') and [OnEventsAttachable](MapObject#TinyLife_Objects_MapObject_OnEventsAttachable 'TinyLife.Objects.MapObject.OnEventsAttachable').  
```csharp
public override bool Validate();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false if the object is not valid, true otherwise
  
