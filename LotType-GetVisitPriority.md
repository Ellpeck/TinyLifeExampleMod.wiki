#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[LotType](./LotType.md 'TinyLife.World.LotType')
## LotType.GetVisitPriority Field
A function that returns, for a [Lot](./Lot.md 'TinyLife.World.Lot') with this lot type, and a [Person](./Person.md 'TinyLife.Objects.Person') trying ot visit the lot, how likely it is for the lot to be chosen.  
The higher the return value is, the more likely it is for this lot to be chosen.  
For reference, the "Park" lot type always returns 200.  
```csharp
public readonly Func<Lot,Person,int> GetVisitPriority;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[Lot](./Lot.md 'TinyLife.World.Lot')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[Person](./Person.md 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-3 'System.Func`3')  
