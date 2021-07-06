#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## Lot Class
A lot is a designated area in the world (created using the [LotTool](LotTool 'TinyLife.Tools.LotTool')).  
In the way it works, it acts similarly to a small [Map](Map 'TinyLife.World.Map'), allowing the retrieval of various object types only in its designated area.  
A lot has a [LotType](LotType 'TinyLife.World.LotType'), which determines what things can be done on the lot.  
```csharp
public class Lot : MLEM.Misc.GenericDataHolder,
TinyLife.World.IPricedObject
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; Lot  

Implements [IPricedObject](IPricedObject 'TinyLife.World.IPricedObject')  
### Constructors
<a name='TinyLife_World_Lot_Lot(TinyLife_World_Map_Microsoft_Xna_Framework_Rectangle)'></a>
## Lot.Lot(Map, Rectangle) Constructor
Creates a new lot on the given map with the given area  
```csharp
public Lot(TinyLife.World.Map map, Microsoft.Xna.Framework.Rectangle area);
```
#### Parameters
<a name='TinyLife_World_Lot_Lot(TinyLife_World_Map_Microsoft_Xna_Framework_Rectangle)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
The map
  
<a name='TinyLife_World_Lot_Lot(TinyLife_World_Map_Microsoft_Xna_Framework_Rectangle)_area'></a>
`area` [Microsoft.Xna.Framework.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Rectangle 'Microsoft.Xna.Framework.Rectangle')  
The area
  
  
### Fields
<a name='TinyLife_World_Lot_Id'></a>
## Lot.Id Field
The unique id of this lot.  
This is randomly generated when the lot is first added to the world, and then persists across savings to disk.  
```csharp
public readonly Guid Id;
```
#### Field Value
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')
  
<a name='TinyLife_World_Lot_Name'></a>
## Lot.Name Field
The name of this lot, as set by the player in build mode  
```csharp
public string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_World_Lot_Type'></a>
## Lot.Type Field
The [LotType](LotType 'TinyLife.World.LotType') that this lot has.  
This value defaults to the "Residential" lot type.  
```csharp
public LotType Type;
```
#### Field Value
[LotType](LotType 'TinyLife.World.LotType')
  
### Properties
<a name='TinyLife_World_Lot_Area'></a>
## Lot.Area Property
The area in the world that this lot occupies  
```csharp
public Microsoft.Xna.Framework.Rectangle Area { get; set; }
```
#### Property Value
[Microsoft.Xna.Framework.Rectangle](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Rectangle 'Microsoft.Xna.Framework.Rectangle')
  
<a name='TinyLife_World_Lot_Household'></a>
## Lot.Household Property
The household that is currently occupying this [Lot](Lot 'TinyLife.World.Lot').  
This can only be non-null if the [Type](Lot#TinyLife_World_Lot_Type 'TinyLife.World.Lot.Type') has [IsResidential](LotType#TinyLife_World_LotType_IsResidential 'TinyLife.World.LotType.IsResidential') set to true.  
```csharp
public TinyLife.World.Household Household { get; }
```
#### Property Value
[Household](Household 'TinyLife.World.Household')
  
### Methods
<a name='TinyLife_World_Lot_AreRequirementsMet()'></a>
## Lot.AreRequirementsMet() Method
Returns whether this lot [Type](Lot#TinyLife_World_Lot_Type 'TinyLife.World.Lot.Type')'s [RequiredFurniture](LotType#TinyLife_World_LotType_RequiredFurniture 'TinyLife.World.LotType.RequiredFurniture') requirements are currently met  
```csharp
public bool AreRequirementsMet();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the requirements are met, false otherwise
  
<a name='TinyLife_World_Lot_CanImport(TinyLife_World_ExportedLot)'></a>
## Lot.CanImport(ExportedLot) Method
A method that calculates whether the given [ExportedLot](ExportedLot 'TinyLife.World.ExportedLot') can be imported.  
A lot can be imported if the [Household](Lot#TinyLife_World_Lot_Household 'TinyLife.World.Lot.Household') has enough money, and if this lot's [Area](Lot#TinyLife_World_Lot_Area 'TinyLife.World.Lot.Area') is greater than or equal to the exported lot's area.  
```csharp
public bool CanImport(TinyLife.World.ExportedLot import);
```
#### Parameters
<a name='TinyLife_World_Lot_CanImport(TinyLife_World_ExportedLot)_import'></a>
`import` [ExportedLot](ExportedLot 'TinyLife.World.ExportedLot')  
The lot to import
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the lot can be imported, false otherwise
  
<a name='TinyLife_World_Lot_CanMove(MLEM_Misc_Direction2)'></a>
## Lot.CanMove(Direction2) Method
Returns whether or not the entire lot can be moved in the given direction.  
The decision is based on this lot's [GetCoveredArea()](Lot#TinyLife_World_Lot_GetCoveredArea() 'TinyLife.World.Lot.GetCoveredArea()') and its [Area](Lot#TinyLife_World_Lot_Area 'TinyLife.World.Lot.Area').  
```csharp
public bool CanMove(MLEM.Misc.Direction2 direction);
```
#### Parameters
<a name='TinyLife_World_Lot_CanMove(MLEM_Misc_Direction2)_direction'></a>
`direction` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The direction to move the lot in
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the lot can be moved, false otherwise
  
<a name='TinyLife_World_Lot_Export()'></a>
## Lot.Export() Method
Exports this lot's data, including all of its [Furniture](Furniture 'TinyLife.Objects.Furniture'), [Wall](Wall 'TinyLife.World.Wall') and [Roof](Roof 'TinyLife.World.Roof') obejects and its [Tile](Tile 'TinyLife.World.Tile') ground.  
Note that this does not change the lot itself, as it doesn't remove or add anything to it.  
```csharp
public TinyLife.World.ExportedLot Export();
```
#### Returns
[ExportedLot](ExportedLot 'TinyLife.World.ExportedLot')  
An exported version of this lot
  
<a name='TinyLife_World_Lot_GetCoveredArea()'></a>
## Lot.GetCoveredArea() Method
Returns a [MLEM.Misc.RectangleF](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.RectangleF 'MLEM.Misc.RectangleF') that represents the area that this lot actually covers.  
The area covered by this lot is always bounded by its [Area](Lot#TinyLife_World_Lot_Area 'TinyLife.World.Lot.Area'), but will be smaller if there are fewer objects on the lot.  
```csharp
public MLEM.Misc.RectangleF GetCoveredArea();
```
#### Returns
[MLEM.Misc.RectangleF](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.RectangleF 'MLEM.Misc.RectangleF')  
The area that this lot covers
  
<a name='TinyLife_World_Lot_GetHomeLocation(TinyLife_Objects_Person)'></a>
## Lot.GetHomeLocation(Person) Method
Returns the home location of the given [Person](Person 'TinyLife.Objects.Person') on this lot.  
The home position is the position of the front door on a residential lot ([IsResidential](LotType#TinyLife_World_LotType_IsResidential 'TinyLife.World.LotType.IsResidential')) or the closest border position to the passed [Person](Person 'TinyLife.Objects.Person') otherwise.  
```csharp
public Microsoft.Xna.Framework.Vector2 GetHomeLocation(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_World_Lot_GetHomeLocation(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person whose home location to retrieve
  
#### Returns
[Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The person's home location on this lot
  
<a name='TinyLife_World_Lot_GetObjects_T_()'></a>
## Lot.GetObjects&lt;T&gt;() Method
Returns the set of all of the [MapObject](MapObject 'TinyLife.Objects.MapObject') instances on this lot's map that are contained in this lot's [Area](Lot#TinyLife_World_Lot_Area 'TinyLife.World.Lot.Area').  
```csharp
public System.Collections.Generic.IEnumerable<T> GetObjects<T>();
```
#### Type parameters
<a name='TinyLife_World_Lot_GetObjects_T_()_T'></a>
`T`  
The type of objects to receive
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[T](Lot#TinyLife_World_Lot_GetObjects_T_()_T 'TinyLife.World.Lot.GetObjects&lt;T&gt;().T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
This lot's objects
  
<a name='TinyLife_World_Lot_GetPrice()'></a>
## Lot.GetPrice() Method
Returns the price that this object can be bought or sold for.  
Note that, like in the case of the [Painting](Painting 'TinyLife.Objects.Painting'), the returned price isn't necessarily the full price that the object can be sold for. Instead, the price returned here should be the price that this object has when bought or sold from the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool') or similar.  
```csharp
public float GetPrice();
```
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The object's price

Implements [GetPrice()](IPricedObject#TinyLife_World_IPricedObject_GetPrice() 'TinyLife.World.IPricedObject.GetPrice()')  
  
<a name='TinyLife_World_Lot_GetRoofs()'></a>
## Lot.GetRoofs() Method
Returns a set of all of the [Roof](Roof 'TinyLife.World.Roof') instances on this lot's map that are contained in this lot's [Area](Lot#TinyLife_World_Lot_Area 'TinyLife.World.Lot.Area')
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.World.Roof> GetRoofs();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Roof](Roof 'TinyLife.World.Roof')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
  
<a name='TinyLife_World_Lot_GetWalls()'></a>
## Lot.GetWalls() Method
Returns a set of all of the [Wall](Wall 'TinyLife.World.Wall') instances on this lot's map that are contained in this lot's [Area](Lot#TinyLife_World_Lot_Area 'TinyLife.World.Lot.Area')
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.World.Wall> GetWalls();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Wall](Wall 'TinyLife.World.Wall')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
This lot's walls
  
<a name='TinyLife_World_Lot_GetWeeklyBills()'></a>
## Lot.GetWeeklyBills() Method
Returns the amount of tiny bucks that need to be paid weekly by a [Household](Lot#TinyLife_World_Lot_Household 'TinyLife.World.Lot.Household') living on this lot.  
The bills result from the [ElectricityRating](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_ElectricityRating 'TinyLife.Objects.FurnitureType.TypeSettings.ElectricityRating') and [WaterRating](FurnitureType_TypeSettings#TinyLife_Objects_FurnitureType_TypeSettings_WaterRating 'TinyLife.Objects.FurnitureType.TypeSettings.WaterRating') of the objects on the lot.  
```csharp
public float GetWeeklyBills();
```
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount of weekly bills, in tiny bucks
  
<a name='TinyLife_World_Lot_Import(TinyLife_World_ExportedLot_bool)'></a>
## Lot.Import(ExportedLot, bool) Method
Imports the given [ExportedLot](ExportedLot 'TinyLife.World.ExportedLot') onto this lot.  
Note that everything that was previously on this lot will be removed (and the money will be returned to this lot's [Household](Lot#TinyLife_World_Lot_Household 'TinyLife.World.Lot.Household')).  
Also note that the [Household](Lot#TinyLife_World_Lot_Household 'TinyLife.World.Lot.Household') stays the same, and all tiles outside of the exported lot's area (if it is smaller) are replaced with Grass.  
```csharp
public void Import(TinyLife.World.ExportedLot lot, bool exact=false);
```
#### Parameters
<a name='TinyLife_World_Lot_Import(TinyLife_World_ExportedLot_bool)_lot'></a>
`lot` [ExportedLot](ExportedLot 'TinyLife.World.ExportedLot')  
  
<a name='TinyLife_World_Lot_Import(TinyLife_World_ExportedLot_bool)_exact'></a>
`exact` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether an exact copy of the lot should be imported. If this is false, the imported lot is moved to best fit the lot's dimensions
  
  
<a name='TinyLife_World_Lot_Move(Microsoft_Xna_Framework_Point)'></a>
## Lot.Move(Point) Method
Move the entire lot by the given offset.  
Note that [CanMove(Direction2)](Lot#TinyLife_World_Lot_CanMove(MLEM_Misc_Direction2) 'TinyLife.World.Lot.CanMove(MLEM.Misc.Direction2)') is not called internally.  
```csharp
public void Move(Microsoft.Xna.Framework.Point offset);
```
#### Parameters
<a name='TinyLife_World_Lot_Move(Microsoft_Xna_Framework_Point)_offset'></a>
`offset` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The offset to move the lot by
  
  
<a name='TinyLife_World_Lot_Rotate(bool)'></a>
## Lot.Rotate(bool) Method
Rotates the lot in the given direction, which is either clockwise or counter-clockwise.  
If the lot can't be rotated into a rotation, that rotation is skipped.  
```csharp
public void Rotate(bool ccw);
```
#### Parameters
<a name='TinyLife_World_Lot_Rotate(bool)_ccw'></a>
`ccw` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the rotation should be counter-clockwise
  
  
<a name='TinyLife_World_Lot_Validate(TinyLife_World_Map)'></a>
## Lot.Validate(Map) Method
This method is called when this object is loaded from disk.  
```csharp
public void Validate(TinyLife.World.Map map);
```
#### Parameters
<a name='TinyLife_World_Lot_Validate(TinyLife_World_Map)_map'></a>
`map` [Map](Map 'TinyLife.World.Map')  
  
  
