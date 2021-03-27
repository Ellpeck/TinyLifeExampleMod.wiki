#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World').[Map](Map 'TinyLife.World.Map')
## Map.GetClosestExitRoad(Microsoft.Xna.Framework.Vector2) Method
Returns the point of the road that is at the edge of the map and the [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2') that the map border is in, and is also closest to the given position.  
Since every map is expected to have at least one exit road, no checking is done to ensure that one exists.  
```csharp
public (Microsoft.Xna.Framework.Point,MLEM.Misc.Direction2) GetClosestExitRoad(Microsoft.Xna.Framework.Vector2 position);
```
#### Parameters
<a name='TinyLife-World-Map-GetClosestExitRoad(Microsoft-Xna-Framework-Vector2)-position'></a>
`position` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
  
#### Returns
[System.ValueTuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')  
The closest exit road  
