#### [Tiny Life](Home 'Home')
### [TinyLife](TinyLife 'TinyLife')
## WallDisplay Enum
The possible modes that a [Wall](Wall 'TinyLife.World.Wall') and [Roof](Roof 'TinyLife.World.Roof') can display in.  
The ordering of this enumeration is based on how much of the walls (and roofs) can be seen.  
```csharp
public enum WallDisplay

```
#### Fields
<a name='TinyLife_WallDisplay_Auto'></a>
`Auto` 2  
A wall display that represents the back walls of buildings being [Up](WallDisplay#TinyLife_WallDisplay_Up 'TinyLife.WallDisplay.Up'), but the front wals being [Down](WallDisplay#TinyLife_WallDisplay_Down 'TinyLife.WallDisplay.Down')
  
<a name='TinyLife_WallDisplay_Down'></a>
`Down` 3  
A wall display that represents only the lowest few pixels of each wall being displayed  
  
<a name='TinyLife_WallDisplay_Roofs'></a>
`Roofs` 0  
A wall display that represents full walls and the roofs of buildings being displayed  
  
<a name='TinyLife_WallDisplay_Up'></a>
`Up` 1  
A wall display that represents full walls, but no roofs, being displayed  
  
