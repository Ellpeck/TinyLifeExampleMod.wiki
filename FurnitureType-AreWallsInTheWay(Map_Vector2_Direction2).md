#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[FurnitureType](./FurnitureType.md 'TinyLife.Objects.FurnitureType')
## FurnitureType.AreWallsInTheWay(TinyLife.World.Map, Microsoft.Xna.Framework.Vector2, MLEM.Misc.Direction2) Method
Returns whether or not there would be walls in the way if this furniture type was placed at the given position with the given rotation  
```csharp
public bool AreWallsInTheWay(TinyLife.World.Map map, Microsoft.Xna.Framework.Vector2 pos, MLEM.Misc.Direction2 rotation);
```
#### Parameters
<a name='TinyLife-Objects-FurnitureType-AreWallsInTheWay(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2)-map'></a>
`map` [Map](./Map.md 'TinyLife.World.Map')  
The map to place the furniture on  
  
<a name='TinyLife-Objects-FurnitureType-AreWallsInTheWay(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2)-pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position that the furniture should be placed at  
  
<a name='TinyLife-Objects-FurnitureType-AreWallsInTheWay(TinyLife-World-Map_Microsoft-Xna-Framework-Vector2_MLEM-Misc-Direction2)-rotation'></a>
`rotation` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The rotation that the furniture should have  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether there are walls in the way if the furniture gets placed in this location  
