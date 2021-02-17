#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World')
## Lot Class
A lot is a designated area in the world (created using the [LotTool](./LotTool.md 'TinyLife.Tools.LotTool')).  
In the way it works, it acts similarly to a small [Map](./Map.md 'TinyLife.World.Map'), allowing the retrieval of various object types only in its designated area.  
A lot has a [LotType](./LotType.md 'TinyLife.World.LotType'), which determines what things can be done on the lot.  
```csharp
public class Lot : GenericDataHolder,
IPricedObject
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; Lot  

Implements [IPricedObject](./IPricedObject.md 'TinyLife.World.IPricedObject')  
### Constructors
- [Lot(TinyLife.World.Map, Microsoft.Xna.Framework.Rectangle)](./Lot-Lot(Map_Rectangle).md 'TinyLife.World.Lot.Lot(TinyLife.World.Map, Microsoft.Xna.Framework.Rectangle)')
### Fields
- [Area](./Lot-Area.md 'TinyLife.World.Lot.Area')
- [Id](./Lot-Id.md 'TinyLife.World.Lot.Id')
- [Name](./Lot-Name.md 'TinyLife.World.Lot.Name')
- [Type](./Lot-Type.md 'TinyLife.World.Lot.Type')
### Properties
- [Household](./Lot-Household.md 'TinyLife.World.Lot.Household')
### Methods
- [AreRequirementsMet()](./Lot-AreRequirementsMet().md 'TinyLife.World.Lot.AreRequirementsMet()')
- [CanImport(TinyLife.World.ExportedLot)](./Lot-CanImport(ExportedLot).md 'TinyLife.World.Lot.CanImport(TinyLife.World.ExportedLot)')
- [CanMove(MLEM.Misc.Direction2)](./Lot-CanMove(Direction2).md 'TinyLife.World.Lot.CanMove(MLEM.Misc.Direction2)')
- [Export()](./Lot-Export().md 'TinyLife.World.Lot.Export()')
- [GetCoveredArea()](./Lot-GetCoveredArea().md 'TinyLife.World.Lot.GetCoveredArea()')
- [GetFrontDoor()](./Lot-GetFrontDoor().md 'TinyLife.World.Lot.GetFrontDoor()')
- [GetHomeLocation(TinyLife.Objects.Person)](./Lot-GetHomeLocation(Person).md 'TinyLife.World.Lot.GetHomeLocation(TinyLife.Objects.Person)')
- [GetObjects&lt;T&gt;()](./Lot-GetObjects-T-().md 'TinyLife.World.Lot.GetObjects&lt;T&gt;()')
- [GetPrice()](./Lot-GetPrice().md 'TinyLife.World.Lot.GetPrice()')
- [GetRoofs()](./Lot-GetRoofs().md 'TinyLife.World.Lot.GetRoofs()')
- [GetWalls()](./Lot-GetWalls().md 'TinyLife.World.Lot.GetWalls()')
- [Import(TinyLife.World.ExportedLot)](./Lot-Import(ExportedLot).md 'TinyLife.World.Lot.Import(TinyLife.World.ExportedLot)')
- [Move(MLEM.Misc.Direction2)](./Lot-Move(Direction2).md 'TinyLife.World.Lot.Move(MLEM.Misc.Direction2)')
- [Validate(TinyLife.World.Map)](./Lot-Validate(Map).md 'TinyLife.World.Lot.Validate(TinyLife.World.Map)')
