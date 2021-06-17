#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## ExportedLot Class
An exported lot is all of the relevant data of a [Lot](Lot 'TinyLife.World.Lot') that should be exported to a file when clicking the "Export" button in the build menu.  
To create an exported lot from a lot, use [Export()](Lot#TinyLife_World_Lot_Export() 'TinyLife.World.Lot.Export()').  
```csharp
public class ExportedLot :
TinyLife.World.IPricedObject
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ExportedLot  

Implements [IPricedObject](IPricedObject 'TinyLife.World.IPricedObject')  
### Fields
<a name='TinyLife_World_ExportedLot_Area'></a>
## ExportedLot.Area Field
The area that this lot covers in the world  
```csharp
public Rectangle Area;
```
#### Field Value
[Microsoft.Xna.Framework.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Rectangle 'Microsoft.Xna.Framework.Rectangle')
  
<a name='TinyLife_World_ExportedLot_Furniture'></a>
## ExportedLot.Furniture Field
The [Furniture](ExportedLot#TinyLife_World_ExportedLot_Furniture 'TinyLife.World.ExportedLot.Furniture') that is present on this lot  
```csharp
public List<Furniture> Furniture;
```
#### Field Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Furniture](Furniture 'TinyLife.Objects.Furniture')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='TinyLife_World_ExportedLot_Roofs'></a>
## ExportedLot.Roofs Field
The roofs that are present on this lot  
```csharp
public List<Roof> Roofs;
```
#### Field Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Roof](Roof 'TinyLife.World.Roof')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
<a name='TinyLife_World_ExportedLot_Tiles'></a>
## ExportedLot.Tiles Field
The ground tiles of this lot  
```csharp
public Tile[,] Tiles;
```
#### Field Value
[Tile](Tile 'TinyLife.World.Tile')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_World_ExportedLot_Type'></a>
## ExportedLot.Type Field
This lot's [LotType](LotType 'TinyLife.World.LotType')
```csharp
public LotType Type;
```
#### Field Value
[LotType](LotType 'TinyLife.World.LotType')
  
<a name='TinyLife_World_ExportedLot_Walls'></a>
## ExportedLot.Walls Field
The walls that are present on this lot  
```csharp
public List<Wall> Walls;
```
#### Field Value
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[Wall](Wall 'TinyLife.World.Wall')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')
  
### Methods
<a name='TinyLife_World_ExportedLot_GetCoveredArea(TinyLife_World_Map)'></a>
## ExportedLot.GetCoveredArea(Map) Method
Returns a [MLEM.Misc.RectangleF](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.RectangleF 'MLEM.Misc.RectangleF') that represents the area that this lot actually covers.  
The area covered by this lot is always bounded by its [Area](ExportedLot#TinyLife_World_ExportedLot_Area 'TinyLife.World.ExportedLot.Area'), but will be smaller if there are fewer objects on the lot.  
```csharp
public MLEM.Misc.RectangleF GetCoveredArea(TinyLife.World.Map map);
```
#### Parameters
<a name='TinyLife_World_ExportedLot_GetCoveredArea(TinyLife_World_Map)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
  
#### Returns
[MLEM.Misc.RectangleF](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.RectangleF 'MLEM.Misc.RectangleF')  
The area that this lot covers
  
<a name='TinyLife_World_ExportedLot_GetPrice()'></a>
## ExportedLot.GetPrice() Method
Returns the price that this object can be bought or sold for.  
Note that, like in the case of the [Painting](Painting 'TinyLife.Objects.Painting'), the returned price isn't necessarily the full price that the object can be sold for. Instead, the price returned here should be the price that this object has when bought or sold from the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool') or similar.  
```csharp
public float GetPrice();
```
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The object's price

Implements [GetPrice()](IPricedObject#TinyLife_World_IPricedObject_GetPrice() 'TinyLife.World.IPricedObject.GetPrice()')  
  
