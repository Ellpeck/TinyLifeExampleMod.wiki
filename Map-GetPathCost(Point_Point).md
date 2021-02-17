#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Map](./Map.md 'TinyLife.World.Map')
## Map.GetPathCost(Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point) Method
Returns the cost to pathfind from the given current position to the given next position.  
Note that, for this method to return a proper result, [nextPos](#TinyLife-World-Map-GetPathCost(Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Point)-nextPos 'TinyLife.World.Map.GetPathCost(Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point).nextPos') has to be directly or diagonally adjacent to [currPos](#TinyLife-World-Map-GetPathCost(Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Point)-currPos 'TinyLife.World.Map.GetPathCost(Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point).currPos').  
```csharp
public float GetPathCost(Microsoft.Xna.Framework.Point currPos, Microsoft.Xna.Framework.Point nextPos);
```
#### Parameters
<a name='TinyLife-World-Map-GetPathCost(Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Point)-currPos'></a>
`currPos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The current position  
  
<a name='TinyLife-World-Map-GetPathCost(Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Point)-nextPos'></a>
`nextPos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The next, neighboring position  
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The cost to path to this location  
