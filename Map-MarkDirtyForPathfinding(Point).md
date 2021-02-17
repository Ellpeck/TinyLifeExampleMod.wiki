#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Map](./Map.md 'TinyLife.World.Map')
## Map.MarkDirtyForPathfinding(Microsoft.Xna.Framework.Point) Method
Marks the given position dirty for pathfinding purposes.  
When a path is found again close to this position, its cost ([GetPathCost(Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point)](./Map-GetPathCost(Point_Point).md 'TinyLife.World.Map.GetPathCost(Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point)')) will be re-calculated.  
This method is called by [Furniture](./Furniture.md 'TinyLife.Objects.Furniture') when it is placed for removed.  
```csharp
public void MarkDirtyForPathfinding(Microsoft.Xna.Framework.Point pos);
```
#### Parameters
<a name='TinyLife-World-Map-MarkDirtyForPathfinding(Microsoft-Xna-Framework-Point)-pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position to mark dirty  
  
