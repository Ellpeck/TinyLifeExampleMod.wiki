#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World').[Map](Map 'TinyLife.World.Map')
## Map.GetLot(Microsoft.Xna.Framework.Point) Method
Returns the lot that is present at the given position.  
The lot returned will always have its [Area](Lot-Area 'TinyLife.World.Lot.Area') contain the passed position.  
```csharp
public TinyLife.World.Lot GetLot(Microsoft.Xna.Framework.Point pos);
```
#### Parameters
<a name='TinyLife-World-Map-GetLot(Microsoft-Xna-Framework-Point)-pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position to query  
  
#### Returns
[Lot](Lot 'TinyLife.World.Lot')  
The lot at that position, or null if there is none  
