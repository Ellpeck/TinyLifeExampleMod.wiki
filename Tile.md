#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## Tile Class
A tile is an object on a [Map](Map 'TinyLife.World.Map') that represents the covering of the ground (or the ground itself)  
```csharp
public class Tile :
TinyLife.World.IPricedObject
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Tile  

Implements [IPricedObject](IPricedObject 'TinyLife.World.IPricedObject')  
### Fields
<a name='TinyLife_World_Tile_BaseName'></a>
## Tile.BaseName Field
The name of this type of tile. Whereas [Name](Tile#TinyLife_World_Tile_Name 'TinyLife.World.Tile.Name') has the index of its [Colors](Tile#TinyLife_World_Tile_Colors 'TinyLife.World.Tile.Colors') appended to it, this one is just the type's name.  
```csharp
public readonly string BaseName;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_World_Tile_CanBuy'></a>
## Tile.CanBuy Field
A field that indicates whether this tile can be bought without the "ShowNonBuyable" cheat enabled  
```csharp
public readonly bool CanBuy;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_World_Tile_Colors'></a>
## Tile.Colors Field
The indices of the colors in each [ColorSchemes](Tile#TinyLife_World_Tile_ColorSchemes 'TinyLife.World.Tile.ColorSchemes') entry that this tile has  
```csharp
public readonly int[] Colors;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_World_Tile_ColorSchemes'></a>
## Tile.ColorSchemes Field
The color scheme that this tile can have  
```csharp
public readonly ColorScheme[] ColorSchemes;
```
#### Field Value
[ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_World_Tile_Height'></a>
## Tile.Height Field
The height of each tile, in pixels  
```csharp
public static readonly int Height;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_World_Tile_Icon'></a>
## Tile.Icon Field
The build mode icon for this object, which represents the category / theme / mod that it comes from.  
If this value is nonnull, the icon will be displayed in the corner of the build mode button for this object.  
```csharp
public readonly TextureRegion Icon;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')
  
<a name='TinyLife_World_Tile_Name'></a>
## Tile.Name Field
The name of this specific tile. This is comprised of the [BaseName](Tile#TinyLife_World_Tile_BaseName 'TinyLife.World.Tile.BaseName') with the [Colors](Tile#TinyLife_World_Tile_Colors 'TinyLife.World.Tile.Colors')'s index attached to it.  
```csharp
public readonly string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_World_Tile_Natural'></a>
## Tile.Natural Field
A field that indicates whether this tile is considered natural.  
A natural tile is a tile that objects with the [NaturalGroundRequired](ObjectCategory#TinyLife_Objects_ObjectCategory_NaturalGroundRequired 'TinyLife.Objects.ObjectCategory.NaturalGroundRequired') category can be placed on.  
```csharp
public readonly bool Natural;
```
#### Field Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
<a name='TinyLife_World_Tile_PathCostModifier'></a>
## Tile.PathCostModifier Field
A field that indicates the "cost" for pathfinding of this tile.  
The default modifier is 1, and it should not be set to a value lower than that.  
```csharp
public readonly float PathCostModifier;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_World_Tile_Price'></a>
## Tile.Price Field
The price of this tile  
```csharp
public readonly int Price;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_World_Tile_ReferencePrice'></a>
## Tile.ReferencePrice Field
The reference price for tiles.  
Since Grass is replaced by Concrete in a newly created room, the two tiles have to cost the same. This is that price.  
This value is set to 5.  
```csharp
public const int ReferencePrice = 5;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_World_Tile_Tiles'></a>
## Tile.Tiles Field
A registry of all tiles that exist in the game and its mods  
```csharp
public static readonly IDictionary<string,Tile[]> Tiles;
```
#### Field Value
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[Tile](Tile 'TinyLife.World.Tile')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')
  
<a name='TinyLife_World_Tile_Width'></a>
## Tile.Width Field
The width of each tile, in pixels  
```csharp
public static readonly int Width;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
### Methods
<a name='TinyLife_World_Tile_Draw(Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_float_float_System_Nullable_MLEM_Misc_Direction2_)'></a>
## Tile.Draw(SpriteBatch, Vector2, float, float, Nullable&lt;Direction2&gt;) Method
Draws this tile at the given position in the world  
```csharp
public void Draw(Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 drawPos, float depth, float scale, System.Nullable<MLEM.Misc.Direction2> cameraRotation=null);
```
#### Parameters
<a name='TinyLife_World_Tile_Draw(Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_float_float_System_Nullable_MLEM_Misc_Direction2_)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing
  
<a name='TinyLife_World_Tile_Draw(Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_float_float_System_Nullable_MLEM_Misc_Direction2_)_drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in screen space, to draw at
  
<a name='TinyLife_World_Tile_Draw(Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_float_float_System_Nullable_MLEM_Misc_Direction2_)_depth'></a>
`depth` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The depth to use for drawing
  
<a name='TinyLife_World_Tile_Draw(Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_float_float_System_Nullable_MLEM_Misc_Direction2_)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale to draw the tile with
  
<a name='TinyLife_World_Tile_Draw(Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_float_float_System_Nullable_MLEM_Misc_Direction2_)_cameraRotation'></a>
`cameraRotation` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The camera rotation that this tile should be drawn with. Defaults to the current [CameraRotation](Options#TinyLife_Options_CameraRotation 'TinyLife.Options.CameraRotation')
  
  
<a name='TinyLife_World_Tile_DrawUi(MLEM_Ui_Elements_Element_Microsoft_Xna_Framework_Graphics_SpriteBatch_float)'></a>
## Tile.DrawUi(Element, SpriteBatch, float) Method
Draws this tile on the given ui element, in ui space  
```csharp
public void DrawUi(MLEM.Ui.Elements.Element e, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, float drawScale=0.4f);
```
#### Parameters
<a name='TinyLife_World_Tile_DrawUi(MLEM_Ui_Elements_Element_Microsoft_Xna_Framework_Graphics_SpriteBatch_float)_e'></a>
`e` [MLEM.Ui.Elements.Element](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Element 'MLEM.Ui.Elements.Element')  
The element to draw on
  
<a name='TinyLife_World_Tile_DrawUi(MLEM_Ui_Elements_Element_Microsoft_Xna_Framework_Graphics_SpriteBatch_float)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing
  
<a name='TinyLife_World_Tile_DrawUi(MLEM_Ui_Elements_Element_Microsoft_Xna_Framework_Graphics_SpriteBatch_float)_drawScale'></a>
`drawScale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale to draw the tile with. Defaults to 0.4.
  
  
<a name='TinyLife_World_Tile_GetPrice()'></a>
## Tile.GetPrice() Method
Returns the price that this object can be bought or sold for.  
Note that, like in the case of the [Painting](Painting 'TinyLife.Objects.Painting'), the returned price isn't necessarily the full price that the object can be sold for. Instead, the price returned here should be the price that this object has when bought or sold from the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool') or similar.  
```csharp
public float GetPrice();
```
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The object's price

Implements [GetPrice()](IPricedObject#TinyLife_World_IPricedObject_GetPrice() 'TinyLife.World.IPricedObject.GetPrice()')  
  
<a name='TinyLife_World_Tile_Register(string_int_MLEM_Textures_TextureRegion_TinyLife_Utilities_ColorScheme___float_bool_bool_MLEM_Textures_TextureRegion_System_Func_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion_)'></a>
## Tile.Register(string, int, TextureRegion, ColorScheme[], float, bool, bool, TextureRegion, Func&lt;Direction2,TextureRegion&gt;) Method
Registers a new tile with the given settings  
```csharp
public static void Register(string name, int price, MLEM.Textures.TextureRegion textureRegion, TinyLife.Utilities.ColorScheme[] colors, float pathCostModifier=1f, bool canBuy=true, bool natural=false, MLEM.Textures.TextureRegion icon=null, System.Func<MLEM.Misc.Direction2,MLEM.Textures.TextureRegion> variations=null);
```
#### Parameters
<a name='TinyLife_World_Tile_Register(string_int_MLEM_Textures_TextureRegion_TinyLife_Utilities_ColorScheme___float_bool_bool_MLEM_Textures_TextureRegion_System_Func_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion_)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name that the tile should have
  
<a name='TinyLife_World_Tile_Register(string_int_MLEM_Textures_TextureRegion_TinyLife_Utilities_ColorScheme___float_bool_bool_MLEM_Textures_TextureRegion_System_Func_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion_)_price'></a>
`price` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The tile's price
  
<a name='TinyLife_World_Tile_Register(string_int_MLEM_Textures_TextureRegion_TinyLife_Utilities_ColorScheme___float_bool_bool_MLEM_Textures_TextureRegion_System_Func_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion_)_textureRegion'></a>
`textureRegion` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The texture region that this tile should use for rendering
  
<a name='TinyLife_World_Tile_Register(string_int_MLEM_Textures_TextureRegion_TinyLife_Utilities_ColorScheme___float_bool_bool_MLEM_Textures_TextureRegion_System_Func_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion_)_colors'></a>
`colors` [ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The color scheme that this tile should have
  
<a name='TinyLife_World_Tile_Register(string_int_MLEM_Textures_TextureRegion_TinyLife_Utilities_ColorScheme___float_bool_bool_MLEM_Textures_TextureRegion_System_Func_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion_)_pathCostModifier'></a>
`pathCostModifier` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The path cost modifier, >= 1, that this tile should have
  
<a name='TinyLife_World_Tile_Register(string_int_MLEM_Textures_TextureRegion_TinyLife_Utilities_ColorScheme___float_bool_bool_MLEM_Textures_TextureRegion_System_Func_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion_)_canBuy'></a>
`canBuy` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the tile can be bought in the tile tool
  
<a name='TinyLife_World_Tile_Register(string_int_MLEM_Textures_TextureRegion_TinyLife_Utilities_ColorScheme___float_bool_bool_MLEM_Textures_TextureRegion_System_Func_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion_)_natural'></a>
`natural` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the tile is considered natural ground
  
<a name='TinyLife_World_Tile_Register(string_int_MLEM_Textures_TextureRegion_TinyLife_Utilities_ColorScheme___float_bool_bool_MLEM_Textures_TextureRegion_System_Func_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion_)_icon'></a>
`icon` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The build mode category icon of this object
  
<a name='TinyLife_World_Tile_Register(string_int_MLEM_Textures_TextureRegion_TinyLife_Utilities_ColorScheme___float_bool_bool_MLEM_Textures_TextureRegion_System_Func_MLEM_Misc_Direction2_MLEM_Textures_TextureRegion_)_variations'></a>
`variations` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
An optional set of variation textures that should be used based on the given camera rotation
  
  
