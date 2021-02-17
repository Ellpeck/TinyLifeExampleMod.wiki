#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World')
## WallMode Enum
This enumeration defines the possible rendering types for [Wallpaper](./Wallpaper.md 'TinyLife.World.Wallpaper').  
By default, [Full](#WallMode-Full 'TinyLife.World.WallMode.Full') is rendered, but an [Opening](./Opening.md 'TinyLife.World.Opening') can change the type to allow for windows, doors etc.  
```csharp
public enum WallMode
```
### Fields
<a name='WallMode-Full'></a>
`Full` 0  
A wall mode that represents a wall that is rendered in full, without any holes in it  
  
<a name='WallMode-SmallWindow'></a>
`SmallWindow` 1  
A wall mode that represents a wall with a small, rectanglular window in it  
  
<a name='WallMode-Door'></a>
`Door` 2  
A wall mode that represents a wall with a door-shaped hole in it  
  
<a name='WallMode-Roof'></a>
`Roof` 3  
A wall mode that represents a wall used on the faces of a [Roof](./Roof.md 'TinyLife.World.Roof') that are straight  
  
<a name='WallMode-RoofGable'></a>
`RoofGable` 4  
A wall mode that represents a wall used on the faces of a [Roof](./Roof.md 'TinyLife.World.Roof') that are gabled  
  
<a name='WallMode-RoofGableInverse'></a>
`RoofGableInverse` 5  
A wall mode that represents a wall used on the faces of a [Roof](./Roof.md 'TinyLife.World.Roof') that are gabled in the opposite direction as [RoofGable](#WallMode-RoofGable 'TinyLife.World.WallMode.RoofGable')  
  
