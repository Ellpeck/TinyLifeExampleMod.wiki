#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## RoofType Class
A roof type stores settings and configurations for [Roof](Roof 'TinyLife.World.Roof') instances.  
To register a new roof type, use [Register(RoofType)](RoofType#TinyLife_World_RoofType_Register(TinyLife_World_RoofType) 'TinyLife.World.RoofType.Register(TinyLife.World.RoofType)').  
```csharp
public class RoofType
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; RoofType  
### Constructors
<a name='TinyLife_World_RoofType_RoofType(string_int_TinyLife_Utilities_ColorScheme_TinyLife_World_RoofStyle_MLEM_Textures_TextureRegion_MLEM_Textures_TextureRegion)'></a>
## RoofType.RoofType(string, int, ColorScheme, RoofStyle, TextureRegion, TextureRegion) Constructor
Creates a new roof type with the given settings  
```csharp
public RoofType(string name, int price, TinyLife.Utilities.ColorScheme colors, TinyLife.World.RoofStyle style, MLEM.Textures.TextureRegion texture, MLEM.Textures.TextureRegion icon=null);
```
#### Parameters
<a name='TinyLife_World_RoofType_RoofType(string_int_TinyLife_Utilities_ColorScheme_TinyLife_World_RoofStyle_MLEM_Textures_TextureRegion_MLEM_Textures_TextureRegion)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name that this roof type should have
  
<a name='TinyLife_World_RoofType_RoofType(string_int_TinyLife_Utilities_ColorScheme_TinyLife_World_RoofStyle_MLEM_Textures_TextureRegion_MLEM_Textures_TextureRegion)_price'></a>
`price` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The price for a 1x1 area of this roof type
  
<a name='TinyLife_World_RoofType_RoofType(string_int_TinyLife_Utilities_ColorScheme_TinyLife_World_RoofStyle_MLEM_Textures_TextureRegion_MLEM_Textures_TextureRegion)_colors'></a>
`colors` [ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme')  
The color scheme that this roof type can have
  
<a name='TinyLife_World_RoofType_RoofType(string_int_TinyLife_Utilities_ColorScheme_TinyLife_World_RoofStyle_MLEM_Textures_TextureRegion_MLEM_Textures_TextureRegion)_style'></a>
`style` [RoofStyle](RoofStyle 'TinyLife.World.RoofStyle')  
The [RoofStyle](RoofStyle 'TinyLife.World.RoofStyle') that this roof has
  
<a name='TinyLife_World_RoofType_RoofType(string_int_TinyLife_Utilities_ColorScheme_TinyLife_World_RoofStyle_MLEM_Textures_TextureRegion_MLEM_Textures_TextureRegion)_texture'></a>
`texture` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The texture that this roof should be drawn with
  
<a name='TinyLife_World_RoofType_RoofType(string_int_TinyLife_Utilities_ColorScheme_TinyLife_World_RoofStyle_MLEM_Textures_TextureRegion_MLEM_Textures_TextureRegion)_icon'></a>
`icon` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The icon that this roof should have in build mode
  
  
### Fields
<a name='TinyLife_World_RoofType_Colors'></a>
## RoofType.Colors Field
The color scheme that this roof type can have  
```csharp
public readonly ColorScheme Colors;
```
#### Field Value
[ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme')
  
<a name='TinyLife_World_RoofType_Icon'></a>
## RoofType.Icon Field
The build mode icon for this object, which represents the category / theme / mod that it comes from.  
If this value is nonnull, the icon will be displayed in the corner of the build mode button for this object.  
```csharp
public readonly TextureRegion Icon;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')
  
<a name='TinyLife_World_RoofType_Name'></a>
## RoofType.Name Field
The name of this roof type, which is used to store it to disk  
```csharp
public readonly string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_World_RoofType_Price'></a>
## RoofType.Price Field
The price of a 1x1 rectangle of this roof type  
```csharp
public readonly int Price;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_World_RoofType_Style'></a>
## RoofType.Style Field
The [RoofStyle](RoofStyle 'TinyLife.World.RoofStyle') that this roof has.  
If [Draw(GameTime, SpriteBatch, Map, Rectangle, Direction2, int, Wallpaper, float)](RoofType#TinyLife_World_RoofType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float) 'TinyLife.World.RoofType.Draw(Microsoft.Xna.Framework.GameTime, Microsoft.Xna.Framework.Graphics.SpriteBatch, TinyLife.World.Map, Microsoft.Xna.Framework.Rectangle, MLEM.Misc.Direction2, int, TinyLife.World.Wallpaper, float)') has completely custom behavior, the roof style is ignored, but can be set to [Custom](RoofStyle#TinyLife_World_RoofStyle_Custom 'TinyLife.World.RoofStyle.Custom') to signal this behavior to other mods.  
```csharp
public readonly RoofStyle Style;
```
#### Field Value
[RoofStyle](RoofStyle 'TinyLife.World.RoofStyle')
  
<a name='TinyLife_World_RoofType_Texture'></a>
## RoofType.Texture Field
The texture that this roof type has.  
For [Gable](RoofStyle#TinyLife_World_RoofStyle_Gable 'TinyLife.World.RoofStyle.Gable') roofs, this should be the leftmost texture of the texture set.   
```csharp
public readonly TextureRegion Texture;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')
  
<a name='TinyLife_World_RoofType_Types'></a>
## RoofType.Types Field
A registry of all of the [RoofType](RoofType 'TinyLife.World.RoofType') instances that are currently registered  
```csharp
public static readonly IDictionary<string,RoofType> Types;
```
#### Field Value
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[RoofType](RoofType 'TinyLife.World.RoofType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')
  
### Methods
<a name='TinyLife_World_RoofType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float)'></a>
## RoofType.Draw(GameTime, SpriteBatch, Map, Rectangle, Direction2, int, Wallpaper, float) Method
Draws the given [Roof](Roof 'TinyLife.World.Roof') in world space  
```csharp
public virtual void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, TinyLife.World.Map map, Microsoft.Xna.Framework.Rectangle area, MLEM.Misc.Direction2 rotation, int colorIndex, TinyLife.World.Wallpaper wallpaper, float depthOffset=0f);
```
#### Parameters
<a name='TinyLife_World_RoofType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's current time
  
<a name='TinyLife_World_RoofType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing
  
<a name='TinyLife_World_RoofType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to draw on
  
<a name='TinyLife_World_RoofType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float)_area'></a>
`area` [Microsoft.Xna.Framework.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Rectangle 'Microsoft.Xna.Framework.Rectangle')  
The area the roof covers
  
<a name='TinyLife_World_RoofType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The roof's rotation
  
<a name='TinyLife_World_RoofType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float)_colorIndex'></a>
`colorIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The color index in [TinyLife.Utilities.ColorScheme.WarmDark](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Utilities.ColorScheme.WarmDark 'TinyLife.Utilities.ColorScheme.WarmDark')
  
<a name='TinyLife_World_RoofType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float)_wallpaper'></a>
`wallpaper` [Wallpaper](Wallpaper 'TinyLife.World.Wallpaper')  
The wallpaper applied to the roof
  
<a name='TinyLife_World_RoofType_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float)_depthOffset'></a>
`depthOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The value that should be added to the depth of this roof
  
  
<a name='TinyLife_World_RoofType_DrawUi(Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Ui_Elements_Element_int_float)'></a>
## RoofType.DrawUi(SpriteBatch, Element, int, float) Method
Draws a [Roof](Roof 'TinyLife.World.Roof') in ui space, only drawing a 1x1 area of it  
```csharp
public virtual void DrawUi(Microsoft.Xna.Framework.Graphics.SpriteBatch batch, MLEM.Ui.Elements.Element element, int colorIndex, float drawScale);
```
#### Parameters
<a name='TinyLife_World_RoofType_DrawUi(Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Ui_Elements_Element_int_float)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing
  
<a name='TinyLife_World_RoofType_DrawUi(Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Ui_Elements_Element_int_float)_element'></a>
`element` [MLEM.Ui.Elements.Element](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Element 'MLEM.Ui.Elements.Element')  
The element to draw the roof on
  
<a name='TinyLife_World_RoofType_DrawUi(Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Ui_Elements_Element_int_float)_colorIndex'></a>
`colorIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The color index in [TinyLife.Utilities.ColorScheme.WarmDark](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Utilities.ColorScheme.WarmDark 'TinyLife.Utilities.ColorScheme.WarmDark')
  
<a name='TinyLife_World_RoofType_DrawUi(Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Ui_Elements_Element_int_float)_drawScale'></a>
`drawScale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale to draw the roof with
  
  
<a name='TinyLife_World_RoofType_GetPrice(Microsoft_Xna_Framework_Rectangle)'></a>
## RoofType.GetPrice(Rectangle) Method
Returns the price of this roof type for the given area.  
This returns [Price](RoofType#TinyLife_World_RoofType_Price 'TinyLife.World.RoofType.Price'), multiplied by the area's size.  
```csharp
public virtual int GetPrice(Microsoft.Xna.Framework.Rectangle area);
```
#### Parameters
<a name='TinyLife_World_RoofType_GetPrice(Microsoft_Xna_Framework_Rectangle)_area'></a>
`area` [Microsoft.Xna.Framework.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Rectangle 'Microsoft.Xna.Framework.Rectangle')  
The area of roofing to get the price for
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The price of the area
  
<a name='TinyLife_World_RoofType_Register(TinyLife_World_RoofType)'></a>
## RoofType.Register(RoofType) Method
Registers a new roof type with the given settings into the [Types](RoofType#TinyLife_World_RoofType_Types 'TinyLife.World.RoofType.Types') registry  
```csharp
public static TinyLife.World.RoofType Register(TinyLife.World.RoofType type);
```
#### Parameters
<a name='TinyLife_World_RoofType_Register(TinyLife_World_RoofType)_type'></a>
`type` [RoofType](RoofType 'TinyLife.World.RoofType')  
The roof type to register
  
#### Returns
[RoofType](RoofType 'TinyLife.World.RoofType')  
The roof type passed, for chaining
  
