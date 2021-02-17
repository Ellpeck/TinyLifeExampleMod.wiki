#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Map](./Map.md 'TinyLife.World.Map')
## Map.GetClosestEmptyTile(Microsoft.Xna.Framework.Vector2, int, bool, bool, bool) Method
Returns the position of the closest tile that is empty.  
An empty tile is a tile that has no [MapObject](./MapObject.md 'TinyLife.Objects.MapObject') instances on it.  
```csharp
public System.Nullable<Microsoft.Xna.Framework.Point> GetClosestEmptyTile(Microsoft.Xna.Framework.Vector2 pos, int radius=2, bool ignorePeople=true, bool hasToBeOnLot=false, bool sameRoom=false);
```
#### Parameters
<a name='TinyLife-World-Map-GetClosestEmptyTile(Microsoft-Xna-Framework-Vector2_int_bool_bool_bool)-pos'></a>
`pos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position to be close to  
  
<a name='TinyLife-World-Map-GetClosestEmptyTile(Microsoft-Xna-Framework-Vector2_int_bool_bool_bool)-radius'></a>
`radius` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The radius to search for empty tiles in  
  
<a name='TinyLife-World-Map-GetClosestEmptyTile(Microsoft-Xna-Framework-Vector2_int_bool_bool_bool)-ignorePeople'></a>
`ignorePeople` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not people should be ignored. If this is true, the returned empty tile might currently be occupied by a [Person](./Person.md 'TinyLife.Objects.Person').  
  
<a name='TinyLife-World-Map-GetClosestEmptyTile(Microsoft-Xna-Framework-Vector2_int_bool_bool_bool)-hasToBeOnLot'></a>
`hasToBeOnLot` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the returned tile position has to be part of a [Lot](./Lot.md 'TinyLife.World.Lot')  
  
<a name='TinyLife-World-Map-GetClosestEmptyTile(Microsoft-Xna-Framework-Vector2_int_bool_bool_bool)-sameRoom'></a>
`sameRoom` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the returned tile position has to be in the same room as [pos](#TinyLife-World-Map-GetClosestEmptyTile(Microsoft-Xna-Framework-Vector2_int_bool_bool_bool)-pos 'TinyLife.World.Map.GetClosestEmptyTile(Microsoft.Xna.Framework.Vector2, int, bool, bool, bool).pos')  
  
#### Returns
[System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The closest empty tile, or null if there isn't one  
