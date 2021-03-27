#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects').[BreakableFurniture](BreakableFurniture 'TinyLife.Objects.BreakableFurniture')
## BreakableFurniture.GetDescription() Method
Returns a set of lines that are displayed in build mode when this furniture is hovered over, either in the buy menu or in the [FurnitureStorage](Household-FurnitureStorage 'TinyLife.World.Household.FurnitureStorage').  
By default, info about [Reliability](FurnitureType-TypeSettings-Reliability 'TinyLife.Objects.FurnitureType.TypeSettings.Reliability') and [ElectricityRating](FurnitureType-TypeSettings-ElectricityRating 'TinyLife.Objects.FurnitureType.TypeSettings.ElectricityRating') is returned.  
```csharp
public override System.Collections.Generic.IEnumerable<string> GetDescription();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of description lines for this furniture item  
