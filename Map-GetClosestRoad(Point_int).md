#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Map](./Map.md 'TinyLife.World.Map')
## Map.GetClosestRoad(Microsoft.Xna.Framework.Point, int) Method
Returns the clost road marker to the given position, keeping the given radius in mind.  
```csharp
public Microsoft.Xna.Framework.Point GetClosestRoad(Microsoft.Xna.Framework.Point pos, int radius);
```
#### Parameters
<a name='TinyLife-World-Map-GetClosestRoad(Microsoft-Xna-Framework-Point_int)-pos'></a>
`pos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position to find the closest road to  
  
<a name='TinyLife-World-Map-GetClosestRoad(Microsoft-Xna-Framework-Point_int)-radius'></a>
`radius` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The radius, in tiles, to search for roads in  
  
#### Returns
[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The closest road point  
