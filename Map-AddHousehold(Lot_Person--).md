#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Map](./Map.md 'TinyLife.World.Map')
## Map.AddHousehold(TinyLife.World.Lot, TinyLife.Objects.Person[]) Method
Adds a new household to this map by calling the [Household](./Household.md 'TinyLife.World.Household') constructor.  
```csharp
public TinyLife.World.Household AddHousehold(TinyLife.World.Lot lot, params TinyLife.Objects.Person[] people);
```
#### Parameters
<a name='TinyLife-World-Map-AddHousehold(TinyLife-World-Lot_TinyLife-Objects-Person--)-lot'></a>
`lot` [Lot](./Lot.md 'TinyLife.World.Lot')  
The lot that the household should live on  
  
<a name='TinyLife-World-Map-AddHousehold(TinyLife-World-Lot_TinyLife-Objects-Person--)-people'></a>
`people` [Person](./Person.md 'TinyLife.Objects.Person')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The people to add to the household  
  
#### Returns
[Household](./Household.md 'TinyLife.World.Household')  
The newly created household  
