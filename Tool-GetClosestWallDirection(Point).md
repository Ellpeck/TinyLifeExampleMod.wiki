#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Tools](./TinyLife-Tools.md 'TinyLife.Tools').[Tool](./Tool.md 'TinyLife.Tools.Tool')
## Tool.GetClosestWallDirection(Microsoft.Xna.Framework.Point) Method
Returns the direction of the wall that the mouse position is currently closest to.  
```csharp
protected MLEM.Misc.Direction2 GetClosestWallDirection(Microsoft.Xna.Framework.Point hoveredPos);
```
#### Parameters
<a name='TinyLife-Tools-Tool-GetClosestWallDirection(Microsoft-Xna-Framework-Point)-hoveredPos'></a>
`hoveredPos` [Microsoft.Xna.Framework.Point](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point 'Microsoft.Xna.Framework.Point')  
The position that the mouse is on, in world space  
  
#### Returns
[MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The closest wall direction, or [MLEM.Misc.Direction2.Up](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2.Up 'MLEM.Misc.Direction2.Up') if there is none  
