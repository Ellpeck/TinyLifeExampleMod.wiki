#### [Tiny Life](./Home.md 'Home')
### [TinyLife](./TinyLife.md 'TinyLife')
## WallDisplay Enum
The possible modes that a [Wall](./Wall.md 'TinyLife.World.Wall') and [Roof](./Roof.md 'TinyLife.World.Roof') can display in.  
The ordering of this enumeration is based on how much of the walls (and roofs) can be seen.  
```csharp
public enum WallDisplay
```
### Fields
<a name='WallDisplay-Roofs'></a>
`Roofs` 0  
A wall display that represents full walls and the roofs of buildings being displayed  
  
<a name='WallDisplay-Up'></a>
`Up` 1  
A wall display that represents full walls, but no roofs, being displayed  
  
<a name='WallDisplay-Auto'></a>
`Auto` 2  
A wall display that represents the back walls of buildings being [Up](#WallDisplay-Up 'TinyLife.WallDisplay.Up'), but the front wals being [Down](#WallDisplay-Down 'TinyLife.WallDisplay.Down')  
  
<a name='WallDisplay-Down'></a>
`Down` 3  
A wall display that represents only the lowest few pixels of each wall being displayed  
  
