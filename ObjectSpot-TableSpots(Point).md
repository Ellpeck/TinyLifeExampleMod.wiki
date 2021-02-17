#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[ObjectSpot](./ObjectSpot.md 'TinyLife.Objects.ObjectSpot')
## ObjectSpot.TableSpots(Microsoft.Xna.Framework.Point) Method
A helper method to create a set of [ObjectSpot](./ObjectSpot.md 'TinyLife.Objects.ObjectSpot') instances for a table of the given size.  
The resulting set of object spots will have spots for [Chair](./ObjectCategory.md#ObjectCategory-Chair 'TinyLife.Objects.ObjectCategory.Chair') objects on each side as well as [SmallObject](./ObjectCategory.md#ObjectCategory-SmallObject 'TinyLife.Objects.ObjectCategory.SmallObject') objects on each tile position.  
```csharp
public static System.Collections.Generic.IEnumerable<TinyLife.Objects.ObjectSpot> TableSpots(Microsoft.Xna.Framework.Point size);
```
#### Parameters
<a name='TinyLife-Objects-ObjectSpot-TableSpots(Microsoft-Xna-Framework-Point)-size'></a>
`size` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The size that the table has in tiles  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[ObjectSpot](./ObjectSpot.md 'TinyLife.Objects.ObjectSpot')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of object spots for the table  
