#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Map](./Map.md 'TinyLife.World.Map')
## Map.AddWall(TinyLife.World.Wall, bool) Method
Adds the given wall to the given position.  
Optionally, the [Room](./Room.md 'TinyLife.World.Room') related to that wall is re-calculated.  
```csharp
public bool AddWall(TinyLife.World.Wall wall, bool initializeRooms=true);
```
#### Parameters
<a name='TinyLife-World-Map-AddWall(TinyLife-World-Wall_bool)-wall'></a>
`wall` [Wall](./Wall.md 'TinyLife.World.Wall')  
The wall to add  
  
<a name='TinyLife-World-Map-AddWall(TinyLife-World-Wall_bool)-initializeRooms'></a>
`initializeRooms` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether rooms should be re-calculated. Defaults to true.  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the wall could be added successfully  
