#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.CanWalkHere(TinyLife.World.Map, Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point) Method
Returns whether a [Person](./Person.md 'TinyLife.Objects.Person') can walk between the [currPos](#TinyLife-Objects-Person-CanWalkHere(TinyLife-World-Map_Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Point)-currPos 'TinyLife.Objects.Person.CanWalkHere(TinyLife.World.Map, Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point).currPos') and the [nextPos](#TinyLife-Objects-Person-CanWalkHere(TinyLife-World-Map_Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Point)-nextPos 'TinyLife.Objects.Person.CanWalkHere(TinyLife.World.Map, Microsoft.Xna.Framework.Point, Microsoft.Xna.Framework.Point).nextPos').  
Note that, since method does not do any pathfinding, the two positions passed have to be adjacent or directly diagonal to each other.  
```csharp
public static bool CanWalkHere(TinyLife.World.Map map, Microsoft.Xna.Framework.Point currPos, Microsoft.Xna.Framework.Point nextPos);
```
#### Parameters
<a name='TinyLife-Objects-Person-CanWalkHere(TinyLife-World-Map_Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Point)-map'></a>
`map` [Map](./Map.md 'TinyLife.World.Map')  
The map  
  
<a name='TinyLife-Objects-Person-CanWalkHere(TinyLife-World-Map_Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Point)-currPos'></a>
`currPos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The current position  
  
<a name='TinyLife-Objects-Person-CanWalkHere(TinyLife-World-Map_Microsoft-Xna-Framework-Point_Microsoft-Xna-Framework-Point)-nextPos'></a>
`nextPos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position that should be walked to  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether there is an obstruction (false) or the person can walk there (true)  
