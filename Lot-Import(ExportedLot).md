#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Lot](./Lot.md 'TinyLife.World.Lot')
## Lot.Import(TinyLife.World.ExportedLot) Method
Imports the given [ExportedLot](./ExportedLot.md 'TinyLife.World.ExportedLot') onto this lot.  
Note that everything that was previously on this lot will be removed (and the money will be returned to this lot's [Household](./Lot-Household.md 'TinyLife.World.Lot.Household')).  
Also note that the [Household](./Lot-Household.md 'TinyLife.World.Lot.Household') stays the same, and all tiles outside of the exported lot's area (if it is smaller) are replaced with Grass.  
```csharp
public void Import(TinyLife.World.ExportedLot lot);
```
#### Parameters
<a name='TinyLife-World-Lot-Import(TinyLife-World-ExportedLot)-lot'></a>
`lot` [ExportedLot](./ExportedLot.md 'TinyLife.World.ExportedLot')  
  
  
