#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World').[Map](Map 'TinyLife.World.Map')
## Map.MarkDirtyForPathfinding(Microsoft.Xna.Framework.Point) Method
Marks the given position dirty for pathfinding purposes.  
When a path is found again close to this position, its cost ([GetPathCost(Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point)](Map-GetPathCost(Point_Point) 'TinyLife.World.Map.GetPathCost(Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point)')) will be re-calculated.  
This method is called by [Furniture](Furniture 'TinyLife.Objects.Furniture') when it is placed for removed.  
```csharp
public void MarkDirtyForPathfinding(Microsoft.Xna.Framework.Point pos);
```
#### Parameters
<a name='TinyLife-World-Map-MarkDirtyForPathfinding(Microsoft-Xna-Framework-Point)-pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position to mark dirty  
  
