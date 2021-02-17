#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World')
## Household Class
A household is a set of [Person](./Person.md 'TinyLife.Objects.Person') instances that live together on the same [Lot](./Household-Lot.md 'TinyLife.World.Household.Lot')  
```csharp
public class Household : GenericDataHolder
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; Household  
### Constructors
- [Household(TinyLife.World.Map, TinyLife.World.Lot)](./Household-Household(Map_Lot).md 'TinyLife.World.Household.Household(TinyLife.World.Map, TinyLife.World.Lot)')
### Fields
- [ClothesStorage](./Household-ClothesStorage.md 'TinyLife.World.Household.ClothesStorage')
- [FurnitureStorage](./Household-FurnitureStorage.md 'TinyLife.World.Household.FurnitureStorage')
### Properties
- [IsCurrent](./Household-IsCurrent.md 'TinyLife.World.Household.IsCurrent')
- [Lot](./Household-Lot.md 'TinyLife.World.Household.Lot')
- [Members](./Household-Members.md 'TinyLife.World.Household.Members')
- [Money](./Household-Money.md 'TinyLife.World.Household.Money')
- [Name](./Household-Name.md 'TinyLife.World.Household.Name')
### Methods
- [Add(TinyLife.Objects.Person)](./Household-Add(Person).md 'TinyLife.World.Household.Add(TinyLife.Objects.Person)')
- [Export()](./Household-Export().md 'TinyLife.World.Household.Export()')
- [GetAverageFriendshipTo(TinyLife.Objects.Person)](./Household-GetAverageFriendshipTo(Person).md 'TinyLife.World.Household.GetAverageFriendshipTo(TinyLife.Objects.Person)')
- [HasMember(System.Guid)](./Household-HasMember(Guid).md 'TinyLife.World.Household.HasMember(System.Guid)')
- [HasMember(TinyLife.Objects.Person)](./Household-HasMember(Person).md 'TinyLife.World.Household.HasMember(TinyLife.Objects.Person)')
- [Import(TinyLife.World.ExportedHousehold)](./Household-Import(ExportedHousehold).md 'TinyLife.World.Household.Import(TinyLife.World.ExportedHousehold)')
- [IsLotVisible(TinyLife.World.Lot)](./Household-IsLotVisible(Lot).md 'TinyLife.World.Household.IsLotVisible(TinyLife.World.Lot)')
- [MarkLotNonVisible(TinyLife.World.Lot)](./Household-MarkLotNonVisible(Lot).md 'TinyLife.World.Household.MarkLotNonVisible(TinyLife.World.Lot)')
- [MarkLotVisible(TinyLife.World.Lot)](./Household-MarkLotVisible(Lot).md 'TinyLife.World.Household.MarkLotVisible(TinyLife.World.Lot)')
- [Remove(TinyLife.Objects.Person)](./Household-Remove(Person).md 'TinyLife.World.Household.Remove(TinyLife.Objects.Person)')
- [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](./Household-Update(GameTime_TimeSpan_GameSpeed).md 'TinyLife.World.Household.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [Validate(TinyLife.World.Map)](./Household-Validate(Map).md 'TinyLife.World.Household.Validate(TinyLife.World.Map)')
