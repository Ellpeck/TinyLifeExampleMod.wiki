#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World').[Room](Room 'TinyLife.World.Room')
## Room.GetWalls(bool) Method
Returns all of the [Wall](Wall 'TinyLife.World.Wall') instances that are border walls or internal walls of this room.  
An internal wall is a wall for which both sides are contained in the room, rather than just one.  
```csharp
public System.Collections.Generic.IEnumerable<(TinyLife.World.Wall,int)> GetWalls(bool borderOnly);
```
#### Parameters
<a name='TinyLife-World-Room-GetWalls(bool)-borderOnly'></a>
`borderOnly` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether to return border walls only, or include internal walls  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.ValueTuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[Wall](Wall 'TinyLife.World.Wall')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of walls and their included sides of this room  
