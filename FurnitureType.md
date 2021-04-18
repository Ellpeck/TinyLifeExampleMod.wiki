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
<a name='TinyLife_Objects_FurnitureType_ReferenceTexture'></a>
## FurnitureType.ReferenceTexture Property
A reference texture that is used for visual size calculations. Always returns the first available texture of [DefaultRotation](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_DefaultRotation 'TinyLife.Objects.FurnitureType.TypeSettings.DefaultRotation') in [Textures](FurnitureType#TinyLife_Objects_FurnitureType_Textures 'TinyLife.Objects.FurnitureType.Textures')
```csharp
public MLEM.Textures.TextureRegion ReferenceTexture { get; }
```
#### Property Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')
  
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
  
<a name='TinyLife_Objects_FurnitureType_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_float_bool_bool_bool)'></a>
## FurnitureType.DrawColumns(Map, Vector2, Direction2, SpriteBatch, Vector2, TextureRegion, Color, float, Point, bool, Furniture, ObjectSpot, float, bool, bool, bool) Method
Draws the given texture region in columns, which allows for depth calculation in isometric view to be possible.  
Bigger objects, including all furniture, are drawn in this matter.  
```csharp
public static void DrawColumns(TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 position, MLEM.Misc.Direction2 rotation, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 drawPos, MLEM.Textures.TextureRegion texture, Microsoft.Xna.Framework.Color color, float scale, Microsoft.Xna.Framework.Point size, bool pivot=true, TinyLife.Objects.Furniture parent=null, TinyLife.Objects.ObjectSpot spot=null, float depthOffset=0f, bool mirror=false, bool wallHanging=false, bool groundItem=false);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_float_bool_bool_bool)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map that the object is on
  
<a name='TinyLife_Objects_FurnitureType_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_float_bool_bool_bool)_position'></a>
`position` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the object is on, in world space
  
<a name='TinyLife_Objects_FurnitureType_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_float_bool_bool_bool)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation that this object has, used for some calculations
  
<a name='TinyLife_Objects_FurnitureType_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_float_bool_bool_bool)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to draw with
  
<a name='TinyLife_Objects_FurnitureType_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_float_bool_bool_bool)_drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position to draw at, in draw space
  
<a name='TinyLife_Objects_FurnitureType_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_float_bool_bool_bool)_texture'></a>
`texture` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The texture region to draw
  
<a name='TinyLife_Objects_FurnitureType_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_float_bool_bool_bool)_color'></a>
`color` [Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')  
The color to draw with
  
<a name='TinyLife_Objects_FurnitureType_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_float_bool_bool_bool)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale to draw at
  
<a name='TinyLife_Objects_FurnitureType_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_float_bool_bool_bool)_size'></a>
`size` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The size, in tiles, that this object has
  
<a name='TinyLife_Objects_FurnitureType_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_float_bool_bool_bool)_pivot'></a>
`pivot` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the object should be translated by the texture's pivot point
  
<a name='TinyLife_Objects_FurnitureType_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_float_bool_bool_bool)_parent'></a>
`parent` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The object's parent object
  
<a name='TinyLife_Objects_FurnitureType_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_float_bool_bool_bool)_spot'></a>
`spot` [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')  
The object's parent spot
  
<a name='TinyLife_Objects_FurnitureType_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_float_bool_bool_bool)_depthOffset'></a>
`depthOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
A value that is added to the calculated object's depth
  
<a name='TinyLife_Objects_FurnitureType_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_float_bool_bool_bool)_mirror'></a>
`mirror` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not to mirror the texture
  
<a name='TinyLife_Objects_FurnitureType_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_float_bool_bool_bool)_wallHanging'></a>
`wallHanging` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not this object is hanging on a wall
  
<a name='TinyLife_Objects_FurnitureType_DrawColumns(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_float_Microsoft_Xna_Framework_Point_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_float_bool_bool_bool)_groundItem'></a>
`groundItem` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not this item is considered a ground item (that doesn't have any collisions)
  
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)'></a>
## FurnitureType.DrawLayers(Map, Vector2, SpriteBatch, Vector2, Direction2, TextureRegion[], int[], float, bool, Furniture, ObjectSpot, Nullable&lt;Color&gt;, float, bool) Method
Draws the furniture type with the given data  
```csharp
public void DrawLayers(TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 position, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 drawPos, MLEM.Misc.Direction2 rotation, MLEM.Textures.TextureRegion[] layers, int[] colors, float scale, bool pivot=true, TinyLife.Objects.Furniture parent=null, TinyLife.Objects.ObjectSpot spot=null, System.Nullable<Microsoft.Xna.Framework.Color> overrideColor=null, float depthOffset=0f, bool held=false);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to draw the furniture type on
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_position'></a>
`position` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position on the map that the furniture is at
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch used for drawing
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that this furniture should be drawn at on the screen
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation of the furniture
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_layers'></a>
`layers` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The textures to draw this furniture with
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The indices in the [ColorSchemes](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_ColorSchemes 'TinyLife.Objects.FurnitureType.TypeSettings.ColorSchemes') that the furniture should be drawn with
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale that the furniture should be drawn with
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_pivot'></a>
`pivot` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the furniture should be shifted by its pivot point
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_parent'></a>
`parent` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The parent that the furniture is attached to. Can be null.
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_spot'></a>
`spot` [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')  
The object spot that the furniture is on, or null if there is no [parent](FurnitureType#TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_parent 'TinyLife.Objects.FurnitureType.DrawLayers(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2, MLEM.Textures.TextureRegion[], int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, float, bool).parent')
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_overrideColor'></a>
`overrideColor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The color that should be used to draw this furniture instead of [colors](FurnitureType#TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_colors 'TinyLife.Objects.FurnitureType.DrawLayers(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Graphics.SpriteBatch, Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2, MLEM.Textures.TextureRegion[], int[], float, bool, TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, System.Nullable&lt;Microsoft.Xna.Framework.Color&gt;, float, bool).colors')
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_depthOffset'></a>
`depthOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
A value that is added to the depth calculation for drawing this furniture type
  
<a name='TinyLife_Objects_FurnitureType_DrawLayers(TinyLife_World_Map_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion___int___float_bool_TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_System_Nullable_Microsoft_Xna_Framework_Color__float_bool)_held'></a>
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
  
<a name='TinyLife_Objects_FurnitureType_GetColumns(MLEM_Misc_Direction2)'></a>
## FurnitureType.GetColumns(Direction2) Method
Returns the amount of columns that this furniture should be drawn in, based on the given rotation.  
```csharp
public int GetColumns(MLEM.Misc.Direction2 rotation);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_GetColumns(MLEM_Misc_Direction2)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The amount of columns to draw
  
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
  
<a name='TinyLife_Objects_FurnitureType_GetTexture(string)'></a>
## FurnitureType.GetTexture(string) Method
Returns a [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion') with the given name, based on all of the textures in the base game and all [GetCustomFurnitureTextures()](Mod#TinyLife_Mods_Mod_GetCustomFurnitureTextures() 'TinyLife.Mods.Mod.GetCustomFurnitureTextures()') textures.  
```csharp
public static MLEM.Textures.TextureRegion GetTexture(string name);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_GetTexture(string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the texture to get
  
#### Returns
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
A texture region with the given name, or null if there is none
  
<a name='TinyLife_Objects_FurnitureType_GetTextures(string_int)'></a>
## FurnitureType.GetTextures(string, int) Method
Create a dictionary of textures for all [MLEM.Misc.Direction2Helper.Adjacent](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2Helper.Adjacent 'MLEM.Misc.Direction2Helper.Adjacent') directions that have a texture registered for them.  
Textures are gathered using [GetCustomFurnitureTextures()](Mod#TinyLife_Mods_Mod_GetCustomFurnitureTextures() 'TinyLife.Mods.Mod.GetCustomFurnitureTextures()'), and textures need to be suffixed with the direction's string to be recognized.  
This method is used for furniture of all kinds.  
```csharp
public static System.Collections.Generic.Dictionary<MLEM.Misc.Direction2,MLEM.Textures.TextureRegion[]> GetTextures(string name, int amount=1);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_GetTextures(string_int)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the texture to load
  
<a name='TinyLife_Objects_FurnitureType_GetTextures(string_int)_amount'></a>
`amount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The amount of layers the texture has
  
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
Register a custom furniture type.  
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
  
<a name='TinyLife_Objects_FurnitureType_SlotIntoActionSpot(Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_float_int_Microsoft_Xna_Framework_Vector2_float)'></a>
## FurnitureType.SlotIntoActionSpot(Vector2, Direction2, float, int, Vector2, float) Method
A helper method that modifies [depthPos](FurnitureType#TinyLife_Objects_FurnitureType_SlotIntoActionSpot(Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_float_int_Microsoft_Xna_Framework_Vector2_float)_depthPos 'TinyLife.Objects.FurnitureType.SlotIntoActionSpot(Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2, float, int, Microsoft.Xna.Framework.Vector2, float).depthPos') and [depthOffset](FurnitureType#TinyLife_Objects_FurnitureType_SlotIntoActionSpot(Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_float_int_Microsoft_Xna_Framework_Vector2_float)_depthOffset 'TinyLife.Objects.FurnitureType.SlotIntoActionSpot(Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2, float, int, Microsoft.Xna.Framework.Vector2, float).depthOffset') so that they can be used for depth calculations that will make an object look as if it was slotted into the given action spot  
```csharp
public void SlotIntoActionSpot(Microsoft.Xna.Framework.Vector2 furniturePosition, MLEM.Misc.Direction2 furnitureRotation, float visualWidth, int spotDrawLayer, ref Microsoft.Xna.Framework.Vector2 depthPos, out float depthOffset);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_SlotIntoActionSpot(Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_float_int_Microsoft_Xna_Framework_Vector2_float)_furniturePosition'></a>
`furniturePosition` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position of the furniture to slot into
  
<a name='TinyLife_Objects_FurnitureType_SlotIntoActionSpot(Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_float_int_Microsoft_Xna_Framework_Vector2_float)_furnitureRotation'></a>
`furnitureRotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation of the furniture to slot into
  
<a name='TinyLife_Objects_FurnitureType_SlotIntoActionSpot(Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_float_int_Microsoft_Xna_Framework_Vector2_float)_visualWidth'></a>
`visualWidth` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The width, in display-space pixels, of the object that should be slotted into the action spot
  
<a name='TinyLife_Objects_FurnitureType_SlotIntoActionSpot(Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_float_int_Microsoft_Xna_Framework_Vector2_float)_spotDrawLayer'></a>
`spotDrawLayer` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The layer (of the furniture's textures) that the object should be drawn on top of
  
<a name='TinyLife_Objects_FurnitureType_SlotIntoActionSpot(Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_float_int_Microsoft_Xna_Framework_Vector2_float)_depthPos'></a>
`depthPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The current position of the object to slot into the furniture, which is modified to contain the final depth position
  
<a name='TinyLife_Objects_FurnitureType_SlotIntoActionSpot(Microsoft_Xna_Framework_Vector2_MLEM_Misc_Direction2_float_int_Microsoft_Xna_Framework_Vector2_float)_depthOffset'></a>
`depthOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The offset added to the object's depth when it is slotted into the action spot
  
  
<a name='TinyLife_Objects_FurnitureType_SlotIntoObjectSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Point)'></a>
## FurnitureType.SlotIntoObjectSpot(Furniture, ObjectSpot, Point, Vector2, Point) Method
A helper method that modifies [depthPos](FurnitureType#TinyLife_Objects_FurnitureType_SlotIntoObjectSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Point)_depthPos 'TinyLife.Objects.FurnitureType.SlotIntoObjectSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Point).depthPos') and [drawSize](FurnitureType#TinyLife_Objects_FurnitureType_SlotIntoObjectSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Point)_drawSize 'TinyLife.Objects.FurnitureType.SlotIntoObjectSpot(TinyLife.Objects.Furniture, TinyLife.Objects.ObjectSpot, Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Vector2, Microsoft.Xna.Framework.Point).drawSize') to make an object look like it is slotted into the given [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')
```csharp
public static void SlotIntoObjectSpot(TinyLife.Objects.Furniture parent, TinyLife.Objects.ObjectSpot spot, Microsoft.Xna.Framework.Point furnitureSize, ref Microsoft.Xna.Framework.Vector2 depthPos, out Microsoft.Xna.Framework.Point drawSize);
```
#### Parameters
<a name='TinyLife_Objects_FurnitureType_SlotIntoObjectSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Point)_parent'></a>
`parent` [Furniture](Furniture 'TinyLife.Objects.Furniture')  
The furniture that the object spot belongs to
  
<a name='TinyLife_Objects_FurnitureType_SlotIntoObjectSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Point)_spot'></a>
`spot` [ObjectSpot](ObjectSpot 'TinyLife.Objects.ObjectSpot')  
The object spot to slot into
  
<a name='TinyLife_Objects_FurnitureType_SlotIntoObjectSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Point)_furnitureSize'></a>
`furnitureSize` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The size of the furniture
  
<a name='TinyLife_Objects_FurnitureType_SlotIntoObjectSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Point)_depthPos'></a>
`depthPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the object that should be slotted into the spot is currently in. This value is modified to contain the final depth position.
  
<a name='TinyLife_Objects_FurnitureType_SlotIntoObjectSpot(TinyLife_Objects_Furniture_TinyLife_Objects_ObjectSpot_Microsoft_Xna_Framework_Point_Microsoft_Xna_Framework_Vector2_Microsoft_Xna_Framework_Point)_drawSize'></a>
`drawSize` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The size, in world space, that the object slotted into the spot will have, which is the amount of tiles it will cover when in the object spot
  
  
