#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World').[Room](Room 'TinyLife.World.Room')
## Room.GetConnectedRooms() Method
Returns a set of [Room](Room 'TinyLife.World.Room') objects which are connected to this room.  
A connected room is a room that is directly adjacent, and that a [Person](Person 'TinyLife.Objects.Person') can walk into through an [Opening](Opening 'TinyLife.World.Opening').  
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.World.Room> GetConnectedRooms();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Room](Room 'TinyLife.World.Room')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of connected rooms  
