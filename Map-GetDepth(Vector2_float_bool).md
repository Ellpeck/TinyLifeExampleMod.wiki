#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Map](./Map.md 'TinyLife.World.Map')
## Map.GetDepth(Microsoft.Xna.Framework.Vector2, float, bool) Method
Gets the depth that should be used for drawing an object at the given tile position  
```csharp
public float GetDepth(Microsoft.Xna.Framework.Vector2 tilePos, float offset=0f, bool center=true);
```
#### Parameters
<a name='TinyLife-World-Map-GetDepth(Microsoft-Xna-Framework-Vector2_float_bool)-tilePos'></a>
`tilePos` [Microsoft.Xna.Framework.Vector2](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2 'Microsoft.Xna.Framework.Vector2')  
The position to get depth for, in tile coordinates  
  
<a name='TinyLife-World-Map-GetDepth(Microsoft-Xna-Framework-Vector2_float_bool)-offset'></a>
`offset` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
An offset added to the depth value  
  
<a name='TinyLife-World-Map-GetDepth(Microsoft-Xna-Framework-Vector2_float_bool)-center'></a>
`center` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether the position should be centered on the x axis  
  
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The depth to pass to the draw call  
