#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Room](./Room.md 'TinyLife.World.Room')
## Room.GetConnectedRooms() Method
Returns a set of [Room](./Room.md 'TinyLife.World.Room') objects which are connected to this room.  
A connected room is a room that is directly adjacent, and that a [Person](./Person.md 'TinyLife.Objects.Person') can walk into through an [Opening](./Opening.md 'TinyLife.World.Opening').  
```csharp
public System.Collections.Generic.IEnumerable<TinyLife.World.Room> GetConnectedRooms();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Room](./Room.md 'TinyLife.World.Room')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of connected rooms  
