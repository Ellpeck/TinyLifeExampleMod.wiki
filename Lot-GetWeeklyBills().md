#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World').[Lot](Lot 'TinyLife.World.Lot')
## Lot.GetWeeklyBills() Method
Returns the amount of tiny bucks that need to be paid weekly by a [Household](Lot-Household 'TinyLife.World.Lot.Household') living on this lot.  
The bills result from the [ElectricityRating](FurnitureType-TypeSettings-ElectricityRating 'TinyLife.Objects.FurnitureType.TypeSettings.ElectricityRating') and [WaterRating](FurnitureType-TypeSettings-WaterRating 'TinyLife.Objects.FurnitureType.TypeSettings.WaterRating') of the objects on the lot.  
```csharp
public float GetWeeklyBills();
```
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The amount of weekly bills, in tiny bucks  
