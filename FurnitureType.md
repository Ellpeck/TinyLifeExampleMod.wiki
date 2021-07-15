#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## FurnitureType Class
A furniture type is basically a blueprint for [Furniture](Furniture 'TinyLife.Objects.Furniture') objects.  
Each furniture type can create a furniture instance and the type's data will be transferred to the instance.  
Furniture types are automatically listed in the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool') if registered using [Register(TypeSettings)](FurnitureType#TinyLife_Objects_FurnitureType_Register(TinyLife_Objects_FurnitureType_TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)').  
```csharp
public class FurnitureType : MLEM.Misc.GenericDataHolder,
TinyLife.World.IPricedObject
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; FurnitureType  

Implements [IPricedObject](IPricedObject 'TinyLife.World.IPricedObject')  
### Fields
<a name='TinyLife_Objects_FurnitureType_Textures'></a>
## FurnitureType.Textures Field
The textures that this furniture type has.  
Each texture is automatically loaded based on the registered [MLEM.Data.DataTextureAtlas](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Data.DataTextureAtlas 'MLEM.Data.DataTextureAtlas') instances.  
If a furniture type has multiple [ColorMap](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_ColorMap 'TinyLife.Objects.FurnitureType.TypeSettings.ColorMap') entries (or multiple [ColorSchemes](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_ColorSchemes 'TinyLife.Objects.FurnitureType.TypeSettings.ColorSchemes')), additional texture regions will automatically be created to the right of the original texture region.  
```csharp
public readonly Dictionary<Direction2,TextureRegion[]> Textures;
```
#### Field Value
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')
  
<a name='TinyLife_Objects_FurnitureType_Types'></a>
## FurnitureType.Types Field
A list of all available furniture types. Register furniture types using [Register(TypeSettings)](FurnitureType#TinyLife_Objects_FurnitureType_Register(TinyLife_Objects_FurnitureType_TypeSettings) 'TinyLife.Objects.FurnitureType.Register(TinyLife.Objects.FurnitureType.TypeSettings)').  
```csharp
public static readonly IDictionary<string,FurnitureType> Types;
```
#### Field Value
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')
  
### Properties
<a name='TinyLife_Objects_FurnitureType_Rotations'></a>
## FurnitureType.Rotations Property
The valid rotations that this furniture has, which are automatically determined based on the available [Textures](FurnitureType#TinyLife_Objects_FurnitureType_Textures 'TinyLife.Objects.FurnitureType.Textures')
```csharp
public System.Collections.Generic.ICollection<MLEM.Misc.Direction2> Rotations { get; }
```
#### Property Value
[System.Collections.Generic.ICollection&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')
  
<a name='TinyLife_Objects_FurnitureType_Settings'></a>
## FurnitureType.Settings Property
This furniture type's settings  
```csharp
public TinyLife.Objects.FurnitureType.TypeSettings Settings { get; }
```
#### Property Value
[TypeSettings](FurnitureType_TypeSettings 'TinyLife.Objects.FurnitureType.TypeSettings')
  
### Methods
<a name='TinyLife_Objects_FurnitureType_AreWallsInTheWay(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2)'></a>
## FurnitureType.AreWallsInTheWay(Map, Vector2, Direction2) Method
Returns whether or not there would be walls in the way if this furniture type was placed at the given position with the given rotation  
```csharp
public bool AreWallsInTheWay(TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 pos, MLEM.Misc.Direction2 rotation);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_AreWallsInTheWay(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to place the furniture on
  
<a name='TinyLife_Objects_FurnitureType_AreWallsInTheWay(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the furniture should be placed at
  
<a name='TinyLife_Objects_FurnitureType_AreWallsInTheWay(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation that the furniture should have
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether there are walls in the way if the furniture gets placed in this location
  
<a name='TinyLife_Objects_FurnitureType_Construct(int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_System_Nullable_System_Guid_)'></a>
## FurnitureType.Construct(int[], Map, Vector2, Nullable&lt;Guid&gt;) Method
Constructs a new [Furniture](Furniture 'TinyLife.Objects.Furniture') object from this furniture type  
```csharp
public TinyLife.Objects.Furniture Construct(int[] colors, TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 pos, System.Nullable<System.Guid> id=null);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_Construct(int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_System_Nullable_System_Guid_)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The indices of the colors that the furniture should have
  
<a name='TinyLife_Objects_FurnitureType_Construct(int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_System_Nullable_System_Guid_)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map that the furniture should be added to
  
<a name='TinyLife_Objects_FurnitureType_Construct(int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_System_Nullable_System_Guid_)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the furniture should have
  
<a name='TinyLife_Objects_FurnitureType_Construct(int___TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_System_Nullable_System_Guid_)_id'></a>
`id` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The id that the furniture should have, or a random one by defualt
  
#### Returns
[Furniture](Furniture 'TinyLife.Objects.Furniture')  
A new furniture instance of this type
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)'></a>
## FurnitureType.DrawLayers(Map, Vector2, SpriteBatch, Vector2, Direction2, TextureRegion[], int[], float, bool, Furniture, AbstractSpot, Nullable&lt;Color&gt;, float, bool) Method
Draws the furniture type with the given data  
```csharp
public void DrawLayers(TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 position, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 drawPos, MLEM.Misc.Direction2 rotation, MLEM.Textures.TextureRegion[] layers, int[] colors, float scale, bool pivot=true, TinyLife.Objects.Furniture parent=null, TinyLife.Objects.AbstractSpot spot=null, System.Nullable<Microsoft.Xna.Framework.Color> overrideColor=null, float depthOffset=0f, bool held=false);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to draw the furniture type on
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_position'></a>
`position` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position on the map that the furniture is at
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch used for drawing
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that this furniture should be drawn at on the screen
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation of the furniture
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_layers'></a>
`layers` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The textures to draw this furniture with
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The indices in the [ColorSchemes](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_ColorSchemes 'TinyLife.Objects.FurnitureType.TypeSettings.ColorSchemes') that the furniture should be drawn with
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale that the furniture should be drawn with
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_pivot'></a>
`pivot` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the furniture should be shifted by its pivot point
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_parent'></a>
`parent` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The parent that the furniture is attached to. Can be null.
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_spot'></a>
`spot` [AbstractSpot](AbstractSpot 'TinyLife.Objects.AbstractSpot')  
The object spot that the furniture is on, or null if there is no [parent](FurnitureType#TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_parent 'TinyLife.Objects.FurnitureType.DrawLayers(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2, MLEM.Textures.TextureRegion[], int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.AbstractSpot, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, float, bool).parent')
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_overrideColor'></a>
`overrideColor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The color that should be used to draw this furniture instead of [colors](FurnitureType#TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_colors 'TinyLife.Objects.FurnitureType.DrawLayers(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2, MLEM.Textures.TextureRegion[], int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.AbstractSpot, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, float, bool).colors')
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_depthOffset'></a>
`depthOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
A value that is added to the depth calculation for drawing this furniture type
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_AbstractSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_held'></a>
`held` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not this item is currently being held by a [Person](Person 'TinyLife.Objects.Person')
  
  
<a name='TinyLife_Objects_FurnitureType_GetBestRotation(MLEM_Misc_Direction2)'></a>
## FurnitureType.GetBestRotation(Direction2) Method
Returns a [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2') that is closest to [goal](FurnitureType#TinyLife_Objects_FurnitureType_GetBestRotation(MLEM_Misc_Direction2)_goal 'TinyLife.Objects.FurnitureType.GetBestRotation(MLEM.Misc.Direction2).goal'), but that this object is allowed to have.  
The return value is guaranteed to be contained in [Rotations](FurnitureType#TinyLife_Objects_FurnitureType_Rotations 'TinyLife.Objects.FurnitureType.Rotations') and have the same verticality as [goal](FurnitureType#TinyLife_Objects_FurnitureType_GetBestRotation(MLEM_Misc_Direction2)_goal 'TinyLife.Objects.FurnitureType.GetBestRotation(MLEM.Misc.Direction2).goal'), or be the same value.  
```csharp
public MLEM.Misc.Direction2 GetBestRotation(MLEM.Misc.Direction2 goal);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_GetBestRotation(MLEM_Misc_Direction2)_goal'></a>
`goal` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The goal rotation
  
#### Returns
[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The closest possible rotation to the goal rotation
  
<a name='TinyLife_Objects_FurnitureType_GetCoveredTiles(Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Point)'></a>
## FurnitureType.GetCoveredTiles(Vector2, Point) Method
Returns a rectangle that contains all of the tiles which intersect with the furniture when placed at the given position, with the given size.  
```csharp
public static Microsoft.Xna.Framework.Rectangle GetCoveredTiles(Microsoft.Xna.Framework.Vector2 pos, Microsoft.Xna.Framework.Point size);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_GetCoveredTiles(Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Point)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position to place the furniture at
  
<a name='TinyLife_Objects_FurnitureType_GetCoveredTiles(Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Point)_size'></a>
`size` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The size of the furniture
  
#### Returns
[Microsoft.Xna.Framework.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Rectangle 'Microsoft.Xna.Framework.Rectangle')  
A rectangle with all of the tiles that are covered
  
<a name='TinyLife_Objects_FurnitureType_GetPrice()'></a>
## FurnitureType.GetPrice() Method
Returns the price that this object can be bought or sold for.  
Note that, like in the case of the [Painting](Painting 'TinyLife.Objects.Painting'), the returned price isn't necessarily the full price that the object can be sold for. Instead, the price returned here should be the price that this object has when bought or sold from the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool') or similar.  
```csharp
public float GetPrice();
```
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The object's price

Implements [GetPrice()](IPricedObject#TinyLife_World_IPricedObject_GetPrice() 'TinyLife.World.IPricedObject.GetPrice()')  
  
<a name='TinyLife_Objects_FurnitureType_GetReferenceTexture(System_Nullable_MLEM_Misc_Direction2_)'></a>
## FurnitureType.GetReferenceTexture(Nullable&lt;Direction2&gt;) Method
Returns the reference texture of this furniture type for the given rotation.  
The reference texture is the first layer of the texture for the given rotation.  
```csharp
public MLEM.Textures.TextureRegion GetReferenceTexture(System.Nullable<MLEM.Misc.Direction2> rotation=null);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_GetReferenceTexture(System_Nullable_MLEM_Misc_Direction2_)_rotation'></a>
`rotation` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The rotation to get the reference texture for. Defaults to [DefaultRotation](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_DefaultRotation 'TinyLife.Objects.FurnitureType.TypeSettings.DefaultRotation').
  
#### Returns
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The reference texture for the given rotation
  
<a name='TinyLife_Objects_FurnitureType_GetSize(MLEM_Misc_Direction2)'></a>
## FurnitureType.GetSize(Direction2) Method
Returns the [Size](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_Size 'TinyLife.Objects.FurnitureType.TypeSettings.Size') of this furniture type, modified based on the given rotation.  
```csharp
public Microsoft.Xna.Framework.Point GetSize(MLEM.Misc.Direction2 rotation);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_GetSize(MLEM_Misc_Direction2)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation to return the size for
  
#### Returns
[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The modified size
  
<a name='TinyLife_Objects_FurnitureType_GetTexture(string_bool)'></a>
## FurnitureType.GetTexture(string, bool) Method
Returns a [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion') with the given name, based on all of the textures in the base game and all [GetCustomFurnitureTextures()](Mod#TinyLife_Mods_Mod_GetCustomFurnitureTextures() 'TinyLife.Mods.Mod.GetCustomFurnitureTextures()') textures.  
```csharp
public static MLEM.Textures.TextureRegion GetTexture(string name, bool throwIfNotFound=true);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_GetTexture(string_bool)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the texture to get
  
<a name='TinyLife_Objects_FurnitureType_GetTexture(string_bool)_throwIfNotFound'></a>
`throwIfNotFound` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether an exception should be thrown if the texture is not found
  
#### Returns
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
A texture region with the given name, or null if there is none
  
<a name='TinyLife_Objects_FurnitureType_GetTextures(string_int_System_Func_MLEM_Misc_Direction2_bool_)'></a>
## FurnitureType.GetTextures(string, int, Func&lt;Direction2,bool&gt;) Method
Create a dictionary of textures for all [MLEM.Misc.Direction2Helper.Adjacent](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2Helper.Adjacent 'MLEM.Misc.Direction2Helper.Adjacent') directions that have a texture registered for them.  
Textures are gathered using [GetCustomFurnitureTextures()](Mod#TinyLife_Mods_Mod_GetCustomFurnitureTextures() 'TinyLife.Mods.Mod.GetCustomFurnitureTextures()'), and textures need to be suffixed with the direction's string to be recognized.  
This method is used for furniture of all kinds.  
```csharp
public static System.Collections.Generic.Dictionary<MLEM.Misc.Direction2,MLEM.Textures.TextureRegion[]> GetTextures(string name, int amount=1, System.Func<MLEM.Misc.Direction2,bool> shouldThrow=null);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_GetTextures(string_int_System_Func_MLEM_Misc_Direction2_bool_)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the texture to load
  
<a name='TinyLife_Objects_FurnitureType_GetTextures(string_int_System_Func_MLEM_Misc_Direction2_bool_)_amount'></a>
`amount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The amount of layers the texture has
  
<a name='TinyLife_Objects_FurnitureType_GetTextures(string_int_System_Func_MLEM_Misc_Direction2_bool_)_shouldThrow'></a>
`shouldThrow` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
Whether an exception should be thrown if the texture is not found
  
#### Returns
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')  
A dictionary of directions to texture layers
  
<a name='TinyLife_Objects_FurnitureType_GetWallsInTheWay(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2)'></a>
## FurnitureType.GetWallsInTheWay(Map, Vector2, Direction2) Method
Returns a set of walls that would be in the way if this furniture type was placed at the given position with the given rotation  
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.World.Wall> GetWallsInTheWay(TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 pos, MLEM.Misc.Direction2 rotation);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_GetWallsInTheWay(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to place the furniture on
  
<a name='TinyLife_Objects_FurnitureType_GetWallsInTheWay(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2)_pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the furniture should be placed at
  
<a name='TinyLife_Objects_FurnitureType_GetWallsInTheWay(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation that the furniture should have
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Wall](Wall 'TinyLife.World.Wall')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of walls that would be in the way
  
<a name='TinyLife_Objects_FurnitureType_HasCategory(TinyLife_Objects_ObjectCategory)'></a>
## FurnitureType.HasCategory(ObjectCategory) Method
Returns whether this type's [Settings](FurnitureType#TinyLife_Objects_FurnitureType_Settings 'TinyLife.Objects.FurnitureType.Settings') have any of the supplied [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory') values  
```csharp
public bool HasCategory(TinyLife.Objects.ObjectCategory category);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_HasCategory(TinyLife_Objects_ObjectCategory)_category'></a>
`category` [ObjectCategory](ObjectCategory 'TinyLife.Objects.ObjectCategory')  
The category to query
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the category is present
  
<a name='TinyLife_Objects_FurnitureType_Register(TinyLife_Objects_FurnitureType_TypeSettings)'></a>
## FurnitureType.Register(TypeSettings) Method
Registers a custom furniture type  
```csharp
public static TinyLife.Objects.FurnitureType Register(TinyLife.Objects.FurnitureType.TypeSettings settings);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_Register(TinyLife_Objects_FurnitureType_TypeSettings)_settings'></a>
`settings` [TypeSettings](FurnitureType_TypeSettings 'TinyLife.Objects.FurnitureType.TypeSettings')  
The settings to apply to the custom furniture type
  
#### Returns
[FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The registered furniture type
  
<a name='TinyLife_Objects_FurnitureType_RegisterAll(System_Collections_Generic_IEnumerable_TinyLife_Objects_FurnitureType_TypeSettings_)'></a>
## FurnitureType.RegisterAll(IEnumerable&lt;TypeSettings&gt;) Method
Registers a set of custom furniture type and returns them  
```csharp
public static TinyLife.Objects.FurnitureType[] RegisterAll(System.Collections.Generic.IEnumerable<TinyLife.Objects.FurnitureType.TypeSettings> settings);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_RegisterAll(System_Collections_Generic_IEnumerable_TinyLife_Objects_FurnitureType_TypeSettings_)_settings'></a>
`settings` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[TypeSettings](FurnitureType_TypeSettings 'TinyLife.Objects.FurnitureType.TypeSettings')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
The settings to apply to the custom furniture type
  
#### Returns
[FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The registered furniture types
  
