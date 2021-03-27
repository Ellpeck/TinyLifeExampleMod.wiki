#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World')
## LotEmployment Class
A lot employment is a job that a [Person](Person 'TinyLife.Objects.Person') executes somewhat perpetually.   
A person with a [LotEmployment](Person-LotEmployment 'TinyLife.Objects.Person.LotEmployment') does not live on a [Lot](Lot 'TinyLife.World.Lot') or in a [Household](Household 'TinyLife.World.Household'), but instead either works at their lot employment or "leaves the city" through an [TinyLife.Actions.BeAwayFromLotEmploymentAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.BeAwayFromLotEmploymentAction 'TinyLife.Actions.BeAwayFromLotEmploymentAction').  
Lot employments can be added to lots using [Employments](LotType-Employments 'TinyLife.World.LotType.Employments') or to a map using [MapWideEmployments](LotEmployment-MapWideEmployments 'TinyLife.World.LotEmployment.MapWideEmployments').  
```csharp
public class LotEmployment
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; LotEmployment  
### Constructors
- [LotEmployment(string, MonoGame.Extended.Range&lt;int&gt;, TinyLife.Actions.ActionType[])](LotEmployment-LotEmployment(string_Range-int-_ActionType--) 'TinyLife.World.LotEmployment.LotEmployment(string, MonoGame.Extended.Range&lt;int&gt;, TinyLife.Actions.ActionType[])')
### Fields
- [Actions](LotEmployment-Actions 'TinyLife.World.LotEmployment.Actions')
- [MapWideEmployments](LotEmployment-MapWideEmployments 'TinyLife.World.LotEmployment.MapWideEmployments')
- [Name](LotEmployment-Name 'TinyLife.World.LotEmployment.Name')
- [WorkHours](LotEmployment-WorkHours 'TinyLife.World.LotEmployment.WorkHours')
### Properties
- [IsFinished](LotEmployment-IsFinished 'TinyLife.World.LotEmployment.IsFinished')
### Methods
- [GetCurrentPerson(TinyLife.World.Map, TinyLife.World.Lot)](LotEmployment-GetCurrentPerson(Map_Lot) 'TinyLife.World.LotEmployment.GetCurrentPerson(TinyLife.World.Map, TinyLife.World.Lot)')
