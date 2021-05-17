#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## WallMode Enum
This enumeration defines the possible rendering types for [Wallpaper](Wallpaper 'TinyLife.World.Wallpaper').  
By default, [Full](WallMode#TinyLife_World_WallMode_Full 'TinyLife.World.WallMode.Full') is rendered, but an [Opening](Opening 'TinyLife.World.Opening') can change the type to allow for windows, doors etc.  
```csharp
public enum WallMode

```
#### Fields
<a name='TinyLife_World_WallMode_Door'></a>
`Door` 2  
A wall mode that represents a wall with a door-shaped hole in it  
  
<a name='TinyLife_World_WallMode_Full'></a>
`Full` 0  
A wall mode that represents a wall that is rendered in full, without any holes in it  
  
<a name='TinyLife_World_WallMode_LongWindow'></a>
`LongWindow` 6  
A long window with a similar width to [SmallWindow](WallMode#TinyLife_World_WallMode_SmallWindow 'TinyLife.World.WallMode.SmallWindow')
  
<a name='TinyLife_World_WallMode_Roof'></a>
`Roof` 3  
A wall mode that represents a wall used on the faces of a [Roof](Roof 'TinyLife.World.Roof') that are straight  
  
<a name='TinyLife_World_WallMode_RoofGable'></a>
`RoofGable` 4  
A wall mode that represents a wall used on the faces of a [Roof](Roof 'TinyLife.World.Roof') that are gabled  
  
<a name='TinyLife_World_WallMode_RoofGableInverse'></a>
`RoofGableInverse` 5  
A wall mode that represents a wall used on the faces of a [Roof](Roof 'TinyLife.World.Roof') that are gabled in the opposite direction as [RoofGable](WallMode#TinyLife_World_WallMode_RoofGable 'TinyLife.World.WallMode.RoofGable')
  
<a name='TinyLife_World_WallMode_SmallWindow'></a>
`SmallWindow` 1  
A wall mode that represents a wall with a small, rectanglular window in it  
  
