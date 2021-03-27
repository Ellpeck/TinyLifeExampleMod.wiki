#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World')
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
- [Lot(TinyLife.World.Map, Microsoft.Xna.Framework.Rectangle)](Lot-Lot(Map_Rectangle) 'TinyLife.World.Lot.Lot(TinyLife.World.Map, Microsoft.Xna.Framework.Rectangle)')
### Fields
- [Area](Lot-Area 'TinyLife.World.Lot.Area')
- [Id](Lot-Id 'TinyLife.World.Lot.Id')
- [Name](Lot-Name 'TinyLife.World.Lot.Name')
- [Type](Lot-Type 'TinyLife.World.Lot.Type')
### Properties
- [Household](Lot-Household 'TinyLife.World.Lot.Household')
### Methods
- [AreRequirementsMet()](Lot-AreRequirementsMet() 'TinyLife.World.Lot.AreRequirementsMet()')
- [CanImport(TinyLife.World.ExportedLot)](Lot-CanImport(ExportedLot) 'TinyLife.World.Lot.CanImport(TinyLife.World.ExportedLot)')
- [CanMove(MLEM.Misc.Direction2)](Lot-CanMove(Direction2) 'TinyLife.World.Lot.CanMove(MLEM.Misc.Direction2)')
- [Export()](Lot-Export() 'TinyLife.World.Lot.Export()')
- [GetCoveredArea()](Lot-GetCoveredArea() 'TinyLife.World.Lot.GetCoveredArea()')
- [GetFrontDoor()](Lot-GetFrontDoor() 'TinyLife.World.Lot.GetFrontDoor()')
- [GetHomeLocation(TinyLife.Objects.Person)](Lot-GetHomeLocation(Person) 'TinyLife.World.Lot.GetHomeLocation(TinyLife.Objects.Person)')
- [GetObjects&lt;T&gt;()](Lot-GetObjects-T-() 'TinyLife.World.Lot.GetObjects&lt;T&gt;()')
- [GetPrice()](Lot-GetPrice() 'TinyLife.World.Lot.GetPrice()')
- [GetRoofs()](Lot-GetRoofs() 'TinyLife.World.Lot.GetRoofs()')
- [GetWalls()](Lot-GetWalls() 'TinyLife.World.Lot.GetWalls()')
- [GetWeeklyBills()](Lot-GetWeeklyBills() 'TinyLife.World.Lot.GetWeeklyBills()')
- [Import(TinyLife.World.ExportedLot)](Lot-Import(ExportedLot) 'TinyLife.World.Lot.Import(TinyLife.World.ExportedLot)')
- [Move(MLEM.Misc.Direction2)](Lot-Move(Direction2) 'TinyLife.World.Lot.Move(MLEM.Misc.Direction2)')
- [Validate(TinyLife.World.Map)](Lot-Validate(Map) 'TinyLife.World.Lot.Validate(TinyLife.World.Map)')
