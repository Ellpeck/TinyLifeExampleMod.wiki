#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType')
## FurnitureType.GetWallsInTheWay(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2) Method
Returns a set of walls that would be in the way if this furniture type was placed at the given position with the given rotation  
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.World.Wall> GetWallsInTheWay(TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 pos, MLEM.Misc.Direction2 rotation);
```
#### Parameters
<a name='TinyLife-Objects-FurnitureType-GetWallsInTheWay(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2)-map'></a>
`map` [Map](./Map.md 'TinyLife.World.Map')  
The map to place the furniture on  
  
<a name='TinyLife-Objects-FurnitureType-GetWallsInTheWay(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2)-pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the furniture should be placed at  
  
<a name='TinyLife-Objects-FurnitureType-GetWallsInTheWay(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2)-rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation that the furniture should have  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Wall](./Wall.md 'TinyLife.World.Wall')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of walls that would be in the way  
