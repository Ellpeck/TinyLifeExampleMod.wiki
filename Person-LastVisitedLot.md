#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects').[Person](Person 'TinyLife.Objects.Person')
## Person.LastVisitedLot Property
The [Lot](Lot 'TinyLife.World.Lot') that was last visited by this person.  
A visited lot is a lot that was actively moved to using [TinyLife.Actions.VisitLotAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.VisitLotAction 'TinyLife.Actions.VisitLotAction'), [TinyLife.Actions.GoHomeAction](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Actions.GoHomeAction 'TinyLife.Actions.GoHomeAction') or if the person is currently occupying this lot.  
To modify this value, use [VisitLot(TinyLife.World.Lot)](Person-VisitLot(Lot) 'TinyLife.Objects.Person.VisitLot(TinyLife.World.Lot)').  
```csharp
public TinyLife.World.Lot LastVisitedLot { get; }
```
#### Property Value
[Lot](Lot 'TinyLife.World.Lot')  
