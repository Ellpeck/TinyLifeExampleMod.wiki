#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## OpeningType Class
An opening is some sort of extrusion in a [Wall](Wall 'TinyLife.World.Wall'), like a window or a door.  
An opening type stores data that can be used to construct a [Opening](Opening 'TinyLife.World.Opening') instance.  
```csharp
public class OpeningType
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; OpeningType  
### Constructors
<a name='TinyLife_World_OpeningType_OpeningType(string_MLEM_Textures_TextureRegion_TinyLife_World_WallMode_int_System_Func_TinyLife_World_OpeningType_int_TinyLife_World_Wall_TinyLife_World_Opening__TinyLife_Utilities_ColorScheme_MLEM_Textures_TextureRegion)'></a>
## OpeningType.OpeningType(string, TextureRegion, WallMode, int, Func&lt;OpeningType,int,Wall,Opening&gt;, ColorScheme, TextureRegion) Constructor
Creates a new opening type with the given settings  
```csharp
public OpeningType(string name, MLEM.Textures.TextureRegion textureRegion, TinyLife.World.WallMode wallMode, int price, System.Func<TinyLife.World.OpeningType,int,TinyLife.World.Wall,TinyLife.World.Opening> construct, TinyLife.Utilities.ColorScheme colorScheme, MLEM.Textures.TextureRegion icon=null);
```
#### Parameters
<a name='TinyLife_World_OpeningType_OpeningType(string_MLEM_Textures_TextureRegion_TinyLife_World_WallMode_int_System_Func_TinyLife_World_OpeningType_int_TinyLife_World_Wall_TinyLife_World_Opening__TinyLife_Utilities_ColorScheme_MLEM_Textures_TextureRegion)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name
  
<a name='TinyLife_World_OpeningType_OpeningType(string_MLEM_Textures_TextureRegion_TinyLife_World_WallMode_int_System_Func_TinyLife_World_OpeningType_int_TinyLife_World_Wall_TinyLife_World_Opening__TinyLife_Utilities_ColorScheme_MLEM_Textures_TextureRegion)_textureRegion'></a>
`textureRegion` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The texture to use for rendering
  
<a name='TinyLife_World_OpeningType_OpeningType(string_MLEM_Textures_TextureRegion_TinyLife_World_WallMode_int_System_Func_TinyLife_World_OpeningType_int_TinyLife_World_Wall_TinyLife_World_Opening__TinyLife_Utilities_ColorScheme_MLEM_Textures_TextureRegion)_wallMode'></a>
`wallMode` [WallMode](WallMode 'TinyLife.World.WallMode')  
The wall mode
  
<a name='TinyLife_World_OpeningType_OpeningType(string_MLEM_Textures_TextureRegion_TinyLife_World_WallMode_int_System_Func_TinyLife_World_OpeningType_int_TinyLife_World_Wall_TinyLife_World_Opening__TinyLife_Utilities_ColorScheme_MLEM_Textures_TextureRegion)_price'></a>
`price` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The price
  
<a name='TinyLife_World_OpeningType_OpeningType(string_MLEM_Textures_TextureRegion_TinyLife_World_WallMode_int_System_Func_TinyLife_World_OpeningType_int_TinyLife_World_Wall_TinyLife_World_Opening__TinyLife_Utilities_ColorScheme_MLEM_Textures_TextureRegion)_construct'></a>
`construct` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[OpeningType](OpeningType 'TinyLife.World.OpeningType')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[Wall](Wall 'TinyLife.World.Wall')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[Opening](Opening 'TinyLife.World.Opening')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')  
The function that is used for constructing an [Opening](Opening 'TinyLife.World.Opening') from this opening type
  
<a name='TinyLife_World_OpeningType_OpeningType(string_MLEM_Textures_TextureRegion_TinyLife_World_WallMode_int_System_Func_TinyLife_World_OpeningType_int_TinyLife_World_Wall_TinyLife_World_Opening__TinyLife_Utilities_ColorScheme_MLEM_Textures_TextureRegion)_colorScheme'></a>
`colorScheme` [ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme')  
The color scheme for this opening
  
<a name='TinyLife_World_OpeningType_OpeningType(string_MLEM_Textures_TextureRegion_TinyLife_World_WallMode_int_System_Func_TinyLife_World_OpeningType_int_TinyLife_World_Wall_TinyLife_World_Opening__TinyLife_Utilities_ColorScheme_MLEM_Textures_TextureRegion)_icon'></a>
`icon` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The build mode category icon of this object
  
  
### Fields
<a name='TinyLife_World_OpeningType_ColorScheme'></a>
## OpeningType.ColorScheme Field
The color scheme that opening instances can have when created from this type  
```csharp
public readonly ColorScheme ColorScheme;
```
#### Field Value
[ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme')
  
<a name='TinyLife_World_OpeningType_Icon'></a>
## OpeningType.Icon Field
The build mode icon for this object, which represents the category / theme / mod that it comes from.  
If this value is nonnull, the icon will be displayed in the corner of the build mode button for this object.  
```csharp
public readonly TextureRegion Icon;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')
  
<a name='TinyLife_World_OpeningType_Name'></a>
## OpeningType.Name Field
The name of this opening type  
```csharp
public readonly string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_World_OpeningType_Price'></a>
## OpeningType.Price Field
The price of this opening  
```csharp
public readonly int Price;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_World_OpeningType_Types'></a>
## OpeningType.Types Field
A registry for all [OpeningType](OpeningType 'TinyLife.World.OpeningType') instances from the game and mods.  
Use [Register(OpeningType)](OpeningType#TinyLife_World_OpeningType_Register(TinyLife_World_OpeningType) 'TinyLife.World.OpeningType.Register(TinyLife.World.OpeningType)') to register custom opening types.  
```csharp
public static readonly IDictionary<string,OpeningType> Types;
```
#### Field Value
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[OpeningType](OpeningType 'TinyLife.World.OpeningType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')
  
<a name='TinyLife_World_OpeningType_WallMode'></a>
## OpeningType.WallMode Field
The [WallMode](OpeningType#TinyLife_World_OpeningType_WallMode 'TinyLife.World.OpeningType.WallMode') that [Wall](Wall 'TinyLife.World.Wall') instances with this opening in it should use for rendering  
```csharp
public readonly WallMode WallMode;
```
#### Field Value
[WallMode](WallMode 'TinyLife.World.WallMode')
  
### Methods
<a name='TinyLife_World_OpeningType_Construct(int_TinyLife_World_Wall)'></a>
## OpeningType.Construct(int, Wall) Method
Constructs a new [Opening](Opening 'TinyLife.World.Opening') instance from this opening type  
```csharp
public TinyLife.World.Opening Construct(int color, TinyLife.World.Wall wall);
```
#### Parameters
<a name='TinyLife_World_OpeningType_Construct(int_TinyLife_World_Wall)_color'></a>
`color` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The color index to use
  
<a name='TinyLife_World_OpeningType_Construct(int_TinyLife_World_Wall)_wall'></a>
`wall` [Wall](Wall 'TinyLife.World.Wall')  
The wall that this opening will be slotted into
  
#### Returns
[Opening](Opening 'TinyLife.World.Opening')  
A new opening instance based on this type
  
<a name='TinyLife_World_OpeningType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_bool_float_float_int_System_Nullable_Microsoft_Xna_Framework_Color__Microsoft_Xna_Framework_Point)'></a>
## OpeningType.Draw(GameTime, SpriteBatch, Vector2, bool, float, float, int, Nullable&lt;Color&gt;, Point) Method
Draws this opening in a wall  
```csharp
public void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.Vector2 drawPos, bool vertical, float scale, float depth, int color, System.Nullable<Microsoft.Xna.Framework.Color> overrideColor, Microsoft.Xna.Framework.Point textureOffset=default(Microsoft.Xna.Framework.Point));
```
#### Parameters
<a name='TinyLife_World_OpeningType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_bool_float_float_int_System_Nullable_Microsoft_Xna_Framework_Color__Microsoft_Xna_Framework_Point)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's time
  
<a name='TinyLife_World_OpeningType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_bool_float_float_int_System_Nullable_Microsoft_Xna_Framework_Color__Microsoft_Xna_Framework_Point)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to render with
  
<a name='TinyLife_World_OpeningType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_bool_float_float_int_System_Nullable_Microsoft_Xna_Framework_Color__Microsoft_Xna_Framework_Point)_drawPos'></a>
`drawPos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position, in screen space, to draw at
  
<a name='TinyLife_World_OpeningType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_bool_float_float_int_System_Nullable_Microsoft_Xna_Framework_Color__Microsoft_Xna_Framework_Point)_vertical'></a>
`vertical` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the underlying wall is vertical
  
<a name='TinyLife_World_OpeningType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_bool_float_float_int_System_Nullable_Microsoft_Xna_Framework_Color__Microsoft_Xna_Framework_Point)_scale'></a>
`scale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale to render with
  
<a name='TinyLife_World_OpeningType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_bool_float_float_int_System_Nullable_Microsoft_Xna_Framework_Color__Microsoft_Xna_Framework_Point)_depth'></a>
`depth` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The depth to use for rendering
  
<a name='TinyLife_World_OpeningType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_bool_float_float_int_System_Nullable_Microsoft_Xna_Framework_Color__Microsoft_Xna_Framework_Point)_color'></a>
`color` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The color index that should be used for rendering
  
<a name='TinyLife_World_OpeningType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_bool_float_float_int_System_Nullable_Microsoft_Xna_Framework_Color__Microsoft_Xna_Framework_Point)_overrideColor'></a>
`overrideColor` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
A color that this object should be rendered with, instead of its default color
  
<a name='TinyLife_World_OpeningType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_Vector2_bool_float_float_int_System_Nullable_Microsoft_Xna_Framework_Color__Microsoft_Xna_Framework_Point)_textureOffset'></a>
`textureOffset` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
An offset that should be applied to the texture region. This value is multiplied with the texture region's size.
  
  
<a name='TinyLife_World_OpeningType_DrawUi(MLEM_Ui_Elements_Element_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_GameTime_int_float)'></a>
## OpeningType.DrawUi(Element, SpriteBatch, GameTime, int, float) Method
Draws this opening in ui space rather than world space  
```csharp
public void DrawUi(MLEM.Ui.Elements.Element e, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, Microsoft.Xna.Framework.GameTime time, int color, float drawScale=0.3f);
```
#### Parameters
<a name='TinyLife_World_OpeningType_DrawUi(MLEM_Ui_Elements_Element_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_GameTime_int_float)_e'></a>
`e` [MLEM.Ui.Elements.Element](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Element 'MLEM.Ui.Elements.Element')  
The ui element to draw this opening onto
  
<a name='TinyLife_World_OpeningType_DrawUi(MLEM_Ui_Elements_Element_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_GameTime_int_float)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing
  
<a name='TinyLife_World_OpeningType_DrawUi(MLEM_Ui_Elements_Element_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_GameTime_int_float)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game time
  
<a name='TinyLife_World_OpeningType_DrawUi(MLEM_Ui_Elements_Element_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_GameTime_int_float)_color'></a>
`color` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The color index to draw with
  
<a name='TinyLife_World_OpeningType_DrawUi(MLEM_Ui_Elements_Element_Microsoft_Xna_Framework_Graphics_SpriteBatch_Microsoft_Xna_Framework_GameTime_int_float)_drawScale'></a>
`drawScale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale to draw with. 0.3 by default.
  
  
<a name='TinyLife_World_OpeningType_Register(TinyLife_World_OpeningType)'></a>
## OpeningType.Register(OpeningType) Method
Registers the given [OpeningType](OpeningType 'TinyLife.World.OpeningType') to the [Types](OpeningType#TinyLife_World_OpeningType_Types 'TinyLife.World.OpeningType.Types') registry  
```csharp
public static void Register(TinyLife.World.OpeningType type);
```
#### Parameters
<a name='TinyLife_World_OpeningType_Register(TinyLife_World_OpeningType)_type'></a>
`type` [OpeningType](OpeningType 'TinyLife.World.OpeningType')  
The type to register
  
  
