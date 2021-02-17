#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Map](./Map.md 'TinyLife.World.Map')
## Map.GetSections(Microsoft.Xna.Framework.Point, int) Method
Returns a set of sections that are contained in (or intersect with) the given area  
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.World.MapSection> GetSections(Microsoft.Xna.Framework.Point point, int radiusIncrease);
```
#### Parameters
<a name='TinyLife-World-Map-GetSections(Microsoft-Xna-Framework-Point_int)-point'></a>
`point` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position to find the section for, in tile coordinates  
  
<a name='TinyLife-World-Map-GetSections(Microsoft-Xna-Framework-Point_int)-radiusIncrease'></a>
`radiusIncrease` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The radius, in sections, that the search area should be extended by  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[MapSection](./MapSection.md 'TinyLife.World.MapSection')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of sections covered by this area  
