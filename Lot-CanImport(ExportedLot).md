#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World').[Lot](Lot 'TinyLife.World.Lot')
## Lot.CanImport(TinyLife.World.ExportedLot) Method
A method that calculates whether the given [ExportedLot](ExportedLot 'TinyLife.World.ExportedLot') can be imported.  
A lot can be imported if the [Household](Lot-Household 'TinyLife.World.Lot.Household') has enough money, and if this lot's [Area](Lot-Area 'TinyLife.World.Lot.Area') is greater than or equal to the exported lot's area.  
```csharp
public bool CanImport(TinyLife.World.ExportedLot import);
```
#### Parameters
<a name='TinyLife-World-Lot-CanImport(TinyLife-World-ExportedLot)-import'></a>
`import` [ExportedLot](ExportedLot 'TinyLife.World.ExportedLot')  
The lot to import  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the lot can be imported, false otherwise  
