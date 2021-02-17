#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Map](./Map.md 'TinyLife.World.Map')
## Map.GetClosestSidewalk(Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Vector2) Method
Returns the closest sidewalk position to the given road position.  
A sidewalk is a tile whose name starts with "Concrete" that is [RoadRadius](./Map-RoadRadius.md 'TinyLife.World.Map.RoadRadius')+1 tiles away from the road marker.  
Note that the road position must have [IsRoad(Microsoft.Xna.Framework.Point)](./Map-IsRoad(Point).md 'TinyLife.World.Map.IsRoad(Microsoft.Xna.Framework.Point)') return true for it.  
```csharp
public Microsoft.Xna.Framework.Point GetClosestSidewalk(Microsoft.Xna.Framework.Point road, Microsoft.Xna.Framework.Vector2 pos);
```
#### Parameters
<a name='TinyLife-World-Map-GetClosestSidewalk(Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Vector2)-road'></a>
`road` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The road marker  
  
<a name='TinyLife-World-Map-GetClosestSidewalk(Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Vector2)-pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position to which the distance should be shortest  
  
#### Returns
[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The closest sidewalk position  
