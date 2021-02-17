#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Lot](./Lot.md 'TinyLife.World.Lot')
## Lot.Export() Method
Exports this lot's data, including all of its [Furniture](./Furniture.md 'TinyLife.Objects.Furniture'), [Wall](./Wall.md 'TinyLife.World.Wall') and [Roof](./Roof.md 'TinyLife.World.Roof') obejects and its [Tile](./Tile.md 'TinyLife.World.Tile') ground.  
Note that this does not change the lot itself, as it doesn't remove or add anything to it.  
```csharp
public TinyLife.World.ExportedLot Export();
```
#### Returns
[ExportedLot](./ExportedLot.md 'TinyLife.World.ExportedLot')  
An exported version of this lot  
