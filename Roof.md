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
This is only relevant for roofs that don't have the [Flat](RoofStyle#TinyLife_World_RoofStyle_Flat 'TinyLife.World.RoofStyle.Flat') style.  
```csharp
public MLEM.Misc.Direction2 Rotation { get; set; }
```
#### Property Value
[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')
  
### Methods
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
  
<a name='TinyLife_World_Roof_Validate()'></a>
## Roof.Validate() Method
Validates this roof instance, which is automatically done in [Validate(Action&lt;string&gt;)](Map#TinyLife_World_Map_Validate(System_Action_string_) 'TinyLife.World.Map.Validate(System.Action&lt;string&gt;)') when the map is loaded from disk  
```csharp
public bool Validate();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this roof is still valid
  
