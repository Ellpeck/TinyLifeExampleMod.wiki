#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.LotVisitCooldown Property
The amount of time that has to pass before this person can visit another lot.  
If [LastVisitedLot](./Person-LastVisitedLot.md 'TinyLife.Objects.Person.LastVisitedLot') is set using [VisitLot(TinyLife.World.Lot)](./Person-VisitLot(Lot).md 'TinyLife.Objects.Person.VisitLot(TinyLife.World.Lot)'), this value will be set to 2 hours or 4 hours of in-game time, based on whether the visited lot is their home lot or not.  
```csharp
public System.TimeSpan LotVisitCooldown { get; set; }
```
#### Property Value
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
