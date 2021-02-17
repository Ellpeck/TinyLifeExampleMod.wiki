#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Utilities](./TinyLife-Utilities.md 'TinyLife.Utilities').[Extensions](./Extensions.md 'TinyLife.Utilities.Extensions')
## Extensions.ToWallSide(MLEM.Misc.Direction2) Method
Returns an integer that represents the given [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2') as a side of a [Wall](./Wall.md 'TinyLife.World.Wall').  
Specifically, [MLEM.Misc.Direction2.Up](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2.Up 'MLEM.Misc.Direction2.Up') and [MLEM.Misc.Direction2.Left](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2.Left 'MLEM.Misc.Direction2.Left') return 0, any other directions return 1.  
```csharp
public static int ToWallSide(this MLEM.Misc.Direction2 dir);
```
#### Parameters
<a name='TinyLife-Utilities-Extensions-ToWallSide(MLEM-Misc-Direction2)-dir'></a>
`dir` [MLEM.Misc.Direction2](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.Direction2 'MLEM.Misc.Direction2')  
The direction to convert into a wall side  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The corresponding wall side  
