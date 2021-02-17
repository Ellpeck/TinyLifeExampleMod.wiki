#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Lot](./Lot.md 'TinyLife.World.Lot')
## Lot.CanMove(MLEM.Misc.Direction2) Method
Returns whether or not the entire lot can be moved in the given direction.  
The decision is based on this lot's [GetCoveredArea()](./Lot-GetCoveredArea().md 'TinyLife.World.Lot.GetCoveredArea()') and its [Area](./Lot-Area.md 'TinyLife.World.Lot.Area').  
```csharp
public bool CanMove(MLEM.Misc.Direction2 direction);
```
#### Parameters
<a name='TinyLife-World-Lot-CanMove(MLEM-Misc-Direction2)-direction'></a>
`direction` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The direction to move the lot in  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true if the lot can be moved, false otherwise  
