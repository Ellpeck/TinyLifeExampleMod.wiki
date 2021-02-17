#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Map](./Map.md 'TinyLife.World.Map')
## Map.GetWallBetween(Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point) Method
Returns the wall between the [pos](#TinyLife-World-Map-GetWallBetween(Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Point)-pos 'TinyLife.World.Map.GetWallBetween(Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point).pos') and [secondPos](#TinyLife-World-Map-GetWallBetween(Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Point)-secondPos 'TinyLife.World.Map.GetWallBetween(Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point).secondPos').  
A wall is between two positions if its [Positions](./Wall-Positions.md 'TinyLife.World.Wall.Positions') are exactly those two positions, ignoring their order.  
```csharp
public TinyLife.World.Wall GetWallBetween(Microsoft.Xna.Framework.Point pos, Microsoft.Xna.Framework.Point secondPos);
```
#### Parameters
<a name='TinyLife-World-Map-GetWallBetween(Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Point)-pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The first position  
  
<a name='TinyLife-World-Map-GetWallBetween(Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Point)-secondPos'></a>
`secondPos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The second position  
  
#### Returns
[Wall](./Wall.md 'TinyLife.World.Wall')  
The wall between the two positions, or null if there is none  
