#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World')
## Household Class
A household is a set of [Person](Person 'TinyLife.Objects.Person') instances that live together on the same [Lot](Household-Lot 'TinyLife.World.Household.Lot')  
```csharp
public class Household : MLEM.Misc.GenericDataHolder
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MLEM.Misc.GenericDataHolder](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.GenericDataHolder 'MLEM.Misc.GenericDataHolder') &#129106; Household  
### Constructors
- [Household(TinyLife.World.Map, TinyLife.World.Lot)](Household-Household(Map_Lot) 'TinyLife.World.Household.Household(TinyLife.World.Map, TinyLife.World.Lot)')
### Fields
- [ClothesStorage](Household-ClothesStorage 'TinyLife.World.Household.ClothesStorage')
- [FurnitureStorage](Household-FurnitureStorage 'TinyLife.World.Household.FurnitureStorage')
- [UnopenedMail](Household-UnopenedMail 'TinyLife.World.Household.UnopenedMail')
### Properties
- [IsCurrent](Household-IsCurrent 'TinyLife.World.Household.IsCurrent')
- [Lot](Household-Lot 'TinyLife.World.Household.Lot')
- [Members](Household-Members 'TinyLife.World.Household.Members')
- [Money](Household-Money 'TinyLife.World.Household.Money')
- [Name](Household-Name 'TinyLife.World.Household.Name')
### Methods
- [Add(TinyLife.Objects.Person)](Household-Add(Person) 'TinyLife.World.Household.Add(TinyLife.Objects.Person)')
- [AreUtilitiesDisabled(System.Nullable&lt;System.TimeSpan&gt;)](Household-AreUtilitiesDisabled(Nullable-TimeSpan-) 'TinyLife.World.Household.AreUtilitiesDisabled(System.Nullable&lt;System.TimeSpan&gt;)')
- [Export()](Household-Export() 'TinyLife.World.Household.Export()')
- [GetAverageFriendshipTo(TinyLife.Objects.Person)](Household-GetAverageFriendshipTo(Person) 'TinyLife.World.Household.GetAverageFriendshipTo(TinyLife.Objects.Person)')
- [HasMember(System.Guid)](Household-HasMember(Guid) 'TinyLife.World.Household.HasMember(System.Guid)')
- [Import(TinyLife.World.ExportedHousehold)](Household-Import(ExportedHousehold) 'TinyLife.World.Household.Import(TinyLife.World.ExportedHousehold)')
- [IsLotVisible(TinyLife.World.Lot)](Household-IsLotVisible(Lot) 'TinyLife.World.Household.IsLotVisible(TinyLife.World.Lot)')
- [MarkLotNonVisible(TinyLife.World.Lot)](Household-MarkLotNonVisible(Lot) 'TinyLife.World.Household.MarkLotNonVisible(TinyLife.World.Lot)')
- [MarkLotVisible(TinyLife.World.Lot)](Household-MarkLotVisible(Lot) 'TinyLife.World.Household.MarkLotVisible(TinyLife.World.Lot)')
- [Remove(TinyLife.Objects.Person)](Household-Remove(Person) 'TinyLife.World.Household.Remove(TinyLife.Objects.Person)')
- [Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)](Household-Update(GameTime_TimeSpan_GameSpeed) 'TinyLife.World.Household.Update(Microsoft.Xna.Framework.GameTime, System.TimeSpan, TinyLife.GameSpeed)')
- [Validate(TinyLife.World.Map)](Household-Validate(Map) 'TinyLife.World.Household.Validate(TinyLife.World.Map)')
