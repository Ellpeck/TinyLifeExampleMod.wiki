#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World').[LotEmployment](LotEmployment 'TinyLife.World.LotEmployment')
## LotEmployment.IsFinished Property
A function that can be used to finish the lot employment's work hours before the current time is outside of [WorkHours](LotEmployment-WorkHours 'TinyLife.World.LotEmployment.WorkHours').  
This is used by the mail carrier to make them stop working once all mail is delivered.  
```csharp
public System.Func<TinyLife.Objects.Person,bool> IsFinished { get; set; }
```
#### Property Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](Person 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
