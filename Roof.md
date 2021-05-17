#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## Roof Class
A roof is an object on a [Map](Map 'TinyLife.World.Map') that is on a higher level and cannot be interacted with by people  
```csharp
public class Roof :
TinyLife.World.IPricedObject
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Roof  

Implements [IPricedObject](IPricedObject 'TinyLife.World.IPricedObject')  
### Constructors
<a name='TinyLife_World_Roof_Roof(TinyLife_World_RoofType_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int)'></a>
## Roof.Roof(RoofType, Rectangle, Direction2, int) Constructor
Creates a new roof with the given settings  
```csharp
public Roof(TinyLife.World.RoofType type, Microsoft.Xna.Framework.Rectangle area, MLEM.Misc.Direction2 rotation, int color);
```
#### Parameters
<a name='TinyLife_World_Roof_Roof(TinyLife_World_RoofType_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int)_type'></a>
`type` [RoofType](RoofType 'TinyLife.World.RoofType')  
The type of the roof
  
<a name='TinyLife_World_Roof_Roof(TinyLife_World_RoofType_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int)_area'></a>
`area` [Microsoft.Xna.Framework.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Rectangle 'Microsoft.Xna.Framework.Rectangle')  
The area that this roof covers
  
<a name='TinyLife_World_Roof_Roof(TinyLife_World_RoofType_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
This roof's rotation
  
<a name='TinyLife_World_Roof_Roof(TinyLife_World_RoofType_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int)_color'></a>
`color` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The color that this roof's wallpaper should have
  
  
### Fields
<a name='TinyLife_World_Roof_Color'></a>
## Roof.Color Field
The color index in in [TinyLife.Utilities.ColorScheme.WarmDark](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Utilities.ColorScheme.WarmDark 'TinyLife.Utilities.ColorScheme.WarmDark') that this roof uses for its top  
```csharp
public readonly int Color;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_World_Roof_Type'></a>
## Roof.Type Field
The [RoofType](RoofType 'TinyLife.World.RoofType') that this roof has  
```csharp
public readonly RoofType Type;
```
#### Field Value
[RoofType](RoofType 'TinyLife.World.RoofType')
  
<a name='TinyLife_World_Roof_Wallpaper'></a>
## Roof.Wallpaper Field
The [Wallpaper](Roof#TinyLife_World_Roof_Wallpaper 'TinyLife.World.Roof.Wallpaper') that is applied to this roof.  
This defaults to the Default wallpaper.  
```csharp
public Wallpaper Wallpaper;
```
#### Field Value
[Wallpaper](Wallpaper 'TinyLife.World.Wallpaper')
  
### Properties
<a name='TinyLife_World_Roof_Area'></a>
## Roof.Area Property
The area that this roof covers  
```csharp
public Microsoft.Xna.Framework.Rectangle Area { get; set; }
```
#### Property Value
[Microsoft.Xna.Framework.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Rectangle 'Microsoft.Xna.Framework.Rectangle')
  
<a name='TinyLife_World_Roof_Rotation'></a>
## Roof.Rotation Property
The rotation that this roof has.  
This is only relevant for roofs that don't have the [Flat](RoofType#TinyLife_World_RoofType_Flat 'TinyLife.World.RoofType.Flat') type.  
```csharp
public MLEM.Misc.Direction2 Rotation { get; set; }
```
#### Property Value
[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')
  
### Methods
<a name='TinyLife_World_Roof_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_RoofType_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float)'></a>
## Roof.Draw(GameTime, SpriteBatch, Map, RoofType, Rectangle, Direction2, int, Wallpaper, float) Method
Draws the given [Roof](Roof 'TinyLife.World.Roof') in world space  
```csharp
public static void Draw(Microsoft.Xna.Framework.GameTime time, Microsoft.Xna.Framework.Graphics.SpriteBatch batch, TinyLife.World.Map map, TinyLife.World.RoofType type, Microsoft.Xna.Framework.Rectangle area, MLEM.Misc.Direction2 rotation, int colorIndex, TinyLife.World.Wallpaper wallpaper, float depthOffset=0f);
```
#### Parameters
<a name='TinyLife_World_Roof_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_RoofType_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float)_time'></a>
`time` [Microsoft.Xna.Framework.GameTime](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime 'Microsoft.Xna.Framework.GameTime')  
The game's current time
  
<a name='TinyLife_World_Roof_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_RoofType_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing
  
<a name='TinyLife_World_Roof_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_RoofType_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map to draw on
  
<a name='TinyLife_World_Roof_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_RoofType_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float)_type'></a>
`type` [RoofType](RoofType 'TinyLife.World.RoofType')  
The type of roof to draw
  
<a name='TinyLife_World_Roof_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_RoofType_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float)_area'></a>
`area` [Microsoft.Xna.Framework.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Rectangle 'Microsoft.Xna.Framework.Rectangle')  
The area the roof covers
  
<a name='TinyLife_World_Roof_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_RoofType_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float)_rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The roof's rotation
  
<a name='TinyLife_World_Roof_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_RoofType_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float)_colorIndex'></a>
`colorIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The color index in [TinyLife.Utilities.ColorScheme.WarmDark](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Utilities.ColorScheme.WarmDark 'TinyLife.Utilities.ColorScheme.WarmDark')
  
<a name='TinyLife_World_Roof_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_RoofType_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float)_wallpaper'></a>
`wallpaper` [Wallpaper](Wallpaper 'TinyLife.World.Wallpaper')  
The wallpaper applied to the roof
  
<a name='TinyLife_World_Roof_Draw(Microsoft_Xna_Framework_GameTime_Microsoft_Xna_Framework_Graphics_SpriteBatch_TinyLife_World_Map_TinyLife_World_RoofType_Microsoft_Xna_Framework_Rectangle_MLEM_Misc_Direction2_int_TinyLife_World_Wallpaper_float)_depthOffset'></a>
`depthOffset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The value that should be added to the depth of this roof
  
  
<a name='TinyLife_World_Roof_DrawUi(Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Ui_Elements_Element_TinyLife_World_RoofType_int_float)'></a>
## Roof.DrawUi(SpriteBatch, Element, RoofType, int, float) Method
Draws a [Roof](Roof 'TinyLife.World.Roof') in ui space, only drawing a 1x1 area of it  
```csharp
public static void DrawUi(Microsoft.Xna.Framework.Graphics.SpriteBatch batch, MLEM.Ui.Elements.Element element, TinyLife.World.RoofType type, int colorIndex, float drawScale);
```
#### Parameters
<a name='TinyLife_World_Roof_DrawUi(Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Ui_Elements_Element_TinyLife_World_RoofType_int_float)_batch'></a>
`batch` [Microsoft.Xna.Framework.Graphics.SpriteBatch](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch 'Microsoft.Xna.Framework.Graphics.SpriteBatch')  
The sprite batch to use for drawing
  
<a name='TinyLife_World_Roof_DrawUi(Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Ui_Elements_Element_TinyLife_World_RoofType_int_float)_element'></a>
`element` [MLEM.Ui.Elements.Element](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Ui.Elements.Element 'MLEM.Ui.Elements.Element')  
The element to draw the roof on
  
<a name='TinyLife_World_Roof_DrawUi(Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Ui_Elements_Element_TinyLife_World_RoofType_int_float)_type'></a>
`type` [RoofType](RoofType 'TinyLife.World.RoofType')  
The type of roof to draw
  
<a name='TinyLife_World_Roof_DrawUi(Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Ui_Elements_Element_TinyLife_World_RoofType_int_float)_colorIndex'></a>
`colorIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The color index in [TinyLife.Utilities.ColorScheme.WarmDark](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Utilities.ColorScheme.WarmDark 'TinyLife.Utilities.ColorScheme.WarmDark')
  
<a name='TinyLife_World_Roof_DrawUi(Microsoft_Xna_Framework_Graphics_SpriteBatch_MLEM_Ui_Elements_Element_TinyLife_World_RoofType_int_float)_drawScale'></a>
`drawScale` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The scale to draw the roof with
  
  
<a name='TinyLife_World_Roof_GenerateRoof(TinyLife_World_Room)'></a>
## Roof.GenerateRoof(Room) Method
Generates the roofing for the given [Room](Room 'TinyLife.World.Room') and adds it to the map.  
The generated roofing is split into as few separate parts as possible by ordering the tiles the room covers.  
```csharp
public static void GenerateRoof(TinyLife.World.Room room);
```
#### Parameters
<a name='TinyLife_World_Roof_GenerateRoof(TinyLife_World_Room)_room'></a>
`room` [Room](Room 'TinyLife.World.Room')  
The room to add roofing to
  
  
<a name='TinyLife_World_Roof_GetPrice()'></a>
## Roof.GetPrice() Method
Returns the price that this object can be bought or sold for.  
Note that, like in the case of the [Painting](Painting 'TinyLife.Objects.Painting'), the returned price isn't necessarily the full price that the object can be sold for. Instead, the price returned here should be the price that this object has when bought or sold from the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool') or similar.  
```csharp
public float GetPrice();
```
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The object's price

Implements [GetPrice()](IPricedObject#TinyLife_World_IPricedObject_GetPrice() 'TinyLife.World.IPricedObject.GetPrice()')  
  
<a name='TinyLife_World_Roof_GetPriceByType(TinyLife_World_RoofType)'></a>
## Roof.GetPriceByType(RoofType) Method
Returns the price of the given [RoofType](RoofType 'TinyLife.World.RoofType')
```csharp
public static int GetPriceByType(TinyLife.World.RoofType type);
```
#### Parameters
<a name='TinyLife_World_Roof_GetPriceByType(TinyLife_World_RoofType)_type'></a>
`type` [RoofType](RoofType 'TinyLife.World.RoofType')  
The type of roof to query
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The price for the roof type
  
