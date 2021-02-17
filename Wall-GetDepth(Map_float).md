#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Wall](./Wall.md 'TinyLife.World.Wall')
## Wall.GetDepth(TinyLife.World.Map, float) Method
Returns the depth that should be used for a wall placed at this wall's positions.  
This method is used for rendering [Wallpaper](./Wallpaper.md 'TinyLife.World.Wallpaper') and [Opening](./Wall-Opening.md 'TinyLife.World.Wall.Opening').  
```csharp
public float GetDepth(TinyLife.World.Map map, float offset=0f);
```
#### Parameters
<a name='TinyLife-World-Wall-GetDepth(TinyLife-World-Map_float)-map'></a>
`map` [Map](./Map.md 'TinyLife.World.Map')  
The map that this wall is on  
  
<a name='TinyLife-World-Wall-GetDepth(TinyLife-World-Map_float)-offset'></a>
`offset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
An offset that will be added to the depth calculation  
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
  
